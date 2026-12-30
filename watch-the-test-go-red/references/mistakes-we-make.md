# Mistakes we actually make

Question 1 of the gate asks for a realistic regression. "Realistic" has a source: the defects this project has shipped.
Keep a catalogue of them in the repository, grouped by shape, and aim tests at it.

## How to build the catalogue

1. List the merged fixes and reverts (`fix:` and `revert:` commits, incident notes, hotfix branches).
2. For each, read the diff: what was the wrong line, did the fix add a regression test, and at what level?
3. Group by shape, not by feature. A shape is a mistake that can recur in other code: "a write keyed on something other than the tenant", not "the analytics table bug".
4. For each shape record three things: one sentence on the mistake, the cheapest level of test that catches it, and the pull requests that show it.
5. Add an entry when a fix lands for a shape that is not listed.

A change that maps to no shape and adds no new behaviour probably needs no test.

## Shapes most projects find

Use these as starting headings and delete the ones your history does not support.

**A cheap test catches these**

- **Tenant or scope isolation.** A read or write that is not scoped to the caller. Catch it with two tenants on a real database: the intruder's call must leave the victim's rows identical.
- **Null, empty or wrong-shape input.** Code assumes a value is present and crashes or returns nonsense. Catch it at the lowest level that reaches the boundary, parameterized over the awkward values.
- **A query that is right on full data and wrong on a NULL or an empty set.** Sort order with NULLs, aggregates over nothing. Catch it on the real database with the awkward row seeded.
- **Error classification.** A permanent failure treated as retryable, or a transient one made final. Catch it with a pure test on the mapping, in both directions.
- **Time zones and clock boundaries.** Code assumes UTC or "today". Catch it with a pure test over several zones and a daylight-saving boundary.
- **Text from outside read in the wrong format.** Model or user text stored or shown with its markup. Catch it with a pure test on the function that converts it.

**A unit test is the wrong tool for these**

- **Migration ordering.** Replaying the migration chain in CI catches it.
- **A dependency update that removes or changes an export.** The type check and the build catch it.
- **Slow or unbounded queries, and performance.** A wall-clock assertion measures the runner. Use a query-count bound or a benchmark.
- **Refactor regressions on an axis no test asserts.** The lesson is to cover the behaviour that changed, not to add a characterization test.

**Not test-shaped at all**

Resource exhaustion under load, vendor outages, expired credentials and capacity are prevented by monitoring, alerts and runbooks.
