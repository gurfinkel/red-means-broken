---
name: test-the-ticket-not-the-code
description: Procedure for writing tests from a ticket before the implementation exists, and handing them over as a tests-only draft pull request that is red. Expected values come from the ticket's acceptance criteria, never from reading or running the code; each test is checked to fail for the right reason; the tests are then read-only for whoever implements. Repo-agnostic; binds to the target repo's tracker, runner and CI first. Use when a ticket (Linear, Jira, GitHub issue) is picked up and the task is "write the tests first", "tests for this ticket", "open a draft PR with failing tests", or when a tester agent prepares work for an implementer agent. Sister skill to `watch-the-test-go-red`, which gates tests written for code that already exists.
---

# test-the-ticket-not-the-code

## Core idea

A test written by reading the code records what the code does.
When the code is wrong, the test agrees with it: measured on LLM-written tests, accuracy falls 6 to 27 points when the code under test is buggy.
A test written from the ticket records what was asked for, and it is the only kind that can disagree with the implementation.

Two limits to hold from the start:

- **Red is necessary, not sufficient.** On a benchmark of 449 real issues, most generated tests failed before the fix, and only a minority of those passed after the correct fix. A test can be red because it is wrong.
- **A test written before the code cannot be fully validated until the code exists.** This skill gets the tests as far as they can go, says what is unproven, and hands over the rest.

## Inputs and output

**In:** a ticket with acceptance criteria or examples.

**Out:** a draft pull request that contains tests only, each traced to a line of the ticket, each seen to fail, with the reason for each failure written down; plus the open questions the ticket did not answer.

## Bind to the repo first

Read from the repository and its CI, and write down:

- **Runner, levels and commands**, as in `watch-the-test-go-red`.
- **How a red draft pull request is treated:** whether CI runs on drafts, whether a red run notifies anyone, and whether the runner has a strict expected-failure marker (a test that must fail, and that fails the build if it passes). Use that marker only when the repository already does.
- **Where the public interface for this ticket lives or will live:** the route, the function signature, the screen.
- **Who implements,** and how the handover in step 7 reaches them.

## Steps

### 1. Read the ticket for behaviour, and stop if there is none

Extract each behaviour as an example: this input, in this state, gives this observable outcome.
The ticket must supply the expected outcomes. If it has no acceptance criteria, no examples, or leaves an outcome open, do not invent one: write the question on the ticket and leave that behaviour out.
A test for imagined behaviour is worse than no test, because the implementer will build to it.

### 2. Do not read the implementation for answers

You may read existing code to learn the public interface, the test harness and the seed helpers.
You may not read or run the code under change to find out what the expected value "is".
Every expected value in a test carries a reference to the ticket line it comes from.

### 3. List how it can fail, then keep the list short

Before writing a test, write down the ways this change can go wrong: the wrong tenant, the empty input, the refusal from the vendor, the second click.
Keep one test per acceptance criterion and one per failure mode the ticket or the repository's defect catalogue names.
Tests written in bulk up front verify guesses. The remaining cases are added during implementation, through `watch-the-test-go-red`.

### 4. Choose the level and the entry point

Use the cheapest level where the outcome is visible (the cost ladder in `watch-the-test-go-red`).
Drive the public entry point and assert an outcome a caller observes. Mock only true boundaries.
When the entry point does not exist yet, the tests propose it: use the name and shape the ticket implies and say in the pull request that the interface is proposed by the tests.

### 5. Assert only what the ticket states

A test that pins more than the ticket asks for rejects correct implementations.
Agent-built checks do this measurably: they reject implementations the specification permits.
No assertions on wording, ordering, timing or internal calls unless the ticket specifies them.

### 6. Run every test and record why it fails

Each test must fail, and the reason must be the missing behaviour.

| The test fails with | Meaning | Do |
|---|---|---|
| An assertion on the outcome the ticket names | Right reason | Record the message |
| A syntax error, a typo, a broken fixture, a failing setup | Wrong reason | Fix the test and run again |
| The entry point does not exist | Unvalidated | Record it as such; the implementer's first step is to make this test reach its assertion |
| Nothing: it passes | The behaviour exists, or the test asserts nothing | Find out which; delete the test or report that the ticket is already done |

### 7. Open the draft pull request and hand over

The pull request holds tests and test helpers only. Its body carries:

- one opening line for the reader, written last: how many tests, how many fail for the right reason, how many are unvalidated, how many ticket lines have no test, how many questions are open;
- a table: ticket line → test → failure observed in step 6;
- the tests whose failure is "entry point does not exist", listed as unvalidated;
- the open questions put on the ticket;
- the handover rules below.

**Handover rules for the implementer:**

1. The tests are read-only. Do not edit, skip, delete or special-case them.
2. A test that looks wrong is reported to a person, with the ticket line it contradicts, and work on it stops there. An explicit stop-and-flag path is the measured remedy for test tampering: it cut it from 54% to 9% for one model, where a strict instruction alone was unreliable.
3. Done means every red test is green with no change to the test files.
4. After that, run question 3 of `watch-the-test-go-red` on each test: break the line that makes it pass and see it go red.
5. Read-only tests stop edits, not special-casing. Review the implementation for code that recognises the tests' inputs (a branch on a fixture value, a hard-coded expected result) before calling it done.

Enforce rule 1 with the repository's own means where they exist (a rule on test paths, a check that fails when the implementing change touches these files). A second agent reviewing the diff is not enough: model reviewers caught only about half of tampering in the same study.

## Anti-patterns

- Generating the tests from the diff of a finished implementation and calling them tests-first.
- Filling a gap in the ticket with a plausible expected value.
- A red pull request nobody checked: every test failing on an import error.
- Marking the tests skipped to keep CI green.

## When overkill

A change with no behaviour a caller observes (a rename, a dependency update), or a ticket so small that the test and the fix are one obvious line: write the test first in the same change and use `watch-the-test-go-red`.

## What the evidence says

Measured: giving a model tests together with the task raises its solve rate; tampering with tests is common when passing requires it and drops with read-only tests and a flag-for-human path; tests generated from an issue are often red for the wrong reason.
Not measured: a tests-only pull request written separately and handed to an implementer. This workflow is a reasoned design, not an established practice, and one small experiment found that asking an agent to do test-driven development inside its own loop cost several times the tokens for no gain. The separation of author and implementer is the part this skill adds; treat its value as unproven and watch your own results.
