# Lab 1 – Testing Fundamentals and Your First Automated Test
## Overview

This lab introduces the fundamentals of automated software testing using Python and pytest. It covers writing test functions, using assertions, testing calculator functions, understanding test results, and handling exceptions.

## Learning Objectives

- Set up a Python virtual environment and install pytest.
- Write and execute automated test functions.
- Understand assertions and test results.
- Apply the Arrange, Act, Assert (AAA) testing pattern.
- Identify and fix failing tests.
- Test exceptions using `pytest.raises()`.
- Practise pytest commands for debugging and test execution.

## Project Structure

Lab-01/
├── README.md
├── calculator.py
├── test_first.py
├── test_calculator.py
├── test_failing.py
├── test_exceptions.py
└── test_output.py

## Files Description

| File | Description |
|---|---|
| calculator.py | Contains basic calculator functions. |
| test_first.py | Tests arithmetic, strings, and lists. |
| test_calculator.py | Tests calculator functions and AAA pattern. |
| test_failing.py | Demonstrates failing tests and corrections. |
| test_exceptions.py | Tests exception handling. |
| test_output.py | Demonstrates print output during testing. |

## Requirements

- Python 3
- pytest

Install pytest:

    pip install pytest

## How to Run Tests

Run all tests:

    pytest -v

Run a specific test file:

    pytest test_calculator.py -v

Display print output:

    pytest test_output.py -s

Run a specific test:

    pytest test_first.py::test_addition -v

## Test Results

All 12 automated tests passed successfully.

    12 passed

## Conclusion

Through this lab, I gained practical experience with automated software testing using pytest. I learned how to write test cases, verify expected results, identify failures, test exceptions, and execute a complete test suite.
