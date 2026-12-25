# Lab 1 – Testing Fundamentals

## Overview
This lab introduces the fundamentals of automated software testing using Python and pytest. It covers writing test functions, using assertions, testing calculator functions, understanding test results, and handling exceptions.

## Learning Objectives
- Set up a Python environment and install pytest.
- Write and execute automated test functions.
- Understand assertions and test results.
- Apply the Arrange, Act, Assert (AAA) testing pattern.
- Identify and fix failing tests.
- Test exceptions using `pytest.raises()`.
- Practise pytest commands for debugging and test execution.

## Project Structure

```text
Lab-01/
├── README.md
├── calculator.py
├── test_calculator.py
├── test_exceptions.py
├── test_failing.py
├── test_first.py
└── test_output.py
```

## File Descriptions

| File | Description |
|---|---|
| calculator.py | Contains basic calculator functions. |
| test_first.py | Tests arithmetic, strings, and lists. |
| test_calculator.py | Tests calculator functions using the AAA pattern. |
| test_failing.py | Demonstrates failing tests and corrections. |
| test_exceptions.py | Tests exception handling. |
| test_output.py | Demonstrates print output during testing. |

## Topics Covered

1. **Basic Testing:** Writing and executing test functions using pytest.
2. **Assertions:** Checking expected results using Python assert statements.
3. **AAA Pattern:** Organizing tests into Arrange, Act, and Assert steps.
4. **Test Failures:** Identifying and correcting failed tests.
5. **Exception Testing:** Using `pytest.raises()` to verify expected exceptions.
6. **Test Output:** Displaying print statements during test execution.

## Requirements

- Python 3
- pytest

Install pytest:

```bash
pip install pytest
```

## How to Run Tests

Run all tests:

```bash
pytest -v
```

Run a specific test file:

```bash
pytest test_calculator.py -v
```

Display print output:

```bash
pytest test_output.py -s
```

Run a specific test:

```bash
pytest test_first.py::test_addition -v
```

## Test Results

All 12 automated tests passed successfully.

```text
12 passed
```

## Conclusion

Through this lab, I gained practical experience with automated software testing using pytest. I learned how to write test cases, verify expected results, identify failures, test exceptions, and execute a complete test suite.
