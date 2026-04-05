# Delegation Policy

## When to delegate

Delegate when the task has one or more of these properties:

- can be split into independent parts
- has a clear output format
- requires focused local reasoning
- can be validated automatically
- would otherwise consume too much context

## When to keep it local

Keep a task in the orchestrator when it is:

- ambiguous
- high-risk
- deeply cross-cutting
- dependent on private secrets or credentials
- impossible to validate automatically

## Worker selection rules

Choose a worker based on the dominant need:

- implementation worker: writing or changing code
- test worker: generating or improving tests
- research worker: exploring an unfamiliar API or library
- review worker: checking correctness and style
- docs worker: improving README and guides

## Delegation prompt template

Each worker prompt should include:

- objective
- context
- files or diff scope
- constraints
- success criteria
- output format
- time or iteration budget

Example:

Objective: add tests for the parser.
Context: parser lives in src/parser.ts and current behavior is documented in docs/spec.md.
Constraints: do not modify production code.
Success criteria: cover happy path, invalid input, and edge cases.
Output format: patch plus short summary.

## Escalation policy

Escalate back to the orchestrator if the worker:

- encounters a contradiction in requirements
- needs architectural decisions
- cannot make progress after a fixed budget
- finds a security concern
- detects a test failure it cannot explain

## Maximum autonomy

Workers should not be allowed to:

- make unrelated refactors
- change secrets or credentials
- push directly to protected branches
- bypass tests
- hide uncertainty
