# Research: Calculator Operations

## Decisions

### Technology Stack
- **Language**: Python 3.12+
- **Package Manager**: uv
- **Testing Framework**: pytest

**Rationale**: This stack was chosen based on the project constitution and the nature of the project. Python is a versatile language, `uv` is a modern and fast package manager, and `pytest` is a mature and feature-rich testing framework.

**Alternatives Considered**: None, as the stack is dictated by the constitution.

### Numeric Precision
- **Decision**: Use standard Python `float` for all calculations.

**Rationale**: As clarified during the specification phase, standard float precision is sufficient for a general-purpose calculator and offers a good balance of simplicity and performance.

**Alternatives Considered**: `Decimal` type (for high-precision financial calculations), Integer-only arithmetic.

### Error Handling
- **Decision**: Raise a `TypeError` for non-numeric input.

**Rationale**: This is the standard, idiomatic way to handle type mismatches in Python, making errors explicit and easy for developers to handle.

**Alternatives Considered**: Returning `None`, returning `NaN`.
