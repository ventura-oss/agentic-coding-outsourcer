# Architecture

## Overview

The system is a coordinator-first coding agent that can delegate parts of a task to specialized workers.

The primary agent owns the overall objective, but it should outsource work when that improves speed, correctness, or focus.

## Components

### 1. Orchestrator

The orchestrator is the main planning and control agent. It is responsible for:

- interpreting user intent
- decomposing tasks into subtasks
- selecting delegation targets
- tracking progress
- validating final output

### 2. Router

The router decides whether a task should be handled internally or outsourced.

Routing inputs:
- task size
- uncertainty level
- required expertise
- expected token cost
- parallelism potential
- risk level

Routing outputs:
- self-handle
- delegate to coding subagent
- delegate to reviewer
- delegate to research agent
- ask human for clarification

### 3. Worker Pool

Workers are isolated executors with narrow goals.

Example worker types:
- implementation worker
- test-writing worker
- refactor worker
- documentation worker
- review worker
- debugging worker

Each worker should receive:
- a bounded objective
- relevant files or diffs
- explicit success criteria
- a maximum iteration budget

### 4. Verification Layer

No delegated output should be trusted without verification.

Verification methods:
- unit tests
- linting
- static analysis
- diff inspection
- contract checks
- human approval for risky changes

### 5. State and Memory

The orchestrator keeps the canonical project state.

Workers should not be allowed to freely mutate global state.
Instead, they return:
- proposed patches
- test results
- rationale
- open questions

## Control Flow

1. Receive a coding task
2. Classify risk and complexity
3. Split into subtasks
4. Delegate subtasks to workers
5. Collect results
6. Resolve conflicts
7. Run verification
8. Commit only validated changes

## Delegation strategy

The best candidates for outsourcing are tasks that are:

- parallelizable
- well-bounded
- testable
- low-risk if isolated
- expensive to keep in the main context

Examples:
- writing unit tests for a known API
- comparing two implementation approaches
- scanning a codebase for usage patterns
- drafting documentation from existing code

## Anti-patterns

Do not outsource:
- ambiguous product decisions
- tasks requiring deep whole-system context unless context is packaged well
- security-sensitive changes without review
- actions that require direct access to secrets unless strictly controlled

## Suggested implementation stack

- Primary coordinator: LLM agent with planning loop
- Worker execution: isolated process or container per task
- Communication: JSON messages or structured files
- Verification: test runner plus diff analyzer
- Persistence: local workspace snapshots and logs
