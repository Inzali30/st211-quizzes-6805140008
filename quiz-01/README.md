# Quiz 01 – Roman Numeral Converter

This project focuses on developing a Roman numeral conversion program in Python and verifying its functionality through pytest.

## Testing Scope

The test cases check the following scenarios:

- Conversion of individual Roman numeral characters
- Handling of combinations of Roman numerals
- Correct processing of subtractive notation
- Support for lowercase and uppercase input
- Detection of invalid Roman numeral formats

## Executing the Tests

Run the following command in the terminal:

```bash
pytest test_solution.py -v
```

## Test Execution Results

The following output shows the results of the five test cases:

```text
test_solution.py::test_single_symbol PASSED
test_solution.py::test_multiple_symbols PASSED
test_solution.py::test_subtractive_notation PASSED
test_solution.py::test_mixed_case PASSED
test_solution.py::test_invalid_roman PASSED

============================== 5 passed in 0.00s ==============================
```
