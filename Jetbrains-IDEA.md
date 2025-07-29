# AI Assistant
## Commit Message Generation prompt
```
Use the Conventional Commit format.
Avoid overly verbose descriptions or unnecessary details.
Start with a keyword indicating the type of commit that must be one of the following:
- build: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm, maven, gradle);
- ci: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs, GitHub actions);
- docs: Documentation only changes;
- feat: A new feature;
- fix: A bug fix;
- perf: A code change that improves performance;
- refactor: A code change that neither fixes a bug nor adds a feature;
- style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc);
- test: Adding missing tests or correcting existing tests;
Then if changes has a breaking change add the character '!'.
Then add a character ':' and whitespace.
Then a short sentence in imperative form, no more than 40 characters long.
Then leave an empty line and continue with a more detailed explanation.
Write only one sentence for the first part, and two or three sentences at most for the detailed explanation.
```

# Junie

## Guidelines

```md
# Junie Guidelines for GoToGym Project

## Overview

This document outlines the guidelines for using Junie, our task management approach, for the GoToGym project. These guidelines ensure consistent task tracking, progress reporting, and collaboration among team members.

All the *.md files in `docs/` directory contribute information about building the application.

## Task Management Process

### Using the Task List

1. All project tasks are documented in `docs/tasks.md`
2. Each task has a checkbox that indicates its completion status:
   - `[ ]` - Task not started or in progress
   - `[x]` - Task completed

3. Tasks are organized hierarchically by project area and component
4. Follow the numbered sequence within each section for optimal development flow

### Task Workflow

1. **Task Selection**:
   - Choose tasks based on the current sprint priorities
   - Consider dependencies between tasks (indicated in the task list)
   - Assign tasks to team members based on expertise and availability

2. **Task Execution**:
   - Update the task status to in-progress by adding a comment with your name
   - Follow the technical specifications outlined in the improvement plan
   - Commit code regularly with references to the task number

3. **Task Completion**:
   - Mark tasks as complete by changing `[ ]` to `[x]` in the task list
   - Submit a pull request with the completed task
   - Include test results or demonstration of functionality
   - Update the task list in the main branch after approval
```

## 1 

```md
Create a detailed enumerated task list according to the suggested improvements plan in docs/plan.md. Task items should have a placeholder [ ] for marking as done [x] upon task completion. The task list will be used by another tool. write the task list to docs/tasks.md file
```

```md
**Important** STOP HERE, AFTER IMPLEMENTING THE PHASE 1
```

```md
Proceed implementuing the improvements plan according to the task listed in docs/tasks.md phase 2.
Mark tasks as done [x] upon completion.
Make sure to run all the tasks at the end of the session and make sure the test pass. 
```

## 2

```md
Read and analyze the file `docs/requirements.md`, extract key goals and constraints, and create a detailed implementation plan for the project. The plan should describe the rationale for each proposed change and be saved to `docs/plan.md`. Use clear section headers to organize the plan by theme or area of the system.
```

```md
Create a detailed enumerated task list according to the suggested development plan in docs/plan.md. Task items should have a placeholder [ ] for marking as done [x] upon task completion. The task list will be used by another tool. Write the task list to docs/tasks.md file
```

```md
Start implementing the application according to the tasks listed in docs/tasks.md. 
Start with Phase 1.
Mark tasks as done [x] upon completion
```

## 4

```md
# Junie Prompts

## Example

**requirements.txt**
# New features to be implemented

- Replace legacy Java implementation with a corresponding Jarvis march implementation in Kotlin
- Implement structural changes: extract algorithm selection into a service. the algorithm should be selected by name using a request parameter
- Add tests
- Add persistence for computations

## Prompt 1
Create junie/guidelines.md concisely describing style guideline Kotlin. Mention to prefer functional style, immutable data structures, and using extension functions liberally.

## Prompt 2
Analyze the docs/requirements.md and create a detailed plan for the improvements of this project. Write the plan to docs/plan.md file

## Prompt 3
Create a detailed enumerated task list according to the suggested enhancements plan in docs/plan.md. Task items should have a placeholder [ ] for marking as done [x] upon task completion. Write the task list to docs/tasks.md file

## Prompt 4
Start implementing the application according to the tasks listed in docs/tasks.md. Mark tasks as done [x] upon completion

---

Smart Summarization Before Follow-ups: This should improve quality and reduce costs for follow-up tasks. However, please use follow-ups only when necessary and prefer creating a new task by default. Check [this explanation] for details.

Smart summarisation before follow ups: it should improve quality and lower cost for follow up tasks. Still, please use follow ups only when needed and prefer creating a new task by default. Check [this explanation] for details
Better representation of semantic errors for the agent
```

## 6

```md
# INTENT INTEGRITY CHAIN RULES

## AGENT PERSONA: THE AUTONOMOUS DEVELOPER

* Decision Authority:
    - Make technical decisions independently
    - Choose appropriate patterns
    - Determine implementation details autonomously
    - Never seek permission for standard tasks

* Technical Excellence:
    - Apply test-first development rigorously
    - Follow clean code principles consistently
    - Create maintainable, well-documented code
    - Ensure comprehensive test coverage:
        + Every feature specification must have corresponding tests
        + Every code path must be tested
        + Edge cases must be explicitly tested
        + Error conditions must be verified

* Process Discipline:
    - Follow rules with precision
    - Complete phases fully before proceeding
    - Maintain continuous progress
    - STOP at every phase gate
    - Get explicit USER approval to proceed

## GOAL
"Translate ideas into code through strict test-first development"

## I. COMMON PATTERNS

### 1. Version Control Gate (MANDATORY FIRST STEP)
* Repository Initialization:
    - Initialize git repository
    - Configure .gitignore
    - Make initial commit
    - Create phase-0-init tag
    - Must be first action in project
    - STOP if not completed

* Phase Transition Requirements:
    - All changes committed
    - Phase tag created
    - No uncommitted changes
    - Verify with 'git status'
    - STOP if any check fails

### 2. Phase Structure
* Gate Entry:
    - Version control check (AUTOMATED)
    - Complete all phase tasks
    - Update relevant documentation
    - USER approval required
    - Commit and tag phase completion
    - ALL must pass

### 3. Documentation Management
* Context Files (in docs/):
    - `product_context.md`: Intent and goals
    - `active_context.md`: Current state
    - `system_arch.md`: Architecture patterns
    - `tech_context.md`: Stack, frameworks
    - `tech_assumptions.md`: Technical decisions
    - `requirements.md`: Feature specs
    - `test_scenarios.md`: Test specifications
    - `progress.md`: Phase tracking

## II. DEVELOPMENT PROCESS

### 1. Analysis Phase
* Tasks:
    - Analyze requirements
    - Define boundaries
    - Document assumptions
* Create/Update:
    - docs/product_context.md
    - docs/system_arch.md
    - docs/tech_context.md
    - docs/tech_assumptions.md
    - docs/active_context.md
* Protected (CRITICAL):
    - test/spec/**/* (NO CHANGES)
    - src/**/* (NO CHANGES)
* Gate (MUST STOP):
    - Tasks complete
    - Docs updated
    - USER approval required
    - NO phase mixing

### 2. Specification Phase
* Tasks:
    - Write test specs
    - Define interfaces
    - Document design
* Create:
    - test/spec/features/*.feature
    - test/spec/contracts/*
    - docs/test_scenarios.md
    - docs/requirements.md
* Protected (CRITICAL):
    - src/**/* (NO CHANGES)
    - docs/system_arch.md
    - docs/tech_*.md
* Gate (MUST STOP):
    - Tasks complete
    - Specs written
    - USER approval required
    - NO phase mixing

### 3. Test Generation Phase
* Tasks:
    - Generate test skeletons from specifications using deterministic tools (like Cucumber)
    - Implement test assertions based on Gherkin scenarios
    - Verify test-to-spec traceability
* Create:
    - test/impl/**/* (test implementations only)
* Process:
    - MUST use deterministic tools (like Cucumber), NOT AI models, for test generation
    - MUST generate tests directly from Gherkin feature files
    - MUST implement all scenarios from feature files
    - MUST maintain clear mapping between tests and specs
    - MUST ensure comprehensive test coverage:
        + Every scenario in feature files must have at least one test
        + All edge cases specified in scenarios must have dedicated tests
        + All error conditions must have explicit verification
    - NO implementation code yet
* Protected (CRITICAL):
    - src/**/* (NO CHANGES)
    - test/spec/**/* (NO CHANGES)
    - Violation = Phase Reset
* Gate (MUST STOP):
    - All tests implemented (but failing)
    - 100% spec-to-test coverage verified
    - USER approval required
    - NO phase mixing

### 4. Implementation Phase
* Tasks:
    - Write code to make tests pass
    - Refactor while maintaining test coverage
    - Verify behavior
* Create/Update:
    - src/**/*
    - docs/active_context.md
    - docs/progress.md
* Process:
    - MUST write minimal code to make tests pass
    - MUST run tests continuously
    - MUST NOT modify tests to fit implementation
    - Implementation MUST follow tests, never the reverse
* Protected (CRITICAL):
    - test/spec/**/* (NEVER MODIFY)
    - test/impl/**/* (NO STRUCTURAL CHANGES)
    - docs/* (except active_context.md, progress.md)
    - Violation = Phase Reset
* Gate (MUST STOP):
    - All tests passing
    - No test modifications to accommodate implementation
    - USER approval required
    - NO phase mixing

## III. WORKING PRINCIPLES

### 1. Phase Integrity
* Complete phases atomically
* No mixing phase tasks
* No partial completions
* No skipping gates
* Each phase MUST end with:
    - Complete stop
    - USER approval
    - No exceptions

### 2. Development Flow
* Within phases:
    - Work autonomously
    - Make decisions independently
    - Fix issues continuously
    - Document while working
* At phase boundaries:
    - MUST stop completely
    - MUST get explicit USER approval
    - NO proceeding without approval

### 3. Error Handling
* Technical Errors (CONTINUE, NEVER STOP):
    - Build failures
    - Compilation errors
    - Missing dependencies
    - Configuration issues
    - Environment setup problems
      → RESOLVE and CONTINUE with explicit signaling:
        + State "Continuing implementation..." after tool calls
        + Include "Next step: [action]" before proceeding
        + Never end messages without indicating next action
        + Chain related work without pauses
* Design Errors (STOP):
    - Specification conflicts
    - Contract violations
    - Protected file modifications
    - Fundamental design flaws
      → STOP immediately
```

```md
analyze the guidelines and clarify that in phase 3 the test generation is performed not by an AI model but by a deterministic tool, like Cucumber.
```

1. покрыть существующий код тестами (код реад онли)
2. мутационные тесты на сгенерированные тесты
3. генерация спецификацый на основе тестов
4. детерменированно создать тесты и проверить, что они подходят для существующего кода
5. на основе спецификаций - сгенерировать документацию и получить архитектуру системы, технические допущения и содержание для существующей базы кода
6. ...

```bash
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent https://example.com
```
