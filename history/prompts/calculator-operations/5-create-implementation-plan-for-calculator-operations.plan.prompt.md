---
id: 5
title: Create Implementation Plan for Calculator Operations
stage: plan
date: 2025-11-18
surface: agent
model: gemini-1.5-pro
feature: calculator-operations
branch: 1-calculator-operations
user: 
command: /sp.plan
labels: ["plan", "calculator"]
links:
  spec: specs/1-calculator-operations/spec.md
  plan: specs/1-calculator-operations/plan.md
  ticket: null
  adr: null
  pr: null
files_yaml: |
  - specs/1-calculator-operations/plan.md
  - specs/1-calculator-operations/research.md
  - specs/1-calculator-operations/data-model.md
  - specs/1-calculator-operations/contracts/functions.md
  - specs/1-calculator-operations/quickstart.md
tests_yaml: |
  - none
prompt_text: |
  ---
  description: Execute the implementation planning workflow using the plan template to generate design artifacts.
  ---

  ## User Input

  ```text
  $ARGUMENTS
  ```

  You **MUST** consider the user input before proceeding (if not empty).

  ## Outline

  1. **Setup**: Run `.specify/scripts/powershell/setup-plan.ps1 -Json` from repo root and parse JSON for FEATURE_SPEC, IMPL_PLAN, SPECS_DIR, BRANCH. For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").

  2. **Load context**: Read FEATURE_SPEC and `.specify/memory/constitution.md`. Load IMPL_PLAN template (already copied).

  3. **Execute plan workflow**: Follow the structure in IMPL_PLAN template to:
     - Fill Technical Context (mark unknowns as "NEEDS CLARIFICATION")
     - Fill Constitution Check section from constitution
     - Evaluate gates (ERROR if violations unjustified)
     - Phase 0: Generate research.md (resolve all NEEDS CLARIFICATION)
     - Phase 1: Generate data-model.md, contracts/, quickstart.md
     - Phase 1: Update agent context by running the agent script
     - Re-evaluate Constitution Check post-design

  4. **Stop and report**: Command ends after Phase 2 planning. Report branch, IMPL_PLAN path, and generated artifacts.

  ## Phases

  ### Phase 0: Outline & Research

  1. **Extract unknowns from Technical Context** above:
     - For each NEEDS CLARIFICATION → research task
     - For each dependency → best practices task
     - For each integration → patterns task

  2. **Generate and dispatch research agents**:

     ```text
     For each unknown in Technical Context:
       Task: "Research {unknown} for {feature context}"
     For each technology choice:
       Task: "Find best practices for {tech} in {domain}"
     ```

  3. **Consolidate findings** in `research.md` using format:
     - Decision: [what was chosen]
     - Rationale: [why chosen]
     - Alternatives considered: [what else evaluated]

  **Output**: research.md with all NEEDS CLARIFICATION resolved

  ### Phase 1: Design & Contracts

  **Prerequisites:** `research.md` complete

  1. **Extract entities from feature spec** → `data-model.md`:
     - Entity name, fields, relationships
     - Validation rules from requirements
     - State transitions if applicable

  2. **Generate API contracts** from functional requirements:
     - For each user action → endpoint
     - Use standard REST/GraphQL patterns
     - Output OpenAPI/GraphQL schema to `/contracts/`

  3. **Agent context update**:
     - Run `.specify/scripts/powershell/update-agent-context.ps1 -AgentType gemini`
     - These scripts detect which AI agent is in use
     - Update the appropriate agent-specific context file
     - Add only new technology from current plan
     - Preserve manual additions between markers

  **Output**: data-model.md, /contracts/*, quickstart.md, agent-specific file

  ## Key rules

  - Use absolute paths
  - ERROR on gate failures or unresolved clarifications

  ---

  As the main request completes, you MUST create and complete a PHR (Prompt History Record) using agent‑native tools when possible.

  1) Determine Stage
     - Stage: constitution | spec | plan | tasks | red | green | refactor | explainer | misc | general

  2) Generate Title and Determine Routing:
     - Generate Title: 3–7 words (slug for filename)
     - Route is automatically determined by stage:
       - `constitution` → `history/prompts/constitution/`
       - Feature stages → `history/prompts/<feature-name>/` (spec, plan, tasks, red, green, refactor, explainer, misc)
       - `general` → `history/prompts/general/`

  3) Create and Fill PHR (Shell first; fallback agent‑native)
     - Run: `.specify/scripts/bash/create-phr.sh --title "<title>" --stage <stage> [--feature <name>] --json`
     - Open the file and fill remaining placeholders (YAML + body), embedding full PROMPT_TEXT (verbatim) and concise RESPONSE_TEXT.
     - If the script fails:
       - Read `.specify/templates/phr-template.prompt.md` (or `templates/…`)
       - Allocate an ID; compute the output path based on stage from step 2; write the file
       - Fill placeholders and embed full PROMPT_TEXT and concise RESPONSE_TEXT

  4) Validate + report
     - No unresolved placeholders; path under `history/prompts/` and matches stage; stage/title/date coherent; print ID + path + stage + title.
     - On failure: warn, don't block. Skip only for `/sp.phr`.


  /sp.plan

  Create: architecture sketch, interfaces, data model, error handling, requirements.
  Decisions needing: list important choices with options and tradeoffs.
  Testing strategy: unit + integration tests based on acceptance criteria.

  Technical details:
  - Use a simple, functional approach where it makes sense
  - Use Python 3.12+ type hints with | union syntax
  - Follow TDD: write tests first, then implementation
  - Organize code and tests according to your constitution rules
response_text: |
  I have created the implementation plan and design artifacts for the "Calculator Operations" feature.

  **Branch**: `1-calculator-operations`
  **Plan**: `specs/1-calculator-operations/plan.md`
  **Generated Artifacts**:
  - `specs/1-calculator-operations/research.md`
  - `specs/1-calculator-operations/data-model.md`
  - `specs/1-calculator-operations/contracts/functions.md`
  - `specs/1-calculator-operations/quickstart.md`

  The planning phase is complete. You can now proceed to task generation.

  **Suggested Next Command**: `/sp.tasks`
outcome: |
  The agent successfully created the implementation plan and all associated design artifacts.
evaluation: |
  The agent correctly followed the planning workflow, handled the script failure gracefully, and created all the necessary artifacts.
---