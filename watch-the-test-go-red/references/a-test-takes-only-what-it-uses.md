# A test takes only what it uses

A test that is handed a database it never reads pays for the setup on every run and hides which tests truly depend on it.
A test that quietly reaches a database it was not meant to have is slower and flakier than it looks.
Make the level a property of the file that the runner enforces.

## The arrangement

- **Declare the level in the file's name or location**, for example a suffix for database-backed tests. The runner selects by that declaration; nothing is inferred from imports.
- **Give the cheap level nothing.** Point the database and service addresses at a dead address and unset the cache credentials in that level's setup. A test there that touches a dependency then fails at once, which proves the others never needed one.
- **Give the expensive level real dependencies, isolated per file.** A database created per file from a migrated template is cheap and removes ordering between files.
- **Keep case matrices on the cheap level.** One wiring guard on the expensive level proves the cheap logic is actually called.

## When a cheap-level test fails because it reached a dependency

Three answers, in order of preference:

1. The logic does not need the dependency: pass the value in, and keep the test where it is.
2. The logic is tangled with the dependency: extract the decision into a pure unit, test the cases there, and add one wiring guard at the higher level.
3. The behaviour lives in the query or the transaction: move the test to the level that has the dependency.

Never answer by mocking the project's own data-access module at the cheap level.
