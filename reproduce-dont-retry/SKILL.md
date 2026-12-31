---
name: reproduce-dont-retry
description: Procedure for a test that fails intermittently, passes on re-run, or fails only in CI. Measure the failure rate from raw CI run data, reproduce it locally before changing anything, fix the root cause (never a sleep, a retry, a longer timeout or a weaker assertion), and prove the fix with a run loop sized to the measured rate. A flaky test ends one of two ways: the test is fixed, or the product defect it exposed is fixed. Whether the test guards anything at all is a separate question, settled first with the gate in `watch-the-test-go-red`. Repo-agnostic; binds to the target repo's runner and CI first. Use when a test is flaky, when a CI run went red and green on the same commit, or when asked to deflake or stabilise a test.
---

# reproduce-dont-retry

Adapted from PostHog's `fixing-flaky-tests` skill (`PostHog/posthog`, `.agents/skills/fixing-flaky-tests`, MIT Expat).

## Core idea

A re-run that goes green is not a fix; it is the same defect with a lower visible rate.
Three rules, in order:

1. **Reproduce before you fix.** A fix for a failure you never observed is a guess.
2. **Fix the root cause.** Sleeps, raised timeouts, retries and weakened assertions hide the failure.
3. **Validate with an N-run loop.** One green run proves nothing about an intermittent failure.

A flaky test ends one of two ways, and never stays flaky:

- **the test is at fault** → the test is fixed and stops being flaky;
- **the product is at fault** → the test showed a real timing defect; the product is fixed and the test is kept.

Before any of these: **measure, don't assume.** Whether the failure is flaky or deterministic, and its rate, are facts to establish from run data, never inherited from an alert, a dashboard label or a guess.

## Bind to the repo first

Find, from the CI configuration and the test scripts: the workflow and job that run the test; how to list its runs and read a job's log, including earlier attempts of a re-run; the command that runs one test, one file and the whole suite; and how CI differs from a laptop (workers, shards, services, operating system, timezone).

## First: does the test guard anything?

This question has nothing to do with flakiness, and it comes before any work on the flake.
Run the gate in `watch-the-test-go-red` on the test as it stands: name the regression it catches, look for another test that already catches it, break the guarded line and see whether the test goes red.

A test that fails the gate is useless whether it is flaky or stable. It leaves under that skill's rules, and this procedure stops here: no measuring, no reproduction, no fix.
A test that passes the gate is worth its place, and everything below is about making it reliable.

## 1. Measure the rate from run data

List the completed runs of the workflow on the branch and read the conclusions. With GitHub Actions:

```bash
gh run list --workflow=<workflow> --branch <branch> --status completed --limit 60 \
  --json conclusion,headSha,createdAt,databaseId,attempt
gh api "repos/<owner>/<repo>/actions/runs/<run id>/attempts/<n>/jobs"
gh run view --job <job id> --log
```

The run-level conclusion is not enough: a red run may be failing on a different job or test. Confirm it is the same test each time, and for green runs confirm the test ran and passed.

Read the timeline before you classify:

- **Pass and fail interleaved on the same or adjacent commits:** flaky. Continue here.
- **A long unbroken red streak:** a regression. Thirty consecutive failures are incompatible with a flake at any plausible rate. Find the introducing commit.
- **Every attempt fails on one runner and the main branch passes the same code:** an environment-dependent race (clock granularity, filesystem, runner speed), not a regression.
- **Both at once:** a latent flake whose rate jumped. The last-green to first-red boundary shows what tipped it.

Record the measured rate, failures over total runs. Step 7 needs it.
Check the test file's recent history in case it is already fixed.

## 2. Extract the failure

Capture the exact test (file and name), the failing assertion, the warnings printed before it (unhandled requests, async leaks, teardown errors are often the cause), and which tests ran in the same worker before it.

## 3. Reproduce locally, before touching anything

Escalate until the failure appears. The level that reproduces it is the validation environment for step 7.

1. **Single run** of the test.
2. **Repetition loop**, N = 20.
3. **CI-like conditions:** the whole file, the file with its shard neighbours, CI's worker count.
4. **Ordering:** suspected polluters first; shuffled order.
5. **Contention:** the loop while something CPU-heavy runs in another shell.

Judge by exit code, not by reading output:

```bash
N=20; PASS=0; FAIL=0
for i in $(seq 1 $N); do
  if <test command> >"$TMPDIR/flake-run.log" 2>&1; then PASS=$((PASS+1))
  else FAIL=$((FAIL+1)); cp "$TMPDIR/flake-run.log" "$TMPDIR/flake-fail-$i.log"; fi
done
echo "$PASS passed, $FAIL failed out of $N"
```

If nothing reproduces, ask what the runner has that your machine lacks: a coarser clock, a case-sensitive filesystem, a different timezone, packages installed as links rather than copies. Force that condition if you can. Otherwise fix from the CI evidence and say in the report that the validation is analytical.

## 4. Root-cause it

| Symptom | Likely cause |
|---|---|
| Timeout waiting for a promise, a listener or an element | Unawaited async work, a request no fake answers |
| Passes alone, fails with neighbours, or the reverse | Shared state: module cache, rows, global configuration, environment variables |
| Fails near midnight or on slow runners | Real clock; the clock is not pinned |
| Assertion on list order or generated ids | Nondeterministic order asserted as deterministic |
| A query cannot see just-written data | Eventual consistency; a missing flush or commit |
| Fails only under few workers or contention | A race surfaced by scheduling; a too-tight timeout |
| Every attempt fails on one runner only | Clock-granularity race: a cutoff read from an earlier write |

When the test file is unchanged and the cause is not obvious, find when it started: take the last-green to first-red boundary from step 1 and read the commits between. `git bisect run` is safe only when the failure is deterministic; for an intermittent one, a lucky pass sends it down the wrong path.

## 5. Decide whose fault it is

One question separates the two endings:

> **Can a real user or caller hit the same timing?**

| Answer | At fault | Do |
|---|---|---|
| **No, only the test can** | The test: it does not wait for the work it started, shares state with a neighbour, asserts an order nobody promised, reads the real clock | Fix the test. It checks the same behaviour afterwards and passes every time |
| **Yes** | The product: an answer sent before the write is finished, two requests that corrupt each other, a missing lock | Fix the product and keep the test |

Fixing the test sometimes means moving it. A round trip through a real broker, browser or vendor to prove logic a direct call could prove tests the transport, and the transport is where the nondeterminism lives. Move the test down the cost ladder, run the gate on the replacement, and validate it at its new level.

## 6. Fix the cause, never mask it

| Tempting | Do instead |
|---|---|
| A sleep before the assertion | Await the specific condition |
| A longer timeout | Find what is hanging; the timeout is the messenger |
| A retry | Only for external infrastructure that is truly nondeterministic, with a linked issue; never for product code under test |
| A skip or quarantine | Only with explicit approval and a linked issue |
| A looser assertion | Make the data deterministic and keep the assertion strict |
| Hardening a test that guards nothing | Go back to the gate before step 1 |

When step 5 says the product is at fault, the flake found a real defect: fix the product, keep the test, and say so.

## 7. Validate with an N-run loop

Run the step 3 loop on the fixed code under the conditions that reproduced the failure.
If it failed about 1 run in k, you need about 3k consecutive passes for 95% confidence, because (1 − 1/k)^(3k) ≈ 5%. Use **N = max(3k, 20)**.
With no rate estimate, run 50 and say so.
Know what a loop proves: N clean runs exclude only failure rates above about 3/N. Twenty runs exclude rates above 15%, fifty above 6%. No affordable loop proves a test is not flaky; it proves this cause is gone at the rate you measured.
Any failure sends you back to step 4.
Finish with one run of the surrounding suite.

## 8. Report

A person reads the report to decide what happens next, so it opens with the reading. Write that part last; it adds nothing to the fields under it.

```text
READ THIS FIRST
At fault:        the test | the product, in one plain sentence
Done:            test fixed | test moved to <level> | product fixed | nothing yet
Proven:          <the failure rate the validation runs exclude, or "analytical only">
Decide:          <what needs a person, or nothing>

EVIDENCE
Test:            <file> › <name>
Observed in CI:  <failures>/<runs> over <period>, from run data
Local repro:     <command and conditions> | not reproducible locally
Root cause:      <one or two sentences>
Guards:          <the regression the test catches, and the break it went red under>
Outcome:         test fixed | test moved (<from> → <to>) | product fixed
Change:          <what changed and why it removes the cause>
Validation:      <N>/<N> under repro conditions | <N>/<N> at the new level | analytical only
Follow-ups:      <product defect found, sibling tests with the same pattern, or none>
```

## Boundaries

- Do not re-run CI jobs or push to test a fix; validate locally.
- Do not edit CI workflows as part of a flake fix.
- Do not update snapshots to make a flake pass.
- Fix sibling tests with the same cause in the same change only when it is mechanical; otherwise list them.
