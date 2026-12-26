# st211-quizzes-6805140003

This repository brings together the lab assignments and quizzes completed for the **192-211 Automated Software Testing** course. It contains Python exercises, practical testing tasks, and examples of automated testing with `pytest`.

All work is arranged into separate folders based on lab and quiz numbers for easier access and organization.

## Author Information

- **Name:** Chu Myat Sandi Tun
- **Student ID:** 6805140003

## Folder Organization

```text
st211-quizzes-6805140003/
│
├── Lab-01/       # Introduction to Software Testing
├── Lab-02/       # Test Structure and Assertions
├── Lab-03/       # Working with Pytest Features
├── Lab-04/       # Fixtures and Test Preparation
├── Lab-05/       # Parameterization and Data-Driven Tests
├── Lab-06/       # Mocking Techniques and Test Doubles
├── Lab-07/       # Coverage Analysis and Code Quality
│
├── quiz-01/      # Roman Numeral Converter Tests
│
├── .gitignore
└── README.md
```

Every lab and quiz directory includes the relevant Python files and test scripts, along with a README.md containing explanations, key concepts, and instructions for executing the exercises.

## Tools and Technologies

- **Python:** Used to implement the programming exercises.
- **pytest:** Used to create and execute automated test cases.
- **pytest-cov:** Used to examine code coverage.
- **Git and GitHub:** Used to manage source code and track project changes.

## Working Environment

The following setup was used while completing the exercises:

- **Operating System:** macOS
- **Python Version:** 3.13.3
- **Test Framework:** pytest
- **Coverage Plugin:** pytest-cov (Lab-07)
- **Editor:** Visual Studio Code

## How to Execute Tests

First, open the directory of the lab or quiz you want to test.

For example, to execute the tests in Lab-01:

```bash
cd Lab-01
python -m pytest -v
```

To execute an individual test file:

```bash
python -m pytest test_calculator.py -v
```

For Quiz-01, use:

```bash
cd quiz-01
python -m pytest -v
```

**Important:** Certain exercises are designed to demonstrate particular pytest features, settings, or expected test failures. Check the README.md within the relevant folder before running them.

## Topics Practiced

Throughout these exercises, the following testing concepts were covered:

- Basic software testing principles and assertions
- Test structure, organization, and independence
- Pytest features, including markers, skipping, and strictness
- Fixtures, setup and teardown procedures, and fixture scopes
- Parameterized tests and data-driven approaches
- Mock objects, patching, and test doubles
- Statement coverage and branch coverage
- Creating, organizing, and running automated tests
