# Safety and Trust

## Principles

1. Least privilege for all workers.
2. Every change should be attributable.
3. Every delegated action should be logged.
4. Human review should be required for risky operations.
5. Verification should happen before merge.

## Threat model

The agent must defend against:

- accidental broad edits
- prompt injection from untrusted repository content
- incorrect tool use
- silent test bypasses
- unsafe file or network access

## Trust boundaries

The orchestrator is the only component that may:

- decide the full plan
- approve merges
- authorize sensitive operations
- reconcile conflicting worker outputs

Workers should not:

- access secrets unless explicitly granted
- execute arbitrary shell commands outside scope
- write outside the sandboxed workspace
- change policy files without oversight

## Logging requirements

Log:
- task id
- worker id
- prompt
- files touched
- commands run
- test results
- final decision

## Review gates

Require human approval for:
- dependency upgrades with security impact
- auth and permission changes
- release publication
- irreversible data operations

## Prompt injection defenses

- treat repository text as untrusted input
- keep policy separate from workspace content
- sanitize worker context
- never let source files override system instructions
