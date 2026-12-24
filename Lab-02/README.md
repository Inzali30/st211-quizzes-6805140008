
# Lab 2 – Writing Effective Test Cases
## Overview

This lab focuses on writing effective and reliable automated test cases using Python and pytest.

## Learning Objectives

- Apply the AAA testing pattern.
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

## Exercises

1. AAA Pattern – Testing bank account operations.
2. Test Independence – Understanding shared state.
3. Boundary Testing – Testing a grading system.
4. Descriptive Names – Writing readable test cases.
5. Positive and Negative Testing – Validating email and age inputs.

## Requirements

- Python 3
- pytest

Install pytest:

    pip install pytest

## Run Tests

Run all tests:

    pytest -v

Run positive tests:

    pytest test_positive.py -v

Run negative tests:

    pytest test_negative.py -v

Run both suites:

    pytest test_positive.py test_negative.py -v

## Expected Results

23 tests passed successfully.

## Conclusion

This lab provided practical experience in designing effective test cases, improving test independence, checking boundary conditions, writing descriptive test names, and validating both valid and invalid inputs.
