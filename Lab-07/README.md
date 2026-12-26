# Lab 07 – Code Coverage and Quality Metrics

## 1. Overview

This lab focuses on measuring code coverage to understand how much of a program is executed during testing. Using Python, pytest, and pytest-cov, different coverage reports are generated to identify untested sections of code and improve test quality.

The exercises also explore line coverage, branch coverage, coverage configuration, and the limitations of relying only on coverage percentages.

## 2. Learning Objectives

- Install and use the pytest-cov plugin.
- Generate and interpret terminal and HTML coverage reports.
- Identify untested statements and improve test cases.
- Understand the difference between line coverage and branch coverage.
- Configure coverage settings and minimum coverage requirements.
- Recognize why high coverage does not always mean good testing.

## 3. Project Structure

    Lab-07/
    │
    ├── README.md
    ├── access.py
    ├── shipping.py
    ├── utils.py
    ├── test_shipping.py
    ├── test_shipping_complete.py
    ├── test_access_weak.py
    ├── test_access_complete.py
    ├── test_misleading.py
    ├── htmlcov/
    └── .coveragerc

## 4. File Descriptions

| File | Description |
|---|---|
| `access.py` | Contains the user access control function. |
| `shipping.py` | Contains shipping cost calculations and free shipping eligibility. |
| `utils.py` | Demonstrates excluding selected code from coverage measurement. |
| `test_shipping.py` | Tests basic and express shipping calculations. |
| `test_shipping_complete.py` | Tests additional shipping conditions and error handling. |
| `test_access_weak.py` | Demonstrates incomplete branch testing. |
| `test_access_complete.py` | Tests all access control conditions. |
| `test_misleading.py` | Demonstrates a test that executes code without meaningful verification. |
| `.coveragerc` | Stores coverage configuration settings. |
| `htmlcov/` | Contains the generated HTML coverage report. |

## 5. Practical Exercises

### Step 1 – Installing and Running Coverage

Installed pytest and pytest-cov to measure how much of the program is executed during testing.

Install the required packages:

    pip install pytest pytest-cov

Run the initial shipping tests:

    python -m pytest --cov=shipping test_shipping.py

The initial tests cover basic and express shipping calculations while leaving other conditions untested.

### Step 2 – Reading Coverage Reports

Used terminal reports to identify uncovered lines and understand which parts of the program needed additional tests.

Display missing line numbers:

    python -m pytest --cov=shipping --cov-report=term-missing test_shipping.py

Generate an HTML coverage report:

    python -m pytest --cov=shipping --cov-report=html test_shipping.py

Open the generated report:

    open htmlcov/index.html

The HTML report provides a visual representation of the source code, showing covered and uncovered lines.

### Step 3 – Finding and Fixing Coverage Gaps

Additional test cases were created to cover previously untested shipping conditions.

The tests include:

- Invalid weight handling.
- Heavy-package shipping surcharge.
- Free shipping eligibility.
- Basic shipping calculations.
- Express shipping calculations.

Run the complete shipping tests:

    python -m pytest --cov=shipping --cov-report=term-missing test_shipping_complete.py

The completed shipping tests achieved 100% coverage.

### Step 4 – Branch Coverage

Compared line coverage with branch coverage using an access control example.

The weak tests demonstrate that executing every line does not necessarily mean every possible decision path has been tested.

Run the weak tests:

    python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_weak.py

Additional tests were created to cover all combinations of user roles and account status.

Run the complete branch tests:

    python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_complete.py

The complete access tests achieved 100% branch coverage.

### Step 5 – Coverage Configuration and Limitations

Created `.coveragerc` to manage coverage settings consistently.

The configuration includes:

- Enabling branch coverage.
- Excluding test files and virtual environments.
- Displaying missing lines.
- Setting an 80% minimum coverage requirement.
- Configuring the HTML report directory.

Check the minimum coverage requirement:

    python -m pytest --cov=shipping --cov-fail-under=80 test_shipping_complete.py

The `utils.py` exercise demonstrates how `# pragma: no cover` excludes selected code from coverage measurement.

The `test_misleading.py` exercise demonstrates that a test can execute code and increase coverage without properly verifying its result.

## 6. Key Concepts and Techniques

| Concept | Description |
|---|---|
| Line Coverage | Measures whether individual lines of code have been executed. |
| Branch Coverage | Checks whether different paths through conditional statements have been executed. |
| Terminal Report | Displays coverage information directly in the terminal. |
| HTML Report | Provides a visual representation of covered and uncovered code. |
| Coverage Threshold | Defines the minimum acceptable coverage percentage. |
| `pytest-cov` | Pytest plugin used to measure code coverage. |
| `--cov-report=term-missing` | Displays uncovered line numbers. |
| `--cov-report=html` | Generates an HTML coverage report. |
| `--cov-branch` | Enables branch coverage measurement. |
| `--cov-fail-under=80` | Enforces a minimum coverage requirement of 80%. |
| `# pragma: no cover` | Excludes selected lines from coverage measurement. |
| `.coveragerc` | Stores reusable coverage configuration settings. |

## 7. Requirements

The project uses the following tools:

- Python 3
- pytest
- pytest-cov
- Visual Studio Code or another Python editor

Install the required dependencies:

    pip install pytest pytest-cov

Activate the virtual environment before running the tests.

## 8. How to Run Tests

Run the complete test suite:

    python -m pytest -v

Run the initial shipping tests:

    python -m pytest --cov=shipping test_shipping.py

Run the complete shipping tests:

    python -m pytest --cov=shipping --cov-report=term-missing test_shipping_complete.py

Run the weak access tests:

    python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_weak.py

Run the complete access tests:

    python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_complete.py

Generate an HTML report:

    python -m pytest --cov=shipping --cov-report=html test_shipping_complete.py

Open the HTML report:

    open htmlcov/index.html

## 9. Test Results

The complete test suite finished successfully.

| Test File | Result |
|---|---:|
| `test_shipping.py` | 2 passed |
| `test_shipping_complete.py` | 5 passed |
| `test_access_weak.py` | 2 passed |
| `test_access_complete.py` | 4 passed |
| `test_misleading.py` | 1 passed |
| **Total** | **14 passed** |

### Coverage Summary

| Module | Statement Coverage | Branch Coverage |
|---|---:|---:|
| `shipping.py` | 100% | 100% |
| `access.py` | 100% | 100% |

**Final Test Status:**

- Passed: 14
- Failed: 0
- Skipped: 0
- Total: 14

The shipping coverage report also confirmed:

- 100% statement coverage.
- 100% branch coverage.
- 0 missing statements.
- 0 partial branches.

## 10. Conclusion

This lab provided practical experience in measuring code coverage and improving test quality using pytest and pytest-cov. It demonstrated how coverage reports help identify untested code and how branch coverage provides a more detailed view of testing completeness.

The exercises also highlighted that high coverage alone does not guarantee reliable software. Meaningful assertions and well-designed test cases are essential for verifying correct program behavior.
