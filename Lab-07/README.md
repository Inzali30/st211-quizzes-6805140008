# Lab 07 – Code Coverage and Quality Metrics

## 1. Overview

This lab explores how code coverage can be used to evaluate software testing. Using Python, pytest, and pytest-cov, coverage reports are generated to identify which parts of a program have been tested and which still need attention.

The exercises cover statement coverage, branch coverage, coverage configuration, and the importance of writing meaningful test cases.

## 2. Learning Objectives

- Install and use pytest-cov.
- Generate and understand coverage reports.
- Identify untested code and improve test cases.
- Understand statement coverage and branch coverage.
- Configure coverage settings and minimum coverage requirements.
- Recognize the limitations of coverage percentages.

## 3. Project Structure

    Lab-07/
    │
    ├── .coveragerc
    ├── README.md
    ├── access.py
    ├── shipping.py
    ├── test_access_complete.py
    ├── test_access_weak.py
    ├── test_misleading.py
    ├── test_shipping.py
    ├── test_shipping_complete.py
    └──  utils.py

*Note: The HTML coverage report is generated locally in the `htmlcov/` folder and is not included in this repository.*

## 4. File Descriptions

| File | Description |
|---|---|
| `access.py` | Contains the access control function. |
| `shipping.py` | Handles shipping cost calculations and free shipping eligibility. |
| `utils.py` | Demonstrates excluding selected code from coverage measurement. |
| `test_access_complete.py` | Tests all access control conditions. |
| `test_access_weak.py` | Demonstrates incomplete branch testing. |
| `test_misleading.py` | Shows why executing code without meaningful assertions is insufficient. |
| `test_shipping.py` | Tests basic and express shipping calculations. |
| `test_shipping_complete.py` | Covers additional shipping conditions and error handling. |
| `.coveragerc` | Contains the coverage measurement configuration. |

## 5. Practical Exercises

### Step 1 – Initial Coverage Measurement

Installed pytest and pytest-cov to measure how much of the source code is executed during testing.

Install the required packages:

```bash
pip install pytest pytest-cov
```

Run the initial shipping tests:

```bash
python -m pytest --cov=shipping test_shipping.py
```

The initial tests covered basic and express shipping calculations but left some conditions untested.

### Step 2 – Coverage Reports

Used terminal reports to identify missing lines and understand which parts of the program needed additional tests.

Display uncovered line numbers:

```bash
python -m pytest --cov=shipping --cov-report=term-missing test_shipping.py
```

Generate an HTML report:

```bash
python -m pytest --cov=shipping --cov-report=html test_shipping.py
```

Open the report:

```bash
open htmlcov/index.html
```

The HTML report provides a visual view of covered and uncovered source code. It is generated locally and does not need to be uploaded to GitHub unless required.

### Step 3 – Improving Test Coverage

Added test cases to cover the conditions that were missing from the initial shipping tests.

The additional cases included:

- Invalid shipping weight.
- Heavy-package surcharge.
- Free shipping eligibility.
- Basic shipping calculation.
- Express shipping calculation.

Run the completed shipping tests:

```bash
python -m pytest --cov=shipping --cov-report=term-missing test_shipping_complete.py
```

The completed tests achieved 100% statement and branch coverage for `shipping.py`.

### Step 4 – Branch Coverage

Used the access control example to compare statement coverage with branch coverage.

The weak test cases demonstrate that executing every statement does not necessarily mean every possible decision outcome has been tested.

Run the weak tests:

```bash
python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_weak.py
```

Additional test cases were then created to cover all combinations of user roles and account activity.

Run the complete tests:

```bash
python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_complete.py
```

The complete tests achieved 100% branch coverage for `access.py`.

### Step 5 – Coverage Configuration and Limitations

Created `.coveragerc` to keep coverage settings in one place.

The configuration includes:

- Enabling branch coverage.
- Excluding test files and virtual environments.
- Displaying missing lines.
- Setting an 80% minimum coverage requirement.
- Defining the HTML report directory.

Check the minimum coverage requirement:

```bash
python -m pytest --cov=shipping --cov-fail-under=80 test_shipping_complete.py
```

The `utils.py` example demonstrates how `# pragma: no cover` excludes selected code from coverage measurement.

The `test_misleading.py` example shows that a test may execute code and increase coverage without properly checking whether the result is correct.

## 6. Key Concepts

| Concept | Description |
|---|---|
| Statement Coverage | Measures how many executable statements have been run. |
| Branch Coverage | Measures whether decision outcomes have been tested. |
| Terminal Report | Displays coverage information in the terminal. |
| HTML Report | Shows covered and uncovered code visually. |
| Coverage Threshold | Sets the minimum acceptable coverage percentage. |
| `pytest-cov` | Pytest plugin used to measure code coverage. |
| `--cov-report=term-missing` | Displays uncovered line numbers. |
| `--cov-report=html` | Generates an HTML coverage report. |
| `--cov-branch` | Enables branch coverage measurement. |
| `--cov-fail-under=80` | Requires at least 80% coverage. |
| `# pragma: no cover` | Excludes selected code from coverage measurement. |
| `.coveragerc` | Stores reusable coverage settings. |

## 7. Requirements

The lab uses the following tools:

- Python 3
- pytest
- pytest-cov
- Visual Studio Code or another Python editor

Install the dependencies:

```bash
pip install pytest pytest-cov
```

Activate the virtual environment before running the tests.

## 8. Running the Tests

Run the complete test suite:

```bash
python -m pytest -v
```

Run the initial shipping tests:

```bash
python -m pytest --cov=shipping test_shipping.py
```

Run the completed shipping tests:

```bash
python -m pytest --cov=shipping --cov-report=term-missing test_shipping_complete.py
```

Run the weak access tests:

```bash
python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_weak.py
```

Run the complete access tests:

```bash
python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_complete.py
```

Generate an HTML coverage report:

```bash
python -m pytest --cov=shipping --cov-report=html test_shipping_complete.py
```

Open the report on macOS:

```bash
open htmlcov/index.html
```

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

The uploaded shipping coverage report confirms:

- 100% statement coverage.
- 100% branch coverage.
- 11 statements covered.
- 0 missing statements.
- 0 partial branches.

## 10. Conclusion

This lab provided practical experience in measuring code coverage and improving test quality using pytest and pytest-cov. The exercises demonstrated how coverage reports can identify untested code and how branch coverage helps evaluate decision paths.

It also showed that a high coverage percentage does not automatically guarantee reliable software. Meaningful assertions and well-designed test cases are necessary to verify that the program behaves correctly.
