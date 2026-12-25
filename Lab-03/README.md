# Lab 03 – Pytest Testing

## Overview

This lab demonstrates Python testing using pytest. It covers assertions, collections, floating-point comparisons, conditional testing, test markers, skipped tests, expected failures, and a Shopping Cart application.

## Learning Objectives

- Understand different pytest assertions.
- Test lists, dictionaries, and collections.
- Compare floating-point values using pytest.
- Apply conditional testing and test markers.
- Understand skipped tests, XFail, and XPass.
- Test application functionality using pytest.

## Project Structure

```text
Lab-03/
├── README.md
├── pytest.ini
├── shopping.py
├── test_assertions.py
├── test_collections.py
├── test_conditional.py
├── test_floats.py
├── test_markers.py
├── test_shopping.py
├── test_skips.py
├── test_strict.py
└── test_xfail.py
```

## File Descriptions

| File | Description |
|---|---|
| pytest.ini | Contains pytest configuration and test markers. |
| shopping.py | Contains the ShoppingCart application. |
| test_assertions.py | Tests different assertion methods. |
| test_collections.py | Tests lists, dictionaries, and sets. |
| test_conditional.py | Demonstrates conditional test execution. |
| test_floats.py | Tests floating-point comparisons. |
| test_markers.py | Demonstrates smoke, slow, and regression markers. |
| test_shopping.py | Tests ShoppingCart functionality. |
| test_skips.py | Demonstrates skipped tests. |
| test_strict.py | Demonstrates strict test behavior. |
| test_xfail.py | Demonstrates expected failures and unexpected passes. |

## Topics Covered

1. **Assertions:** Testing equality, inequality, comparisons, membership, Boolean values, and None.
2. **Collections:** Testing lists, dictionaries, sorting, and set operations.
3. **Floating-Point Testing:** Using `pytest.approx()` to compare decimal values.
4. **Conditional Testing:** Skipping tests when required conditions are not met.
5. **Test Markers:** Organizing tests into smoke, slow, and regression categories.
6. **Skip Tests:** Skipping tests for unavailable or unimplemented features.
7. **XFail and XPass:** Handling expected failures and unexpected passes.
8. **Shopping Cart:** Testing item addition, item count, and total price calculation.

## Shopping Cart Application

The `shopping.py` file contains a `ShoppingCart` class with three main methods:

- `add(name, price)` – Adds an item to the cart.
- `total()` – Calculates the total price.
- `count()` – Returns the number of items.

The `test_shopping.py` file tests these functions.

## Requirements

- Python 3
- pytest

Install pytest:

```bash
pip install pytest
```

## Running the Tests

Run all tests:

```bash
pytest -v
```

Run specific test categories:

```bash
pytest -m smoke -v
pytest -m slow -v
pytest -m regression -v
```

## Test Results

The test suite produced the following results:

| Result | Count |
|---|---:|
| Passed | 22 |
| Skipped | 1 |
| XFailed | 1 |
| XPassed | 1 |
| **Total** | **25** |

**Explanation:**
- **Passed:** Tests completed successfully.
- **Skipped:** Tests were intentionally not executed.
- **XFailed:** Tests failed as expected.
- **XPassed:** Tests passed even though failure was expected.

## Conclusion

This lab provided practical experience with pytest and different testing techniques. It demonstrated how to write, organize, execute, and manage automated tests to improve software quality and reliability.
