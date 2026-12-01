# Test quality

**Question:** Does the PR have the tests it needs, and only those?

Agents can review code statically far more cheaply than a team can maintain tests, so every test has to earn its upkeep. Keep high-value tests. Flag low- and medium-value tests for removal.

## High value (keep)

- Real branching logic, edge cases, and boundary conditions
- A regression test for a bug the PR fixes
- Invariants and contracts between components
- Integration across a real boundary: serialization round-trips, network or sync, persistence
- Concurrency and ordering behaviour

## Low or medium value (flag to drop)

- Tests of getters, setters, constructors, or trivial mapping
- Tests that only check mocks were called in the order the implementation calls them, which just restates the implementation
- Near-duplicates of another test with a different literal. Merge them into one parameterized test or drop them.
- Tests of framework, language, or library behaviour
- Snapshot or golden tests nobody will read
- Tests that would still pass if the code under test were deleted
- Tests where the mocks are the test
- Anything the repo's own testing rules call low value

## For tests worth keeping

Decide keep or drop first. Check these only on tests the lists above keep:

- **Missing tests.** New non-trivial logic, or a bug fix, with no test of that behaviour. Score this down and name the test to add.
- **Name and level.** Can each new test's name be read as a requirement, and does its level match that requirement?
- **Assertions.** Specific to the outcome, not `NotNull` or "didn't throw" when a real value can be checked.
- **Flakiness.** Sleeps, real time, real network, or order dependence between tests.
- **Setup.** Arrange code so long the point of the test gets lost.

## The suite

- **Suite architecture.** Assess the suite as architecture: are tests grouped into at most E2E/System/Component, is there one framework, and what does a full run cost?

List each test to drop as its own item: `path:line: drop <TestName>. <why it's low value>.`

Use N/A only when the PR adds no tests and no testable logic.

## Not this category

- Whether the production code can be tested goes to Testability.
