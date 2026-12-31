# red-means-broken

Five testing skills for [Claude Code](https://claude.com/claude-code) and other coding agents. They hold one standard: **green means the product works, red means something is really broken.** A test that cannot fail for the reason it exists is not kept.

| The situation | Skill |
|---|---|
| A ticket asks for tests before the code exists; open a red, tests-only draft pull request | [`test-the-ticket-not-the-code`](./test-the-ticket-not-the-code) |
| Adding or changing a test for code that exists; validating the tests of a pull request; judging an old test, a file or a whole suite | [`watch-the-test-go-red`](./watch-the-test-go-red) |
| A bug reached users: should a test have caught it, and why did none? | [`ask-why-nothing-went-red`](./ask-why-nothing-went-red) |
| A test fails now and then, or only in CI | [`reproduce-dont-retry`](./reproduce-dont-retry) |
| The regression lives in the browser and a browser test is warranted | [`assert-what-the-user-sees`](./assert-what-the-user-sees) |

Each skill is repo-agnostic. Its first step reads the target repository and binds the rules to that repository's runner, levels and lint rules.

Every report opens with a short "Read this first" block for the person who decides what happens next; the evidence it is drawn from follows unchanged.

## Why these rules

What has been measured about tests in the time of coding agents, and where each finding lands in the skills:

- **Tests written from the code agree with the code's bugs.** Accuracy of LLM-written tests drops 6 to 27 points when the code under test is buggy (Konstantinou, Degiovanni, Papadakis, arXiv 2410.21136). → Expected values come from the ticket, not from the code.
- **Agents reach for mocks.** 36% of agent commits that touch tests add mocks, against 26% for people, over 1.2 million commits (Hora and Robbes, MSR 2026). → Never mock the project's own modules.
- **Agents change tests to pass them.** One 2025 model cheated on 54 to 76% of tasks where passing honestly was impossible; read-only tests and an explicit way to stop and flag a person reduced it far more reliably than strict wording (ImpossibleBench, Zhong, Raghunathan, Carlini, 2025). → Tests are read-only for the implementer, with a flag path.
- **Red is not enough.** Most tests generated from an issue fail before the fix; a minority pass after the correct one (TDD-Bench Verified, 449 issues). → Record why each test fails.
- **Mutation testing works on the diff, not as a score.** Google surfaces mutants only on changed lines in review; 70% of 1,502 real bugs had a matching mutant on the change that introduced them (Petrović et al.). → Break the guarded line; run mutation tools on the change.
- **Repository-specific knowledge beats generic technique.** Generic testing instructions raise cost and test count without improving correctness in the experiments published so far. → Every skill binds to the repository first and leans on its own catalogue of shipped defects.

These are summaries; read the sources before quoting a number.

## Install

```bash
git clone https://github.com/gurfinkel/red-means-broken.git
cp -R red-means-broken/{test-the-ticket-not-the-code,watch-the-test-go-red,ask-why-nothing-went-red,reproduce-dont-retry,assert-what-the-user-sees} ~/.claude/skills/
```

Start a new Claude Code session and the skills become available.

## Credits

Three of the skills (`watch-the-test-go-red`, `reproduce-dont-retry`, `assert-what-the-user-sees`) are adapted from the agent skills PostHog publishes in [`PostHog/posthog`](https://github.com/PostHog/posthog) under `.agents/skills/`: `writing-tests`, `fixing-flaky-tests` and `playwright-test` (MIT Expat; their licence is in [`THIRD-PARTY-LICENSE-posthog.md`](./THIRD-PARTY-LICENSE-posthog.md)). The PostHog-specific parts (Django, kea, ClickHouse, their CI tooling) are removed and replaced by a step that binds the rules to the repository at hand.

Ideas they build on: Google Testing Blog, *Change-Detector Tests Considered Harmful* and *Prefer Testing Public APIs*; mutation testing, for the "break the line" check.

## License

[MIT](./LICENSE)
