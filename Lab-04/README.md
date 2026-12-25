# Lab 04 – Pytest Fixtures

## Overview

This lab demonstrates the use of Pytest fixtures in Python testing. It covers setup and teardown, fixture scopes, shared fixtures using `conftest.py`, database-style fixtures, and factory fixtures.

## Learning Objectives

- Understand how pytest fixtures work.
- Use setup and teardown to manage test resources.
- Understand function, module, and session fixture scopes.
- Share fixtures across multiple test files using `conftest.py`.
- Create database-style fixtures.
- Use factory fixtures to generate multiple test objects.

## Project Structure

```text
Lab-04/
├── README.md
├── bank.py
├── conftest.py
├── test_after.py
├── test_before.py
├── test_db_style.py
├── test_factory.py
├── test_factory_advanced.py
├── test_scope.py
├── test_session.py
├── test_shared_a.py
├── test_shared_b.py
└── test_teardown.py
```

## File Descriptions

| File | Description |
|---|---|
| bank.py | Contains bank-related functions used in testing. |
| conftest.py | Defines shared fixtures for multiple test files. |
| test_after.py | Demonstrates actions performed after testing. |
| test_before.py | Demonstrates setup before testing. |
| test_db_style.py | Demonstrates database-style fixture management. |
| test_factory.py | Tests factory fixtures for creating objects. |
| test_factory_advanced.py | Demonstrates advanced factory fixtures. |
| test_scope.py | Tests different fixture scopes. |
| test_session.py | Demonstrates session-scoped fixtures. |
| test_shared_a.py | Uses shared fixtures from conftest.py. |
| test_shared_b.py | Demonstrates fixture sharing across test files. |
| test_teardown.py | Demonstrates cleanup after tests. |

## Topics Covered

1. **Basic Fixtures:** Using `@pytest.fixture` to prepare reusable test data.
2. **Setup and Teardown:** Preparing resources before tests and cleaning them up afterward.
3. **Fixture Scope:** Understanding function, module, and session scopes.
4. **Shared Fixtures:** Using `conftest.py` to share fixtures across multiple test files.
5. **Database-Style Fixtures:** Managing setup and cleanup of simulated database connections.
6. **Factory Fixtures:** Creating multiple objects with different values using fixtures.

## Requirements

- Python 3
- pytest

Install pytest:

```bash
pip install pytest
```

## Testing

Run all tests:

```bash
pytest -v
```

## Expected Results

| Result | Count |
|---|---:|
| Total Tests | 23 |
| Passed | 23 |
| Failed | 0 |
| Skipped | 0 |

**Actual Test Result:** 23 passed.

## Conclusion

Successfully completed Lab 04 exercises and demonstrated the use of pytest fixtures, fixture scopes, setup and teardown, shared fixtures, and factory fixtures. All 23 tests passed successfully.
