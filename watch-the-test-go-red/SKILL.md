---
name: watch-the-test-go-red
description: The gate an agent runs before it adds or changes a test, and the same gate applied to a test that already exists. A test is kept only when it names a realistic regression no other test catches, runs the project's own code for real (mocks only at true boundaries, never the project's own modules), sits at the cheapest level where the behaviour is visible, and has been seen to go red when the guarded line is broken. Repo-agnostic; discovers and binds to the target repo's runner, levels and lint rules first. Use before any change to what a test asserts or sets up, down to one case added to a parameterized test, when reviewing agent-written tests, when asked to validate the tests of a pull request, and when asked whether an existing test, file or suite is worth keeping. Sister skills: `test-the-ticket-not-the-code` (tests before the code exists), `ask-why-nothing-went-red` (a bug shipped past the suite), `reproduce-dont-retry` (a test that fails intermittently), `assert-what-the-user-sees` (browser tests). Composes with `make-illegal-states-unrepresentable` and `parse-dont-validate`: a bug class the types rule out needs no test.
---

# watch-the-test-go-red

Adapted from PostHog's `writing-tests` skill (`PostHog/posthog`, `.agents/skills/writing-tests`, MIT Expat).

## Core idea

An agent asked for tests after it wrote the code tends to replace the project's own modules with mocks and assert that the mocks were called.
Such a test passes, and it would also pass if the feature were broken.
A suite built this way is large, slow and green, and tells nobody anything.

The standard here is **green means the product works, red means something is really broken.**
A test meets it only when someone has watched it fail for the reason it exists.
Everything below is the procedure that gets a test there, and the same procedure decides whether an old test stays.

## Inputs and output

**In:** a change that needs coverage, or an existing test, file or suite to judge.

**Out:** either tests that passed the three questions, each with the one line that says what it guards; or a verdict per existing test: keep, rewrite, fold into a neighbour, move to a cheaper level, or propose for deletion.

## Bind to the repo first

The rules are repo-agnostic; the repository supplies the facts. Read them from the code and the CI configuration, not from documentation, and write them down before the first test:

- **Runner and commands:** how one test, one file and the whole suite are run, locally and in CI.
- **Levels:** which kinds of test exist (pure, component, database-backed, service, browser), how a file declares its level (name, directory, project), and what each level is given. See [references/a-test-takes-only-what-it-uses.md](references/a-test-takes-only-what-it-uses.md).
- **Own-module boundary:** which import specifiers are the project's own code. Whether a lint rule already refuses mocks of them; if none does, say so in the report, because the rule below is then held by review alone.
- **Boundary fakes:** how the suite fakes the network, the clock, queues and vendors today.
- **Seed helpers:** how tests create rows and fixtures.
- **House rules:** file placement, one top-level block per file, comment policy.
- **The catalogue:** whether the repository keeps a list of the defects it has shipped. See [references/mistakes-we-make.md](references/mistakes-we-make.md).

Persist the binding in the repository's own agent instructions so the next run reads it.
The repository's own facts carry most of the value here: its levels, its boundary, and above all its catalogue of shipped defects. Generic testing advice changes little; knowing where this system breaks changes what gets tested.

## The gate

Answer questions 1 and 2 in one sentence each before you write the test, and question 3 before you commit it.
A question you cannot answer stops the test.
The gate covers added coverage, not only new test functions: one row added to a parameterized test goes through the same questions.

### 1. Does it earn its place?

> **What realistic regression does this test catch that no existing test already catches?**

Name the bug, the code path, and the input that would break it.
"Increases coverage", "good practice" and "the function exists" are not answers.
A good answer sounds like _"if the upsert resolves its conflict on the foreign key alone again, another tenant's row changes and this fails"_ or _"empty input used to return a 500; this holds the 400."_

Aim each test at a failure the project has actually shipped.

### 2. Where does it go?

Passing question 1 buys the coverage, not a new test function.
Find the test that covers the nearest behaviour and answer:

> **Why can't this be a case in that test?**

When your case is a variation of that behaviour, add a parameterized row.
Write a standalone test only when you can name one of three reasons: the setup differs, the behaviour belongs to a different unit, or no relevant test exists.
"It's cleaner as its own test" names none of them.

Extending adds your case, not the neighbour's habits.
When the nearest test mocks internal helpers or asserts on mock calls, give your case real input through the public interface and assert an [outcome](#what-counts-as-an-outcome).

### 3. Does it go red?

Break the line the test guards: drop the clause, flip the condition, or return early.
Run the test and watch it fail for the reason you named in question 1.
Then restore the line.
For a bug fix, the code before the fix is the broken line.

Do this for every test and for every group of parameterized rows.
A test or a row that stays green guards nothing: rewrite it to assert an outcome, or delete it.

Mutation testing automates this question: it breaks production lines one at a time and reports every break that no test noticed.
Run it on the lines a change touches, not on the whole suite, and read the surviving mutants; do not chase a score.
A surviving mutant on a line you claim to guard is a failed question 3.
It does not answer question 1: an unguarded line is information, not a defect.

**What red does not prove.** A test that goes red can fail; it may still assert the wrong thing.
A test whose expected value was taken from running the code agrees with the code's bugs.
Take every expected value from the specification, the ticket or a hand calculation, never from the current output.
When the code does not exist yet, use `test-the-ticket-not-the-code`.

## Tests that guard nothing

1. **Framework behaviour.** That the ORM saved a row, that the schema library rejected a wrong type, that a library does what its docs say. That tests someone else's code.
2. **Change-detector tests.** A test that asserts which of the project's functions ran, how often, in what order or with what arguments, with mocks wired to match the current code. It fails on every refactor and catches no bug.
3. **Redundant coverage.** Ten tests that run one path with different data are one parameterized test. Agent-written suites bloat here first.
4. **Coverage-chasing.** When the coverage report is the only reason to test a branch, the branch probably needs no test, or it is dead code to delete.
5. **Source scraping.** A test that reads another file's text and matches a string. Give both sides one source of truth and let the compiler or one imported value hold them together.
6. **Exact-wording assertions** that only restate a mapping from code to copy.
7. **Large snapshots.** A snapshot of a rendered tree or a serialized blob breaks on every unrelated change. Assert the fields that matter.

When the answer is "skip it", extend an existing test or delete the code.

## What counts as an outcome

A test gives input through the unit's public interface and asserts something a caller can observe:

- the return value of a pure function;
- the response of an endpoint, or the row it stored;
- what a rendered component shows the user;
- the message or request that crossed a boundary: the address, body and headers the receiving service would read.

For code whose job is to send, the request that crossed the boundary is the delivery.
A call to one of the project's own helpers, its call count, or its arguments is not an outcome.

## What may be replaced

Only what is outside the process: the network, a vendor's package, the clock, a queue, a platform API the test environment lacks.

Never one of the project's own modules.
A mock of your own code agrees with whatever the code under test assumes, so the test observes the mock.
Hold this with a lint rule at error level where the repository's linter allows it; do not disable such a rule and do not route around it with a wrapper module.

A fake of a boundary answers with the real service's response shape and refuses what the real service refuses.
Assert the outcome, not that the fake was called.

## The cost ladder

```text
pure function → component or state logic → database-backed or service test → browser end-to-end → production check
   cheapest                                                                                       most expensive
```

Pick the lowest level where the behaviour exists and its outcome is visible.
Aim for a ratio, not a cap: many tests at the bottom, very few at the top.

Take a real dependency only when the behaviour reads or writes it.
Logic that never touches the database belongs on a level without one.
Logic that does belongs on the real one.

**When something is hard to test cheaply, extract, don't escalate.**
Pull the decision into a pure function, put the case matrix on it, and keep one test at the higher level as a wiring guard, so that a refactor which stops calling the decision still fails.

A rule that holds for every input of a pure unit (a round trip, a fast path that must match a slow reference) is a property: generate the inputs, bound the examples, and copy each counterexample into a fixed case.

Reach for a browser only when the regression lives there, and then use `assert-what-the-user-sees`.

## Determinism

- **Control the state transition instead of racing it.** For elapsed time, enable fake timers before the work starts and advance exactly the duration. For an in-flight state, make the boundary fake wait on something the test releases.
- **No sleeps.** A fixed delay does not prove another operation finished.
- **An absolute date is a time bomb until the clock is pinned.** Pin the process clock, or write the fixture relative to now. Ask of every absolute date: what does this assert a year from today?
- **A pinned process clock does not pin the infrastructure.** The database's own clock, retention rules and another service's expiry checks run on real time.
- **Two writes in a row are not ordered in time.** Set each timestamp yourself.
- **Do not inherit a production timeout, and do not assert wall-clock duration.** Both measure the runner.
- **No real network.** A DNS lookup counts.
- **Tests pass in any order and alone.** Each sets up the state it reads.
- **Every skip carries a reason and a linked issue. Never commit a focused test** (`.only` and its equivalents).

## Validating tests that already exist

The three questions, asked of a test as it stands, come down to one checklist.
A test is useless when one item is shown. An item is shown by something you ran or read, with the evidence written down, never by judgement.

### The checklist: is this test useless?

**It cannot fail**

1. **Green under every break.** Each line of project code the test runs is broken, one at a time, and the test stays green every time.
2. **Green on the old bug.** Read the commit that added the test. If it was added with a bug fix, revert the fix: the test still passes.

**It can fail, but not because the product broke**

3. **It asserts calls, not outcomes.** Every assertion is on which of the project's functions ran, how often, in what order or with what arguments.
4. **It replaces the code it claims to test.** The project module that holds the behaviour is mocked.
5. **The code supplies its own expected value.** The expectation is a constant imported from the code and used on both sides, a snapshot, or output copied from a run.
6. **Its red comes from a dependency.** It goes red when a library's or a stub's behaviour is changed and stays green under every break of project code. When the project relies on that behaviour, the test that is missing is one of the project code that depends on it: the handler that maps the library's error, the caller that passes the value on.
7. **It matches text.** It reads another file's source and matches a string, or it only restates a mapping from code to wording.

**Another test already does it**

8. **Duplicate.** Every break that turns it red also turns one named other test red.

**Not proof.** No coverage, flakiness, slowness, age, and how often it has failed. A coverage report may list the lines to break for item 1; a test with no reported coverage is not thereby useless. A flaky test goes to `reproduce-dont-retry`, a slow one down the cost ladder.

**Item 1 is only as complete as its breaks.** Write down every line the test runs and every break tried on it. Where a mutation tool exists, run it restricted to those lines. Two validations that try different breaks reach different verdicts on the same test, and the list is what lets a reader see why.

A test for which no item can be shown is kept.

### The tests of one change

For a pull request or a branch, run the gate in both directions and leave every file as you found it:

- **Each test in the diff** → the three questions above, and the source of every expected value: the ticket or specification, or the code's current output (see "What red does not prove").
- **Each line of product code in the diff** → break it and run the suite. A break that no test turns red is a surviving break.

A break survives only when every level whose tests load the changed file has run and stayed green.
A level that was not run is written against the break as "not run at <level>", and that break is not called surviving.

A validation reports on the tests and on nothing else.
Commit messages, code style, comments, the wording of the pull request, the size of the suite and anything else that does not bear on whether the tests guard the change are neither looked for nor reported.

A surviving break shows a gap, not yet a missing test.
Put question 1 to each one: is there a realistic regression here, and which.
Wiring with no branch and no data usually has none.
That exemption ends where the break leaves a behaviour the change claims unreachable: a window never mounted, a handler never attached, a route never registered. Such a break is a realistic regression however simple the line.

A test gets exactly one verdict: **keep**, **rewrite** (to assert an outcome, or through the project code that owns the behaviour), **fold** into a neighbour as a row, **move** down the ladder, or **delete**.
A doubt goes into the row's evidence, never into the verdict.
A verdict of rewrite or delete names the checklist item and its evidence; without an item the verdict is keep.
Rewrite means an item holds and the behaviour the test aimed at is left unguarded. Delete means an item holds and nothing is lost.

### The report of a validation

A person reads the report to decide what happens next, so it opens with the reading and carries the evidence under it.
Write the opening last. It adds nothing to the evidence: every sentence in it cites a row number or a listed break.
The opening names behaviours and files in plain words. A row number or a break id follows the words in brackets and never stands in for them.
Where the session has the reader's own writing instructions, the opening follows them. They may change its order and wording, never its content.

```text
READ THIS FIRST
Tests:      <n> in the diff: <n> keep (rows), <n> rewrite (rows), <n> fold (rows), <n> move (rows), <n> delete (rows).
            <n> stayed green under every break (rows).
Proves the change: yes | no
            <each behaviour the change claims> → <the test that goes red without it | no test>
Act on:     1. <test to add, rewrite or delete; its level; the rows or breaks it settles>
            2. ...
Skipped on purpose: <surviving break> → <why no realistic regression>
Weakens this report: <no ticket given, a level not run, lines not broken | nothing>

EVIDENCE
Tests:      one row each: test → regression guarded → line broken → went red (message) → source of expected value → verdict (rewrite and delete with the checklist item)
Breaks:     one row each, surviving or not: id → file and line → what was changed → levels run → tests that went red, or none
            → for a surviving break: realistic regression (yes: which | no: why)
Lines not broken: <which, and why>
Other findings on the tests: determinism, the repository's rules for tests
```

"Act on" is ordered by exposure: the path a user takes most, with the least guarding it, comes first.

### A whole suite

Measure before judging:

- count the test files that replace the project's own modules;
- read the history of red runs in CI and classify each: a test catching a product defect, a test broken by its own assumptions, tooling, or a flake;
- run a mutation tool where one exists.

A test that fails the gate is rewritten to assert an outcome, folded into a neighbour as a parameterized row, moved down the ladder, or proposed for deletion.

Deletion needs explicit approval from the person you are working for.
The approval is given on the report: the person reads the item and its evidence and says which verdicts to apply. Nothing is deleted while validating.
Say what still catches the behaviour, with file and line, or say plainly what coverage is lost.
Never delete a test to turn a red build green.

## Before the pull request

The pull request body carries one line per group of tests:

> _"Added 3 rows to the upsert cases in the tenant-isolation test. They guard the cross-tenant overwrite fixed in this change and fail when the scoping clause is removed. No existing row passed another tenant's key, so none could be extended."_

If you cannot write that line, the test does not belong in the pull request.

## Definition of done

```
□ The binding to this repository is written down.
□ Each test or row group has its one-sentence answer to questions 1 and 2.
□ Each test or row group was seen red with the guarded line broken, and the line is restored.
□ No test replaces one of the project's own modules or asserts on a call to one.
□ Each test sits at the lowest level where its outcome is visible.
□ No sleeps, no real network, no unpinned absolute dates, no skips without an issue.
□ The pull request body has one line per group of tests.
□ A validation report opens with "Read this first", and each of its sentences cites the evidence below it.
```
