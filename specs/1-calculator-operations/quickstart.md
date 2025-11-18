# Quickstart: Calculator Operations

This guide provides a quick overview of how to use the calculator functions.

## Installation

This is a library within the project and does not require separate installation. You can import the functions from the `calculator.operations` module.

## Usage

### Addition
```python
from calculator.operations import add

result = add(5, 10)
print(result)  # Output: 15.0
```

### Subtraction
```python
from calculator.operations import subtract

result = subtract(10, 5)
print(result)  # Output: 5.0
```

### Multiplication
```python
from calculator.operations import multiply

result = multiply(5, 10)
print(result)  # Output: 50.0
```

### Division
```python
from calculator.operations import divide

result = divide(10, 5)
print(result)  # Output: 2.0
```

### Error Handling
The functions will raise a `TypeError` if non-numeric input is provided.

```python
from calculator.operations import add

try:
    add(5, 'hello')
except TypeError as e:
    print(e)
```
