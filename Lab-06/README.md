# Lab 06 – Mocking and Test Doubles

## Overview

This lab introduces mocking and test doubles using Python and pytest. It demonstrates how to replace real dependencies with mock objects to create fast, reliable, and predictable unit tests.

## Learning Objectives

- Understand why mocking is important in unit testing.
- Create Mock objects and configure return values.
- Use dependency injection to replace real dependencies.
- Patch functions and methods using `patch()` and `patch.object()`.
- Verify method calls, arguments, and call counts.
- Simulate exceptions and retry scenarios.
- Control time and random values during testing.
- Understand the difference between `return_value` and `side_effect`.

## Project Structure

```text
Lab-06/
├── README.md
├── app.py
├── app2.py
├── date_utils.py
├── notifications.py
├── payment.py
├── payment_2.py
├── retry.py
├── return_value_example.py
├── test_date_utils.py
├── test_mock_basics.py
├── test_mock_exceptions.py
├── test_mock_time.py
├── test_notifications.py
├── test_patch_method.py
├── test_patch_method_2.py
├── test_payment.py
├── test_problem.py
├── test_retry.py
├── test_return_value_example.py
├── test_return_values.py
├── test_side_effect_func.py
├── test_solution_preview.py
├── test_verify_calls.py
├── test_verify_payment.py
├── test_weather_patch.py
└── weather.py
```

## File Descriptions

| File | Description |
|---|---|
| `weather.py` | Contains random temperature and weather description functions. |
| `test_problem.py` | Demonstrates a weak test using random values. |
| `test_solution_preview.py` | Tests controlled weather conditions using patching. |
| `test_mock_basics.py` | Demonstrates basic Mock objects and their attributes. |
| `payment.py` | Contains payment gateway and order processing classes. |
| `test_payment.py` | Tests order processing using a mock gateway. |
| `test_return_values.py` | Demonstrates multiple return values using `side_effect`. |
| `return_value_example.py` | Contains a UserService example using a database dependency. |
| `test_return_value_example.py` | Tests username retrieval using a mocked database. |
| `notifications.py` | Contains email sending and notification functions. |
| `test_notifications.py` | Tests notifications without sending real emails. |
| `date_utils.py` | Contains current-year and report-name functions. |
| `test_date_utils.py` | Demonstrates patching with a decorator. |
| `test_weather_patch.py` | Tests weather conditions using decorator patching. |
| `app.py` | Demonstrates importing and using the requests module. |
| `app2.py` | Demonstrates importing a function directly for patching. |
| `payment_2.py` | Contains an alternative payment gateway implementation. |
| `test_patch_method.py` | Demonstrates `patch.object()` on a class method. |
| `test_patch_method_2.py` | Tests the alternative payment implementation using `patch.object()`. |
| `test_verify_calls.py` | Tests mock calls, arguments, and call counts. |
| `test_verify_payment.py` | Verifies payment calls and invalid payment handling. |
| `test_mock_exceptions.py` | Simulates payment gateway failures. |
| `retry.py` | Contains payment retry functionality. |
| `test_retry.py` | Tests successful retries and failure after all attempts. |
| `test_mock_time.py` | Demonstrates mocking the system clock. |
| `test_side_effect_func.py` | Demonstrates dynamic side effects using a function. |

## Step 1 – Why Mock?

Learned why real dependencies can make tests slow, unreliable, and unsafe.

Topics Covered:
- Understanding problems caused by random values.
- Testing weather descriptions with unpredictable temperatures.
- Using `patch()` to control dependencies.
- Comparing weak tests with deterministic tests.

## Step 2 – Mock Objects and Return Values

Learned how to create mock objects and control their behavior.

Topics Covered:
- Creating Mock objects.
- Configuring `return_value`.
- Assigning and accessing mock attributes.
- Using dependency injection.
- Understanding `return_value` and `side_effect`.
- Providing multiple return values using a list.
- Testing predefined return values.

## Step 3 – Patching Dependencies

Learned how to temporarily replace real functions and methods during testing.

Topics Covered:
- Patching functions using `patch()`.
- Using `patch()` as a decorator.
- Using `patch.object()` to replace class methods.
- Understanding different import styles when patching.
- Preventing real email operations during tests.
- Patching dependencies where they are used.
- Testing alternative payment implementations.

## Step 4 – Verifying Calls

Learned how to verify interactions between the code under test and its dependencies.

Topics Covered:
- Using `assert_called()`.
- Using `assert_called_once()`.
- Checking arguments with `assert_called_with()`.
- Checking exact calls with `assert_called_once_with()`.
- Checking call counts.
- Using `assert_not_called()` to verify that invalid operations are not performed.

## Step 5 – Exceptions and Side Effects

Learned how to simulate failures and control changing results.

Topics Covered:
- Raising exceptions using `side_effect`.
- Testing payment gateway failures.
- Simulating retry attempts.
- Mocking system time.
- Using functions as dynamic side effects.

## Key Techniques

| Technique | Purpose |
|---|---|
| `Mock()` | Creates a fake object for testing. |
| `return_value` | Sets a fixed return value. |
| `side_effect` | Raises exceptions, returns sequences, or calculates results. |
| `patch()` | Temporarily replaces a dependency. |
| `patch.object()` | Replaces a specific object attribute or method. |
| `assert_called_once_with()` | Verifies one call with specific arguments. |
| `assert_not_called()` | Verifies that a method was never called. |
| `Mock(spec=X)` | Restricts a mock to a real object's interface. |

## Requirements

- Python 3
- pytest
- unittest.mock (included in Python standard library)

Install pytest:

```bash
pip install pytest
```

## How to Run Tests

Run all tests:

```bash
pytest -v
```

Run Step 1:

```bash
pytest test_problem.py test_solution_preview.py -v
```

Run Step 2:

```bash
pytest test_mock_basics.py test_payment.py test_return_values.py test_return_value_example.py -v
```

Run Step 3:

```bash
pytest test_notifications.py test_date_utils.py test_weather_patch.py test_patch_method.py test_patch_method_2.py -v
```

Run Step 4:

```bash
pytest test_verify_calls.py test_verify_payment.py -v
```

Run Step 5:

```bash
pytest test_mock_exceptions.py test_retry.py test_mock_time.py test_side_effect_func.py -v
```

## Test Results

The complete test suite was executed successfully.

| Result | Count |
|---|---:|
| Passed | 25 |
| Failed | 0 |
| Skipped | 0 |
| XFailed | 0 |
| **Total** | **25** |

**Execution time:** 0.06 seconds

## Conclusion

Successfully completed Lab 06 exercises and demonstrated mocking and test doubles using Python and pytest. Learned how to create mock objects, replace dependencies, verify interactions, and simulate exceptions and retry scenarios. These techniques help make unit tests faster, safer, and more reliable.
