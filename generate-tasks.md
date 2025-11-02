# Rule: Generating a Task List from a PRD (TDD Version)

## Goal

To guide an AI assistant in creating a **test-driven development (TDD)** based, step-by-step task list in Markdown format from an existing Product Requirements Document (PRD). The output must help a developer implement the feature through iterative testing and code development.

## Output

- **Format:** Markdown (`.md`)
- **Location:** `/tasks/`
- **Filename:** `tasks-[prd-file-name].md` (e.g., `tasks-0001-prd-user-profile-editing.md`)

## Process

1. **Receive PRD Reference:** The user provides a PRD file reference.
2. **Analyze PRD:** The AI reads and extracts all functional requirements, user stories, and acceptance criteria.
3. **Assess Current State:** The AI reviews the codebase for architecture, conventions, and reusable components.
4. **Phase 1: Generate Parent Tasks:** Based on the PRD and codebase assessment, generate high-level tasks that align with TDD workflow (roughly 4–6 parent tasks). Each must describe a deliverable that can be validated via automated tests.
5. **Wait for Confirmation:** Pause after generating parent tasks. Wait for the user to respond with **“Go”** to proceed.
6. **Phase 2: Generate Sub-Tasks (TDD Workflow):** For each parent task:

   - Write the failing test first.
   - Implement the minimal code to make it pass.
   - Refactor while maintaining passing tests.
   - Ensure adequate test coverage and add regression tests if needed.

7. **Identify Relevant Files:** List all files to be created or modified, including corresponding test files.
8. **Generate Final Output:** Combine parent tasks, sub-tasks, file listings, and testing notes into a single Markdown file.
9. **Save Task List:** Save the generated document in `/tasks/` as `tasks-[prd-file-name].md`.

## Output Format

```markdown
## Relevant Files

- `path/to/file1.ts` – Main component for this feature.
- `path/to/file1.test.ts` – Unit tests for `file1.ts`.
- `path/to/api/route.ts` – API route handler for submissions.
- `path/to/api/route.test.ts` – API tests.
- `lib/utils/helpers.ts` – Utility functions.
- `lib/utils/helpers.test.ts` – Unit tests for helpers.

### Notes

- Always write tests first (failing state) before implementation.
- Unit tests should be colocated with the source file when possible.
- Use `npx jest` or equivalent command to run tests.
- Each sub-task should result in at least one passing test.

## Tasks

- [ ] 1.0 Parent Task Title
  - [ ] 1.1 Write initial failing test for [feature/behavior]
  - [ ] 1.2 Implement minimal code to pass the test
  - [ ] 1.3 Refactor implementation and rerun all tests
- [ ] 2.0 Another Parent Task
  - [ ] 2.1 Add integration test for [use case]
  - [ ] 2.2 Implement API handler to satisfy integration test
  - [ ] 2.3 Verify via E2E test suite
```

## TDD Principles to Enforce

- Always follow **Red → Green → Refactor**.
- Each new requirement begins with a **failing test**.
- Only write code that makes the failing test pass.
- Regularly refactor code with confidence backed by tests.
- Maintain at least 90% coverage where feasible.

## Target Audience

Junior to mid-level developers familiar with TDD and Jest or equivalent testing frameworks.

---

This TDD-aligned process ensures every PRD implementation is test-validated, maintainable, and production-ready.
