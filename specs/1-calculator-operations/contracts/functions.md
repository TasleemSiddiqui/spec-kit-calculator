# Function Contracts: Calculator Operations

This document defines the function signatures for the calculator operations.

## `add(a: float, b: float) -> float`

- **Description**: Adds two numbers.
- **Parameters**:
  - `a` (`float`): The first number.
  - `b` (`float`): The second number.
- **Returns**: (`float`) The sum of `a` and `b`.
- **Raises**: (`TypeError`) If `a` or `b` are not numbers.

## `subtract(a: float, b: float) -> float`

- **Description**: Subtracts the second number from the first.
- **Parameters**:
  - `a` (`float`): The first number.
  - `b` (`float`): The second number.
- **Returns**: (`float`) The difference of `a` and `b`.
- **Raises**: (`TypeError`) If `a` or `b` are not numbers.

## `multiply(a: float, b: float) -> float`

- **Description**: Multiplies two numbers.
- **Parameters**:
  - `a` (`float`): The first number.
  - `b` (`float`): The second number.
- **Returns**: (`float`) The product of `a` and `b`.
- **Raises**: (`TypeError`) If `a` or `b` are not numbers.

## `divide(a: float, b: float) -> float`

- **Description**: Divides the first number by the second.
- **Parameters**:
  - `a` (`float`): The numerator.
  - `b` (`float`): The denominator.
- **Returns**: (`float`) The quotient of `a` and `b`.
- **Raises**:
  - `TypeError`: If `a` or `b` are not numbers.
  - `ValueError`: If `b` is zero. (Note: Division by zero is out of scope for the initial implementation but the error handling is defined here).
