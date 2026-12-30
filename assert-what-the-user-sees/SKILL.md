---
name: assert-what-the-user-sees
description: Procedure for writing a browser end-to-end test (Playwright or a similar driver) that runs and does not flake. Explore the real page first, plan the test, assert only what the user interface shows after each interaction (never that a network request resolved), and repeat the finished test until it has passed every run of ten. Repo-agnostic; binds to the target repo's browser-test setup first. Use only after the gate in `watch-the-test-go-red` says the regression lives in the browser and no cheaper level can see it.
---

# assert-what-the-user-sees

Adapted from PostHog's `playwright-test` skill (`PostHog/posthog`, `.agents/skills/playwright-test`, MIT Expat).

## Core idea

A browser test is the most expensive and most fragile test a project has. It earns its cost only for behaviour that exists nowhere else: what the user actually sees after a real sequence of actions.
It becomes a flake when it waits on timing or on network traffic instead of on the page.

## Before you start

Run the gate in `watch-the-test-go-red`. If a pure, component or database-backed test can observe the outcome, write that one and stop here.

## Bind to the repo first

Find, from the repository: where browser tests live and how neighbouring files are structured; the command that runs one file against a local server, with retries off; how a test signs in and seeds data; and the project's own notes on selectors and gotchas. If the repository has no browser-test setup, say so and stop: setting one up is a decision for the person you are working for.

## Rules

- After an interaction, assert on a change in the user interface. Do not assert that a request resolved.
- Select elements the way a user finds them (label, text, test id), scoped to a small container.
- Each test creates the state it reads and passes alone and in any order.
- No fixed waits and no waiting for the network to go idle. Wait for the specific element or text, with the driver's own retrying assertions. Asynchronous waits are the leading cause of flaky UI tests in every published study.
- Never repair a failing browser test by loosening its assertion or marking it skipped or to-be-fixed. Some agent tooling does this on its own; turn that off or review what it changed.
- Keep working until every test passes. Do not hand a failing test back.

## Steps

### 1. Explore and plan

Drive the real page with the browser tools available to you: navigate, click, read what appears. Write the plan as the sequence of user actions and, after each, the visible change that proves it worked. Present the plan for confirmation before writing code.

### 2. Implement

Write the test using the patterns of neighbouring files. Run that one file with retries off. For each failure read the screenshot or trace, open the page again if needed, and return to step 1 when the plan was wrong.

### 3. Prove it does not flake

When the file passes, run it ten times over (with Playwright, `--repeat-each 10 --retries 0`). One failure in any run is a real failure: go back to step 2. Ten clean runs exclude only failure rates above roughly one in four, so this step catches gross flakiness and no more; the rules above are what keep the test stable. For a test that later turns flaky in CI, use `reproduce-dont-retry`.

### 4. Report

State the user flow covered, the regression it guards (the answer to question 1 of the gate), and the result of the repeat run.
