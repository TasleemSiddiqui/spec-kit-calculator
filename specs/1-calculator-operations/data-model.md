# Data Model: Calculator Operations

## Entities

### Number

- **Type**: `float`
- **Description**: All calculations will be performed using Python's standard `float` type. This includes integers, which will be treated as floats.

## Validation Rules

- All inputs to the calculator functions must be of a numeric type that can be converted to a `float`.
- Non-numeric inputs will raise a `TypeError`.
