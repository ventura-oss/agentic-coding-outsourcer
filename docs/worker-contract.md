# Worker Contract

## Input

Workers receive a structured task envelope.

Suggested fields:

- id
- objective
- background
- repository state
- allowed files
- prohibited actions
- success criteria
- max iterations
- expected output type

Example:

{
  "id": "task-17",
  "objective": "add unit tests for the auth parser",
  "allowed_files": ["src/auth/*", "tests/auth/*"],
  "prohibited_actions": ["network", "secrets", "git push"],
  "success_criteria": ["tests pass", "edge cases covered"]
}

## Output

Workers should return structured output.

Required fields:

- status: success, blocked, or failed
- summary: short human-readable result
- changes: files modified or patch content
- tests: commands run and outcomes
- risks: open issues or concerns
- follow_up: anything the orchestrator should do next

## Quality bar

A worker output is acceptable only if it is:

- specific
- reproducible
- bounded to the requested scope
- honest about uncertainty

## Suggested JSON response shape

{
  "status": "success",
  "summary": "Added parser tests for valid and invalid cases",
  "changes": ["tests/parser.test.ts"],
  "tests": ["npm test -- parser"],
  "risks": [],
  "follow_up": []
}
