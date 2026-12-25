# Lab 2 – Writing Effective Test Cases

## Overview
This lab focuses on writing effective and reliable automated test cases using Python and pytest. It demonstrates how to organize tests, test different input conditions, and improve test independence.

## Learning Objectives

- Apply the Arrange, Act, Assert (AAA) testing pattern.
- Make tests independent.
- Test edge cases and boundary values.
- Write descriptive test names.
- Perform positive and negative testing.

## Project Structure

```text
Lab-02/
├── README.md
├── bank.py
├── grades.py
├── test_bad_example.py
├── test_bank.py
├── test_dependent.py
├── test_grades.py
├── test_independent.py
├── test_named.py
├── test_negative.py
├── test_positive.py
└── validators.py
```

## File Descriptions

| File | Description |
|---|---|
| bank.py | Contains bank account operations. |
| grades.py | Contains grading system functions. |
| validators.py | Contains input validation functions. |
| test_bad_example.py | Demonstrates poorly designed test cases. |
| test_bank.py | Tests bank account operations. |
| test_dependent.py | Demonstrates dependent tests. |
| test_grades.py | Tests grading and boundary conditions. |
| test_independent.py | Demonstrates independent test cases. |
| test_named.py | Demonstrates descriptive test names. |
| test_negative.py | Tests invalid inputs and negative scenarios. |
| test_positive.py | Tests valid inputs and positive scenarios. |

## Exercises

1. **AAA Pattern:** Testing bank account operations.
2. **Test Independence:** Understanding shared state.
3. **Boundary Testing:** Testing a grading system.
4. **Descriptive Names:** Writing readable test cases.
5. **Positive and Negative Testing:** Validating email and age inputs.

## Topics Covered

1. **AAA Pattern:** Organizing test cases into Arrange, Act, and Assert.
2. **Test Independence:** Ensuring tests can run separately without affecting each other.
3. **Boundary Testing:** Checking values at the limits of accepted conditions.
4. **Descriptive Test Names:** Making test purposes easier to understand.
5. **Positive Testing:** Verifying valid inputs produce expected results.
6. **Negative Testing:** Checking how the system handles invalid inputs.

## Requirements

- Python 3
- pytest

Install pytest:

```bash
pip install pytest
```

## Run Tests

Run all tests:

```bash
pytest -v
```

Run positive tests:

```bash
pytest test_positive.py -v
```

Run negative tests:

```bash
pytest test_negative.py -v
```

Run both suites:

```bash
pytest test_positive.py test_negative.py -v
```

## Test Results

23 tests passed successfully.

```text
23 passed
```

## Conclusion

This lab provided practical experience in designing effective test cases, improving test independence, checking boundary conditions, writing descriptive test names, and validating both valid and invalid inputs.
