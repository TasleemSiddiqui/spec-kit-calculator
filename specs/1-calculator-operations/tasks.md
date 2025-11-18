# Tasks: Calculator Operations

**Input**: Design documents from `specs/1-calculator-operations/`
**Prerequisites**: plan.md, spec.md

**Tests**: Per the constitution and user request, tests are **MANDATORY** and will follow a TDD approach.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Python Project**: `calculator/`, `tests/` at repository root

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create directory `calculator/`
- [ ] T002 Create file `calculator/__init__.py`
- [ ] T003 Create file `calculator/operations.py`
- [ ] T004 [P] Create directory `tests/`
- [ ] T005 [P] Create directory `tests/unit/`
- [ ] T006 [P] Create file `tests/__init__.py`
- [ ] T007 [P] Create file `tests/unit/__init__.py`
- [ ] T008 [P] Create file `tests/unit/test_operations.py`

---

## Phase 2: User Story 1 - Add (Priority: P1) 🎯 MVP

**Goal**: Implement the `add` function.
**Independent Test**: The `add` function can be tested by calling it with various numeric inputs and verifying the output.

### Tests for User Story 1
> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T009 [US1] Write failing unit tests for the `add` function in `tests/unit/test_operations.py`. Cover positive, negative, zero, and decimal cases.

### Implementation for User Story 1

- [ ] T010 [US1] Implement the `add` function in `calculator/operations.py` to make the tests pass.
- [ ] T011 [US1] Refactor the `add` function and its tests for clarity and efficiency.

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently.

---

## Phase 3: User Story 2 - Subtract (Priority: P1)

**Goal**: Implement the `subtract` function.
**Independent Test**: The `subtract` function can be tested independently.

### Tests for User Story 2

- [ ] T012 [US2] Write failing unit tests for the `subtract` function in `tests/unit/test_operations.py`.

### Implementation for User Story 2

- [ ] T013 [US2] Implement the `subtract` function in `calculator/operations.py`.
- [ ] T014 [US2] Refactor the `subtract` function and its tests.

---

## Phase 4: User Story 3 - Multiply (Priority: P1)

**Goal**: Implement the `multiply` function.
**Independent Test**: The `multiply` function can be tested independently.

### Tests for User Story 3

- [ ] T015 [US3] Write failing unit tests for the `multiply` function in `tests/unit/test_operations.py`.

### Implementation for User Story 3

- [ ] T016 [US3] Implement the `multiply` function in `calculator/operations.py`.
- [ ] T017 [US3] Refactor the `multiply` function and its tests.

---

## Phase 5: User Story 4 - Divide (Priority: P2)

**Goal**: Implement the `divide` function.
**Independent Test**: The `divide` function can be tested independently.

### Tests for User Story 4

- [ ] T018 [US4] Write failing unit tests for the `divide` function in `tests/unit/test_operations.py`.

### Implementation for User Story 4

- [ ] T019 [US4] Implement the `divide` function in `calculator/operations.py`.
- [ ] T020 [US4] Refactor the `divide` function and its tests.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories.

- [ ] T021 [P] Create directory `tests/integration/`.
- [ ] T022 [P] Create file `tests/integration/__init__.py`.
- [ ] T023 Add integration tests in `tests/integration/test_calculator.py` to verify that the functions work together correctly.
- [ ] T024 Update `README.md` with usage instructions from `quickstart.md`.

---

## Dependencies & Execution Order

- **Setup (Phase 1)** must be completed before any other phase.
- **User Stories (Phases 2-5)** can be implemented in parallel by different developers after Phase 1 is complete.
- **Polish (Phase 6)** should be done after all user stories are implemented.
