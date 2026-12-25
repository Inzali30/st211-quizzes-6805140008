# Lab 04 – Pytest Fixtures

## Overview

This lab demonstrates the use of Pytest fixtures in Python testing. It covers setup and teardown, fixture scopes, shared fixtures using `conftest.py`, database-style fixtures, and factory fixtures.

## Project Structure
```text
LAB-04/
│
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

## Topics Covered

1. **Basic Fixtures:** Using `@pytest.fixture` to prepare reusable test data.
2. **Setup and Teardown:** Preparing resources before tests and cleaning them up afterward.
3. **Fixture Scope:** Understanding function, module, and session scopes.
4. **Shared Fixtures:** Using `conftest.py` to share fixtures across multiple test files.
5. **Database-Style Fixtures:** Managing setup and cleanup of simulated database connections.
6. **Factory Fixtures:** Creating multiple objects with different values using fixtures.

## Testing

Run all tests using:

    pytest -v

### Expected Results

- Total Tests: 23
- Passed: 23
- Failed: 0
- Skipped: 0

**Actual Test Result:** 23 passed

## Conclusion

Successfully completed Lab 04 exercises and demonstrated the use of Pytest fixtures, fixture scopes, setup and teardown, shared fixtures, and factory fixtures. All 23 tests passed successfully.
