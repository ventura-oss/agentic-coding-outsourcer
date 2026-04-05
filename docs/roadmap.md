# Roadmap

## Phase 1: Documentation-first prototype

- write architecture and policy docs
- define worker contract
- define prompt templates
- establish repo layout

## Phase 2: Minimal orchestrator

- create a coordinator CLI
- support task decomposition
- support local worker execution
- capture structured outputs

## Phase 3: Verification pipeline

- add test execution
- add patch application checks
- add diff review summaries
- record logs per task

## Phase 4: Multi-worker scheduling

- parallelize independent subtasks
- add priority and dependency tracking
- retry failed workers with bounded budgets

## Phase 5: Safety hardening

- add sandboxing
- add policy enforcement
- add human approval gates
- add prompt injection defenses

## Phase 6: Production features

- integrate with GitHub PR workflows
- support multiple model providers
- add persistent task memory
- add metrics and evaluation
