<!--
Sync Impact Report:
- Version change: 0.0.0 → 1.0.0
- Modified principles: All principles are new.
- Added sections: Technical Stack, Quality Requirements
- Removed sections: None
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: None
-->
# calculator-project Constitution

## Core Principles

### I. Write tests first (TDD approach)
TDD is mandatory. Tests must be written and fail before implementation begins. The Red-Green-Refactor cycle is strictly enforced.

### II. Use Python 3.12+ with type hints everywhere
All new code must be written in Python 3.12+ and include type hints for all function signatures and variables to ensure code clarity and maintainability.

### III. Keep code clean and easy to read
Code must be well-formatted, readable, and follow a consistent style. Complex logic should be commented where necessary to explain the *why*, not the *what*.

### IV. Document important decisions with ADRs
All significant architectural or technical decisions must be documented using an Architecture Decision Record (ADR) to capture the context and trade-offs.

### V. Follow essential OOP principles
Code must adhere to fundamental Object-Oriented Programming principles, including SOLID, Don't Repeat Yourself (DRY), and Keep It Simple, Stupid (KISS).

## Technical Stack

- **Language**: Python 3.12+
- **Package Management**: UV
- **Testing**: pytest
- **Version Control**: Git. All project files must be committed to the repository.

## Quality Requirements

- **Testing**: All tests must pass before any code is merged into the main branch.
- **Code Coverage**: A minimum of 80% test coverage must be maintained.
- **Data Structures**: Use dataclasses for creating and managing data structures where appropriate.

## Governance

All pull requests must be reviewed for compliance with this constitution. Amendments to this constitution require a new ADR and team consensus.

**Version**: 1.0.0 | **Ratified**: 2025-11-18 | **Last Amended**: 2025-11-18