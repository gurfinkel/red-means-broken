---
name: ask-why-nothing-went-red
description: Procedure for deciding, after a bug reached users, whether it was a testing gap and of which kind. Reproduce the bug as a failing test, decide whether the failure is test-shaped at all, find whether any existing test ran the faulty code, and classify: no test, a test that faked the faulty code, a test that asserted the wrong thing, a missing input, the wrong level, a red test that did not block, or not a testing matter. Ends with a regression test that fails on the old code, an entry in the repository's defect catalogue, and a search for the same mistake elsewhere. Repo-agnostic. Use when asked "should a test have caught this?", "why didn't our tests catch this bug?", in a post-mortem, or before adding a regression test for a production defect. Sister skill to `watch-the-test-go-red`.
---

# ask-why-nothing-went-red

## Core idea

"We need more tests" is the usual conclusion after a bug, and it is usually the wrong one.
A bug that shipped past a green suite got through in one of a small number of ways, and each has a different remedy: write a test, repair a test that was lying, move a test to another level, fix the process that let a red build merge, or accept that no test was ever going to catch it.
This skill finds which.

There is no published standard for this analysis. The procedure below is assembled from escaped-defect practice (a test escape is a defect the tests could reasonably have found) and from the failure shapes of agent-written suites.

## Inputs and output

**In:** a defect that reached users: the report, the fix if one exists, and the change that introduced it if known.

**Out:** a verdict from the table in step 5, the evidence for it, a regression test that fails on the code before the fix, and the follow-ups.

## Steps

### 1. State the defect exactly

The wrong line or query, the input and state that trigger it, what happened and what should have happened, and the change that introduced it (`git log -S`, `git bisect`, the deploy history).
Without the introducing change, steps 4 and 5 are guesses.

### 2. Reproduce it as a failing test

Write the test at the cheapest level where the wrong outcome is visible, against the code before the fix, and watch it fail for the reason in step 1.
If you cannot make any test fail on the old code, say so: that is evidence for step 3, not a reason to skip ahead.

### 3. Is it test-shaped?

Some failures are real and are not caught by a checked-in test:

- load, resource exhaustion, slow queries;
- a vendor outage, an expired credential, exhausted credit;
- configuration or secrets that differ between environments;
- migration ordering and deploy sequencing;
- a dependency update that changed an export.

Their remedies are monitoring, alerts, deploy checks, the type check and the build. If the defect is one of these, the verdict is **not a testing matter**: name the control that should have caught it and stop.

Check the error paths before deciding. In the one large study of production failures with this breakdown (198 failures in distributed systems, 2014), most were reproducible by a unit test, and most of the catastrophic ones came from error-handling code that simple testing would have exercised.

### 4. Did any test run the faulty code?

On the commit that shipped the bug, find the tests that exercise the faulty line: run coverage for that file, or search the tests for the entry points that reach it.

- **None ran it** → the path was untested.
- **One or more ran it and passed** → read each one. Something made it pass with the bug present.
- **One failed, and the change shipped** → the tests did their job. Find how the red result was bypassed.

### 5. The verdict

| Verdict | What you found | Remedy |
|---|---|---|
| **No test** | Nothing exercised the path | The regression test from step 2, through the gate in `watch-the-test-go-red` |
| **The test faked the faulty code** | A test covered the feature and replaced the module that held the bug with a mock, so the bug never ran | Rewrite the test to run the real code; look for the same mock elsewhere |
| **The test asserted the wrong thing** | The code ran, and the test checked a call, a count, or an expected value copied from the code's own output | Rewrite it to assert the outcome from the specification |
| **The awkward input was missing** | Real code, real assertion, and no case for the null, the empty set, the other tenant, the second request | Add the case as a row in that test |
| **Wrong level** | The bug lives in a query, a transaction or the wiring, and the test sat below it | Add one test at the level where the behaviour exists |
| **A red test did not block** | The test failed and was retried, skipped, quarantined, not required, or merged over | Fix the process; the suite needs no change |
| **Not a testing matter** | Step 3 | The monitoring, alert or deploy check that was missing |

More than one can apply. Give each with its evidence: the test's file and line, and the lines of it that made it pass.

### 6. Close the class, not the instance

- **Regression test.** The test from step 2 must fail on the code before the fix and pass after it, with no other change. Run question 2 of `watch-the-test-go-red` first: it may be a row in an existing test.
- **Siblings.** The same mistake usually exists in neighbouring code. Search for the shape, not the symptom: every other upsert keyed the same way, every other test with the same mock.
- **Catalogue.** Add the shape to the repository's `mistakes-we-make` list with the level that catches it.
- **Rule it out.** If a type, a lint rule or a database constraint can make the mistake impossible to write, that beats a test for it.

### 7. Report

A person reads the report to decide what happens next, so it opens with the reading. Write that part last; it adds nothing to the fields under it.

```text
READ THIS FIRST
Testing gap:   yes | no | partly, and which verdict in one plain sentence
Catches it now: <the test, rule or control that goes red on the old code | nothing yet>
Still exposed: <siblings not fixed, a process gap left open | nothing>
Decide:        <what needs a person's approval, or nothing>

EVIDENCE
Defect:        <one sentence: wrong line, trigger, effect>
Introduced by: <change>
Reproduced:    <test file › name, level> | could not be reproduced by a test
Tests that ran the faulty code: <none | file:line, and why each passed>
Verdict:       <one or more rows of the table>
Remedy:        <what changed: test added or rewritten, process fixed, control added>
Siblings:      <other places with the same shape, fixed or listed>
Catalogue:     <entry added | shape already listed>
```

## Anti-patterns

- Concluding "add tests" without step 4.
- Adding a regression test next to a mocked test that still passes with the bug present, and leaving the mocked test in place.
- A regression test never run against the code before the fix.
- Writing a unit test for a failure that step 3 says is not test-shaped.
