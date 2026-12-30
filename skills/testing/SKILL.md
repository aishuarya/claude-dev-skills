---
name: testing
description: Write tests that catch real defects in Java and React projects. Use when adding features, fixing bugs or asked for tests.
---

# Testing

- For a bug, write the failing test first and see it fail.
- Test behaviour through public interfaces, not private methods.
- Cover success, invalid input, empty, boundaries, permissions and dependency failure.
- Java: JUnit 5; Testcontainers for real database behaviour; slice tests for web layers.
- React: Testing Library, querying by role and label.
- No sleeps, real network or dependence on test order. Inject the clock and random source.
- Never delete or weaken a test to make a build pass. Report the failure.
