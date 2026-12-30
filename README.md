# red-means-broken

Three testing skills for [Claude Code](https://claude.com/claude-code) and other coding agents. They hold one standard: **green means the product works, red means something is really broken.** A test that cannot fail for the reason it exists is not kept.

| Skill | Use it when | Core idea |
|---|---|---|
| [`watch-the-test-go-red`](./watch-the-test-go-red) | adding or changing a test, or judging one that exists | name the regression, extend the nearest test, break the guarded line and see red |
| [`reproduce-dont-retry`](./reproduce-dont-retry) | a test fails intermittently | measure, reproduce, fix the cause, prove it with a run loop; deleting is a valid ending |
| [`assert-what-the-user-sees`](./assert-what-the-user-sees) | a browser test is warranted | drive the real UI, assert what it shows, repeat until it never flakes |

They compose: `watch-the-test-go-red` decides whether a test should exist and at what level; `assert-what-the-user-sees` takes over only when that level is the browser; `reproduce-dont-retry` applies the first skill's gate again to a test that has proven its cost.

Each skill is repo-agnostic. Its first step reads the target repository and binds the rules to that repository's runner, levels and lint rules.

## Install

```bash
git clone https://github.com/gurfinkel/red-means-broken.git
cp -R red-means-broken/{watch-the-test-go-red,reproduce-dont-retry,assert-what-the-user-sees} ~/.claude/skills/
```

Start a new Claude Code session and the skills become available.

## Credits

The skills are adapted from the agent skills PostHog publishes in [`PostHog/posthog`](https://github.com/PostHog/posthog) under `.agents/skills/`: `writing-tests`, `fixing-flaky-tests` and `playwright-test` (MIT Expat; their licence is in [`THIRD-PARTY-LICENSE-posthog.md`](./THIRD-PARTY-LICENSE-posthog.md)). The PostHog-specific parts (Django, kea, ClickHouse, their CI tooling) are removed and replaced by a step that binds the rules to the repository at hand.

Ideas they build on: Google Testing Blog, *Change-Detector Tests Considered Harmful* and *Prefer Testing Public APIs*; mutation testing, for the "break the line" check.

## License

[MIT](./LICENSE)
