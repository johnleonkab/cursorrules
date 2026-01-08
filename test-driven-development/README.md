# Test-Driven Development Project

This project enforces a strict Test-Driven Development (TDD) workflow. All code written must adhere to the principles outlined in this document to ensure high-quality, maintainable, and well-tested software.

## The TDD Workflow: Red-Green-Refactor

Every feature or bug fix must follow the Red-Green-Refactor cycle without exception.

1.  **Phase RED (Write a Failing Test)**:
    - Before writing any implementation code, write a new test that describes the desired behavior.
    - Run the test suite and verify that the new test fails for the expected reason.

2.  **Phase GREEN (Make the Test Pass)**:
    - Write the absolute minimum amount of code required to make the failing test pass.
    - Avoid the temptation to add extra logic or handle edge cases not yet covered by a test.

3.  **Phase REFACTOR (Improve the Code)**:
    - With the safety of passing tests, refactor the code to improve its structure, readability, and to remove any duplication.
    - Ensure that all tests continue to pass after refactoring.

## Coding Standards

- **Test Location**: Keep tests close to the source code they are testing (e.g., `src/logic.ts` and `src/logic.test.ts`).
- **Naming**: Use descriptive test names that clearly state the intent, like `it("should [expected behavior] when [scenario]")`.
- **Isolation**: Tests must be independent and not share state with other tests.
- **Mocks**: Use mocks for external dependencies like APIs or databases, but do not mock the internal logic of the unit under test.

## Patterns to Avoid

- ❌ **Implementation First**: Never write production code before you have a failing test for it.
- ❌ **Large Changes**: Avoid writing large chunks of code at once. Work in small increments: write a few lines, run the tests, and repeat.
- ❌ **Ignoring Failures**: If a test fails for an unexpected reason (e.g., a syntax error), fix it before proceeding with implementation.
- ❌ **Overloaded Tests**: Each test should focus on a single, specific behavior.

## Definition of Done

Before a task is considered complete, ensure the following criteria are met:
1.  [ ] Every new line of logic is covered by at least one test.
2.  [ ] The entire test suite passes successfully.
3.  [ ] The code is clean, follows the DRY (Don't Repeat Yourself) principle, and adheres to SOLID principles.
4.  [ ] No placeholder or commented-out code remains.

## Common Pitfalls & Solutions
- **Problem**: "The test is too hard to write." -> **Solution**: This often indicates that the code is too tightly coupled. Refactor the design into smaller, more focused functions with clear dependencies.
- **Problem**: "I'm stuck trying to make the test pass." -> **Solution**: Simplify your approach. You can even start by hardcoding a return value just to get the test to pass (go from Red to Green). You can then refactor to a proper implementation.
