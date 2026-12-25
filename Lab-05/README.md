# Lab 05 – Parameterized and Data-Driven Testing

## Overview

This lab introduces parameterized and data-driven testing using Python and pytest. It demonstrates how to test multiple inputs using a single test function, combine parameters, create readable test IDs, parameterize fixtures, and load test data from external JSON and CSV files.

## Learning Objectives

- Understand parameterized testing using pytest.
- Test multiple inputs with a single test function.
- Combine multiple parameters using cross-product testing.
- Create readable test case IDs.
- Use parameterized fixtures for different configurations.
- Load test data from external JSON and CSV files.
- Apply data-driven testing techniques.

## Project Structure

```text
Lab-05/
├── README.md
├── mathutils.py
├── test_param.py
├── test_factorial.py
├── test_multi.py
├── discount.py
├── test_discount.py
├── test_discount_errors.py
├── test_default_ids.py
├── test_custom_ids.py
├── test_param_ids.py
├── test_param_marks.py
├── test_param_fixture.py
├── test_browsers.py
├── test_cases.json
├── test_data_driven.py
├── logins.csv
├── validate.py
└── test_csv_driven.py
```

## File Descriptions

| File | Description |
|---|---|
| mathutils.py | Contains even-number checking and factorial functions. |
| test_param.py | Tests even and odd numbers using parameterization. |
| test_factorial.py | Tests factorial calculations with expected results. |
| test_multi.py | Demonstrates multiple parameter combinations. |
| discount.py | Contains discount calculation functionality. |
| test_discount.py | Tests different discount scenarios. |
| test_discount_errors.py | Tests invalid discount percentages. |
| test_default_ids.py | Demonstrates automatically generated test IDs. |
| test_custom_ids.py | Uses custom IDs for readable test cases. |
| test_param_ids.py | Uses pytest.param to assign individual test IDs. |
| test_param_marks.py | Demonstrates expected failures using xfail. |
| test_param_fixture.py | Demonstrates parameterized fixtures. |
| test_browsers.py | Tests different browser configurations using fixtures. |
| test_cases.json | Stores external test data in JSON format. |
| test_data_driven.py | Loads JSON data for automated testing. |
| logins.csv | Stores login validation test data. |
| validate.py | Contains login validation functionality. |
| test_csv_driven.py | Loads CSV data for automated login testing. |

## Step 1 – Basic Parameterization

Introduced `@pytest.mark.parametrize` to execute one test function with multiple input values.

**Topics Covered:**

- Testing multiple even and odd numbers.
- Testing factorial calculations.
- Using input and expected output tuples.
- Understanding independent test execution.

## Step 2 – Multiple Parameters

Learned how to combine multiple parameters and test different input combinations.

**Topics Covered:**

- Stacking multiple `@pytest.mark.parametrize` decorators.
- Understanding cross-product testing.
- Testing discount calculations.
- Testing invalid inputs using `pytest.raises()`.
- Comparing stacked decorators with tuple parameterization.

## Step 3 – Parameter IDs and Readability

Learned how to make parameterized test results easier to understand.

**Topics Covered:**

- Understanding automatically generated test IDs.
- Using `ids=` to create custom test names.
- Using `pytest.param()` for individual test case IDs.
- Applying `pytest.mark.xfail` to expected failures.
- Understanding XFAIL and XPASS results.

## Step 4 – Parameterized Fixtures

Learned how to use parameterized fixtures to test different configurations automatically.

**Topics Covered:**

- Using `@pytest.fixture(params=...)`.
- Understanding `request.param`.
- Testing different database configurations.
- Testing multiple browser configurations.
- Using `yield` for setup and teardown.
- Understanding the difference between parameterized tests and fixtures.

## Step 5 – Data-Driven Testing

Learned how to separate test data from test logic using external files.

**JSON Testing**

- Creating external JSON test data.
- Loading data using Python's `json` module.
- Using parameterized tests with external JSON data.

**CSV Testing**

- Creating CSV test datasets.
- Reading CSV files using `csv.DictReader()`.
- Converting CSV values into appropriate data types.
- Testing login validation with multiple datasets.

## Key Techniques

| Technique | Purpose |
|---|---|
| `@pytest.mark.parametrize` | Tests multiple inputs using one function. |
| Stacked parameterization | Tests all combinations of multiple parameters. |
| `ids=` | Creates readable test case names. |
| `pytest.param()` | Customizes individual test cases. |
| `pytest.mark.xfail` | Marks expected failures. |
| `fixture(params=...)` | Tests multiple fixture configurations. |
| JSON and CSV | Store and load external test data. |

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

Run basic parameterization:

```bash
pytest test_param.py test_factorial.py -v
```

Run multiple parameter tests:

```bash
pytest test_multi.py test_discount.py test_discount_errors.py -v
```

Run parameter ID tests:

```bash
pytest test_default_ids.py test_custom_ids.py test_param_ids.py test_param_marks.py -v
```

Run parameterized fixtures:

```bash
pytest test_param_fixture.py test_browsers.py -v
```

Run JSON and CSV data-driven tests:

```bash
pytest test_data_driven.py test_csv_driven.py -v
```

## Test Results

The lab includes multiple test suites covering basic parameterization, multiple parameters, custom test IDs, parameterized fixtures, and external data-driven testing.

To verify the complete test results, run:

```bash
pytest -v
```

The final passed, failed, skipped, and expected-failure counts can be recorded after executing the complete test suite.

## Test Results

The complete test suite produced the following results:

| Result | Count |
|---|---:|
| Passed | 57 |
| Failed | 0 |
| Skipped | 0 |
| XFailed (Expected Failure) | 1 |
| **Total** | **58** |

**Actual Test Result:** 57 passed, 1 xfailed.

The XFailed test is intentional and demonstrates how pytest handles a known bug that is expected to fail.

## Conclusion

Successfully completed Lab 05 exercises and demonstrated the use of parameterized and data-driven testing with pytest. Learned how to test multiple inputs efficiently, combine parameters, create readable test IDs, use parameterized fixtures, and load external test data from JSON and CSV files. These techniques help reduce repetitive code and improve test coverage, readability, and maintainability.
