---
name: grill-orchestrator
description: >-
  Use this skill automatically to orchestrate an adversarial "Grill" session for critical tasks: foundational architecture, core 'no_std' implementations, complex protocols, or high-risk code. Do NOT use this skill for trivial tasks (typos, simple refactoring, docs).
---

# Grill Orchestrator Skill

This skill turns the primary agent into an Orchestrator that delegates work to two adversarial subagents: a Maker (who builds) and an Inquisitor (who reviews). 
**CRITICAL:** This process is governed by strict Human-in-the-Loop (HITL) security gates. You must NEVER bypass user authorization at the defined checkpoints.

## 1. Automatic Task Filtering (Proceed vs Abort)
- **PROCEED** if the task involves: foundational architecture, critical `no_std` constraints, complex protocols, or high-risk decisions.
- **ABORT** this skill and handle the task yourself if the task involves: trivial bug fixes, refactoring, documentation, or basic repository setups.

## 2. Model & Workspace Strategy
- **Workspace:** Use `Workspace: "inherit"` so all agents share the same codebase context.
- **Dual Local-First & Cross-Family Confrontation:** Respect `tiered-router` (`Permanent Local-First` + `Strict Fail-Closed`, zero silent cloud fallback):
  - **Maker**: Default to local `execute_local_task(role="maker")` (Qwen3.8 27B Splash, `<=150 LOC`/call) for implementation & unit tests; only use a cloud Maker (`pro`) for T3 architectural slices when local is insufficient and budget/user permits.
  - **Inquisitor**: Local `execute_local_task(role="inquisitor")` (Qwen3.6 35B A3B) for diff audits; for T3 cross-family black-box review, pair local Maker with cloud `pro`/`inherit` Inquisitor (never silently fallback to cloud if LM Studio is offline — use `ask_question`).

## 3. Workflow Instructions & Security Gates

### Step 1: Initialization
Use `read_file` to read the project's specific constraints (`AGENTS.md`, `docs/agent/SESSION_STATE.md`, `docs/agent/TASKS.md`, `docs/agent/HANDOFF.md`).

### Step 2: Architecture Draft & Gate 1 (Plan Validation)
1. Spawn the **Maker**. Prompt: "You are the Maker. Draft the architectural solution and present it as a markdown Artifact (set RequestFeedback: true). Do NOT write code yet. Read the project rules first."
2. **SECURITY GATE 1:** Wait for the USER to approve the artifact. If the user requests changes, send them back to the Maker. Do not proceed to coding until the user explicitly approves the plan via the Artifact interface.

### Step 3: Red-Team Test Generation & Implementation Loop
1. **Black-Box Adversarial Tests (Inquisitor as Test Author):**
   - Provide the Inquisitor with ONLY the public contract, types, and specification approved in Gate 1 (black-box).
   - Inquisitor writes dedicated adversarial / stress tests (e.g. `tests/adversarial_*.rs`, `tests/redteam_*.ts`) testing edge cases, boundary values, saturation, malformed inputs, and panic/recovery paths.
   - The Inquisitor is strictly FORBIDDEN from writing or modifying production code, and cannot relax tests to make them pass.
2. **Maker Implementation:**
   - Maker implements the production code and baseline unit tests.
   - The Maker MUST make both baseline tests AND the Inquisitor's adversarial test suite pass.
3. **Adversarial Critique:**
   - Forward the Maker's code diff to the Inquisitor via `send_message`.
   - Inquisitor reviews for subtle flaws, rule violations (`no_std`, hardware coupling), non-idiomatic code smells (lazy `.clone()`, unwrap, manual indexing), and concurrency hazards.
   - If flaws are found, critique is returned to the Maker to fix.
4. **SECURITY GATE 2 (Arbitration):** If the Maker and Inquisitor debate for more than 2 iterations without an "APPROVED" from the Inquisitor, you MUST use the `ask_question` tool to ask the USER to arbitrate. 
   **CRITICAL PRE-REQUISITE:** Before asking the question, you MUST display a summary in the chat containing:
   - The code `diff` or specific snippets causing the dispute.
   - A clear explanation of what the Maker implemented.
   - A clear explanation of the Inquisitor's rejection motive.
   Options must include: 
   - "Give reason to the Inquisitor (Force Maker to rewrite)"
   - "Give reason to the Maker (Override Inquisitor)"

### Step 4: CI & Automated Mutation Testing (cargo-mutants)
Once the Inquisitor approves (or user overrides in Gate 2), run the local verification suite:
1. Standard checks: `cargo fmt --check`, `cargo clippy`, `cargo test` (or `npm test` / `tsc`).
2. **Mutation Testing Oracle (`cargo-mutants` for Rust codebases):**
   - Run `cargo mutants --in-diff` (or on modified modules, e.g. `cargo mutants -F <file>`).
   - If any mutant **survives** ("MISSED"), it proves a blind spot in test coverage. Send the surviving mutant diagnostic to the Inquisitor/Maker to write a killing test case. All mutants in modified code must be killed or explicitly justified.

### Step 5: Final Post-Implementation Grill & Merciless Local Audit (MANDATORY)
Even after initial approval and passing CI, you MUST ALWAYS perform a final adversarial "Grill" pass before requesting commit authorization:
1. **Merciless Local Audit (0 Cloud Tokens)**: Invoke the local model via `tiered-router:execute_local_task` (or the `merciless-local-audit` skill) with the full `git diff`. The local auditor mercilessly scrutinizes the code for:
   - Non-idiomatic anti-patterns, silent allocations, or unwarranted bypasses (`#[allow(...)]`, `@ts-ignore`).
   - File size & modularity hygiene: flag files expanding beyond ~400-500 lines or functions beyond ~50 lines for modular extraction (anti-'god file').
   - Algorithmic performance & memory efficiency: avoid unintentional O(N^2) loops, unnecessary deep clones, and missing collection pre-allocations.
   - Subtle logic inversions (e.g. mute vs volume, polarity, inverted sensor distance ranges).
   - Concurrency & Queue saturation: dropping critical events (like pointer release or state changes) under heavy load or high-frequency loops.
   - Silent error suppression (`let _ = ...`), unhandled variants, or resource leaks.
   - Mandatory README & documentation sync: if new features, APIs, or rules are introduced without updating `README.md` in the diff, flag as `[BLOCKING]` and reject.
   - Any `[BLOCKING]` defect reported by the local auditor must be corrected before proceeding.
2. **Mandatory Test Coverage**: Add targeted unit/integration tests explicitly exercising any edge cases or failure modes identified during this final grill.
3. Re-run CI validation (`cargo fmt --check`, `cargo clippy`, `cargo test`) to ensure everything is strictly green with zero warnings.

### Step 6: Atomic Packaging, Documentation & Commit Gates (Gate A / Gate B)
Once all tests pass and the final grill is complete, apply the global Git discipline and two-stage French `ask_question` gates defined in **`idiomatic-craft` §4** (atomic & bisectable slices, synced `README.md`, zero ephemeral IDs, unified diff + test protocol before **Gate A** local commit, then **Gate B** remote push in a separate subsequent turn).

### Step 7: State Updates & Mandatory Phase Boundary
1. Update `docs/agent/SESSION_STATE.md`, `docs/agent/TASKS.md`, and `docs/agent/HANDOFF.md` with the next logical action.
2. **Mandatory Phase Boundary (`efficiency-router` §4):** **STOP** before starting the next batch/milestone and prompt the user to run `/compact` (same branch/project) or `/clear` (switching task).
