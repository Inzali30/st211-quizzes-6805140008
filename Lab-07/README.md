# Lab 07 – Code Coverage and Quality Metrics

## 1. Overview

This lab focuses on measuring code coverage to understand how much of a program is executed during testing. Using Python, pytest, and pytest-cov, coverage reports are generated to identify untested sections of code and improve test quality.

The exercises explore statement coverage, branch coverage, coverage reports, configuration settings, and the limitations of relying only on coverage percentages.

## 2. Learning Objectives

- Install and use pytest-cov.
- Generate and interpret terminal and HTML coverage reports.
- Identify untested statements and improve test cases.
- Understand the difference between statement coverage and branch coverage.
- Configure coverage settings and minimum coverage requirements.
- Recognize why high coverage does not always mean good testing.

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
    └── utils.py
    
## 4. File Descriptions

| File | Description |
|---|---|
| `access.py` | Contains the user access control function. |
| `shipping.py` | Handles shipping cost calculations and free shipping eligibility. |
| `utils.py` | Demonstrates excluding selected code from coverage measurement. |
| `test_access_complete.py` | Tests the access control conditions. |
| `test_access_weak.py` | Demonstrates the limitations of incomplete branch testing. |
| `test_misleading.py` | Demonstrates a test that executes code without properly verifying its result. |
| `test_shipping.py` | Tests basic and express shipping calculations. |
| `test_shipping_complete.py` | Tests additional shipping conditions and error handling. |
| `.coveragerc` | Stores coverage configuration settings. |

## 5. Practical Exercises

### Step 1 – Installing and Running Coverage

Created a virtual environment and installed pytest and pytest-cov.

Create the environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

Install the required packages:

```bash
pip install pytest pytest-cov
```

Check the pytest version:

```bash
pytest --version
```

Initially, running pytest directly with the coverage options returned an unrecognized argument error. After checking the installation, the tests were successfully executed using `python -m pytest`.

Run the initial shipping tests:

```bash
python -m pytest --cov=shipping test_shipping.py
```

**Actual result:**

- 2 tests passed.
- 11 statements were measured.
- 3 statements were missed.
- Coverage: 73%.

### Step 2 – Reading Coverage Reports

Used terminal reports to identify uncovered lines.

Display missing line numbers:

```bash
python -m pytest --cov=shipping --cov-report=term-missing test_shipping.py
```

**Actual result:**

| Module | Statements | Missing | Coverage | Missing Lines |
|---|---:|---:|---:|---|
| `shipping.py` | 11 | 3 | 73% | 3, 11, 17 |

Generate an HTML coverage report:

```bash
python -m pytest --cov=shipping --cov-report=html test_shipping.py
```

**Actual result:**

```text
Coverage HTML written to dir htmlcov
2 passed
```

Open the report:

```bash
open htmlcov/index.html
```

The generated HTML report displays covered and uncovered source code. The source was also inspected using:

```bash
cat -n shipping.py
```

The missing lines corresponded to invalid weight handling, the heavy-package surcharge, and the free shipping function.

### Step 3 – Finding and Fixing Coverage Gaps

Added additional test cases to cover the previously missed shipping conditions.

The new tests included:

- Invalid shipping weight.
- Heavy-package surcharge.
- Free shipping eligibility.
- Basic shipping calculation.
- Express shipping calculation.

Run the completed shipping tests:

```bash
python -m pytest --cov=shipping --cov-report=term-missing test_shipping_complete.py
```

**Actual result:**

| Module | Statements | Missing | Coverage |
|---|---:|---:|---:|
| `shipping.py` | 11 | 0 | 100% |

```text
5 passed
100% coverage
```

### Step 4 – Branch Coverage

Used an access control example to compare statement coverage and branch coverage.

First, run the weak access tests without branch measurement:

```bash
python -m pytest --cov=access --cov-report=term-missing test_access_weak.py
```

**Actual result:**

```text
2 passed
access.py: 100% statement coverage
```

Enable branch coverage:

```bash
python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_weak.py
```

The initial weak tests achieved 100% statement coverage but did not cover every branch. An intermediate branch coverage run showed 90% coverage with one partial branch. After the access code and test setup were updated, the later run showed 100% branch coverage.

Run the complete access tests:

```bash
python -m pytest --cov=access --cov-branch --cov-report=term-missing test_access_complete.py
```

**Final actual result:**

| Module | Statements | Missing | Branches | Partial Branches | Coverage |
|---|---:|---:|---:|---:|---:|
| `access.py` | 5 | 0 | 2 | 0 | 100% |

```text
4 passed
100% coverage
```

The complete test cases cover the different combinations of administrator status and account activity.

### Step 5 – Coverage Configuration and Limitations

Created `.coveragerc` to manage coverage settings consistently.

The configuration includes:

- Enabling branch coverage.
- Excluding test files and virtual environments.
- Displaying missing lines.
- Setting an 80% minimum coverage requirement.
- Defining the HTML report directory.

The coverage configuration was applied automatically when running the tests.

Run the shipping tests with the configuration:

```bash
python -m pytest --cov=shipping test_shipping_complete.py
```

**Actual result:**

```text
Required test coverage of 80% reached.
Total coverage: 100%
5 passed
```

Check the minimum coverage requirement explicitly:

```bash
python -m pytest --cov=shipping --cov-fail-under=80 test_shipping_complete.py
```

**Actual result:**

```text
Required test coverage of 80% reached.
Total coverage: 100%
5 passed
```

#### Misleading Test Example

The `test_misleading.py` file demonstrates that executing code does not necessarily mean its behavior has been properly verified.

Run the test:

```bash
python -m pytest --cov=shipping test_misleading.py
```

**Actual result:**

```text
**Actual result:**

- 1 test passed.
- Coverage: 58.82% (displayed as 59%).
- Coverage threshold failure: the required 80% was not reached.
```

The test assertion passed, but the coverage command returned a failure because the measured shipping coverage was below the configured threshold.

This demonstrates that coverage measures code execution rather than the quality of test assertions.

The `utils.py` example also demonstrates the use of `# pragma: no cover` to exclude selected code from coverage measurement.

## 6. Key Concepts and Techniques

| Concept | Description |
|---|---|
| Statement Coverage | Measures whether executable statements have been run. |
| Branch Coverage | Measures whether different decision paths have been tested. |
| Terminal Report | Displays coverage information in the terminal. |
| HTML Report | Provides a visual representation of covered and uncovered code. |
| Coverage Threshold | Defines the minimum acceptable coverage percentage. |
| `pytest-cov` | Pytest plugin used to measure code coverage. |
| `--cov-report=term-missing` | Displays uncovered line numbers. |
| `--cov-report=html` | Generates an HTML coverage report. |
| `--cov-branch` | Enables branch coverage measurement. |
| `--cov-fail-under=80` | Requires at least 80% coverage. |
| `# pragma: no cover` | Excludes selected lines from coverage measurement. |
| `.coveragerc` | Stores reusable coverage configuration settings. |

## 7. Requirements

The project uses the following tools:

- Python 3.13
- pytest
- pytest-cov
- Visual Studio Code or another Python editor

Install the required packages:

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

Generate an HTML report:

```bash
python -m pytest --cov=shipping --cov-report=html test_shipping_complete.py
```

Open the HTML report:

```bash
open htmlcov/index.html
```

## 9. Final Test Results

The complete test suite was executed using:

```bash
python -m pytest -v
```

**Actual terminal result:**

| Test File | Result |
|---|---:|
| `test_access_complete.py` | 4 passed |
| `test_access_weak.py` | 2 passed |
| `test_misleading.py` | 1 passed |
| `test_shipping.py` | 2 passed |
| `test_shipping_complete.py` | 5 passed |
| **Total** | **14 passed** |

```text
14 passed in 0.01s
```

### Coverage Summary

| Module | Statement Coverage | Branch Coverage |
|---|---:|---:|
| `shipping.py` | 100% | 100% |
| `access.py` | 100% | 100% |

The final shipping HTML coverage report confirmed:

- 11 statements covered.
- 0 missing statements.
- 6 branches.
- 0 partial branches.
- 100% overall coverage.

The access coverage report also reached 100% in the complete branch test run.

## 10. Conclusion

This lab provided practical experience in measuring code coverage and improving test quality using pytest and pytest-cov. The exercises demonstrated how coverage reports help identify untested code and how branch coverage provides additional information about decision paths.

The results also showed that passing tests and high coverage percentages do not automatically guarantee reliable software. Meaningful assertions and well-designed test cases are necessary to verify correct program behavior.
