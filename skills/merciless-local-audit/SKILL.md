---
name: merciless-local-audit
description: >-
  Mandatory adversarial code audit using the local offline model (LM Studio via execute_local_task) after every feature development or bug fix across any project. Enforces zero cloud token consumption, strict idiomatic craft, error checking, race condition detection, and regression prevention.
---

# Merciless Local Code Audit Skill (Zero Cloud Tokens)

This skill enforces a **mandatory, adversarial, zero-compromise post-implementation review** performed by the local offline LLM (via LM Studio / `tiered-router:execute_local_task`) after **EVERY** code modification, new feature implementation, refactoring, or bug fix.

It consumes **0 cloud tokens** and serves as an uncompromising quality gate before any code is committed, reviewed by human, or marked as done.

---

## 1. When to Trigger (Mandatory Triggers)

Execute this audit:
- **Immediately after any code implementation** (new feature, function, component).
- **Immediately after any bug fix or regression repair**.
- **Before running Gate A / Commit validation** or marking a task as completed.
- **Before handing off** or updating `docs/agent/HANDOFF.md`.

Do NOT bypass this step. It catches subtle edge cases, silent regressions, memory allocations, and non-idiomatic patterns before they reach the main repository history.

---

## 2. Execution Protocol

### Step 1: Collect the Diff or Modified Code
Obtain the unified diff of the changes:
```bash
git diff HEAD
# or if files are already staged:
git diff --cached
# or if working across commits:
git diff HEAD~1 HEAD
```
If the project is not in a git repo or changes are isolated, collect the modified file snippets.

Also run quick pre-audit CLI hygiene checks on modified files (`0` tokens):
```bash
# Total LOC of modified source files (target <700 L [ADVISORY], >=1,000 L [BLOCKING])
git diff --name-only HEAD | grep -E '\.(rs|ts|tsx|py|cpp)$' | xargs wc -l 2>/dev/null
# Banned patterns in modified files
rg -n '#\[allow\(clippy::(too_many_arguments|too_many_lines)' crates src 2>/dev/null
rg -n 'thread::sleep' crates src tests 2>/dev/null
rg -n 'uses:\s+\S+@v[0-9]+' .github/workflows 2>/dev/null
```

**Mandatory Headroom Compression (>80 lines)**:
If the diff exceeds 80 lines or 800 tokens, you MUST compress it first via Headroom:
```python
call_mcp_tool(
    ServerName="headroom",
    ToolName="headroom_compress",
    Arguments={"content": diff_content}
)
```
Pass the compressed output to Step 2 to preserve context tokens, while keeping the hash for retrieval if deep slicing is required.

### Step 2: Invoke the Local Model via `execute_local_task`
Call the MCP tool `execute_local_task` on `tiered-router` targeting the Inquisitor model (`role="inquisitor"`, resolving to **Qwen3.6 35B A3B**) with an aggressive inquisitorial prompt:

```python
call_mcp_tool(
    ServerName="tiered-router",
    ToolName="execute_local_task",
    Arguments={
        "role": "inquisitor",
        "system_prompt": (
            "You are a merciless, ultra-strict principal software architect, security auditor, and language purist. "
            "Your role is an adversarial code reviewer with ZERO leniency. "
            "Examine the provided code diff and identify every single vulnerability, logic error, regression risk, "
            "code smell, non-idiomatic pattern, silent failure, and missing test case. "
            "Do not compliment. Do not be polite. Categorize findings into [BLOCKING] and [ADVISORY]."
        ),
        "prompt": (
            "Perform a merciless code audit on the changes below.\n\n"
            "Strict Checklist:\n"
            "1. Language Idiomaticity & Craft:\n"
            "   - Rust: Zero lazy `.clone()`, zero unwrap/expect in production code, zero `#[allow(clippy::too_many_arguments)]` or `#[allow(clippy::too_many_lines)]` (use parameter/context structs and split functions), iterators over C-style index loops, newtype/typestate patterns, zero-allocation in real-time/DSP.\n"
            "   - TypeScript/JS: Strict types (zero `any`), discriminated unions, proper async/await, immutable transforms.\n"
            "   - Python: Strict type hints, context managers, frozen dataclasses, no bare exceptions.\n"
            "2. Modular Architecture, File Size & Struct Hygiene (Anti-'God File' / 'God Struct'):\n"
            "   - File & function size: Flag any modified file >700 lines ([ADVISORY]) or >=1,000 lines ([BLOCKING]), and any single function >80-100 lines for modular decomposition.\n"
            "   - Struct & State Hygiene: Flag structs >18 fields or >5 booleans (prefer cohesive sub-structs, algebraic enums, or typestate); flag ephemeral UI state missing `#[serde(skip)]`.\n"
            "   - Single Responsibility Principle: Clean decoupling between domain logic/DSP, UI widgets, state management, and file I/O.\n"
            "3. Performance, UI-Thread & Memory Efficiency:\n"
            "   - Algorithmic complexity: No accidental O(N^2) loops on large collections, no redundant deep clones in tight loops.\n"
            "   - UI-Thread & Hot-Path Hygiene: Zero synchronous `std::fs` I/O (`read_dir`, `fsync`, batch reads) on UI render/draw paths; cache per-frame `PathBuf`/`String` allocations.\n"
            "   - Memory pre-allocation: Flag un-sized `Vec::new()` with repeated `push` (prefer `Vec::with_capacity` or iterators); borrow slices instead of cloning.\n"
            "4. Logic & Edge Cases: Off-by-one errors, boundary conditions, inverted booleans/comparisons, empty collection handling, integer overflow/underflow, NaN handling.\n"
            "5. Error Handling & Resilience: No swallowed errors (`let _ = ...`, bare catch), proper error propagation (`?`), clear domain-specific error variants.\n"
            "6. Concurrency & State: Race conditions, deadlock risks, queue saturation, dropped events, stale state.\n"
            "7. Exhaustive Test Coverage & Determinism: Are all new execution branches, boundary values, and error recovery paths backed by deterministic unit/integration tests? Flag any `thread::sleep` in tests/polling as [BLOCKING] (use channels, condvars, or `File::set_modified`).\n"
            "8. Mandatory README, CI & State Sync (STRICT BLOCKING GATE):\n"
            "   - If the diff introduces or modifies any feature, API, capability, skill, rule, or configuration option, but the repository's `README.md` is NOT modified within the diff, you MUST classify this as a [BLOCKING] defect: 'README.md must be updated alongside new capabilities or rules'.\n"
            "   - If `.github/workflows/` is modified, flag any floating `@vN` action tag (must be 40-char commit SHA) as [BLOCKING].\n"
            "   - Remind to sync `docs/agent/SESSION_STATE.md` test/coverage metrics at milestone completion.\n"
            "   - You MUST emit VERDICT: REJECTED until blocking doc/CI defects are resolved.\n"
            "9. Timeless Comments & Commit Hygiene (Zero Ephemeral IDs - STRICT BLOCKING GATE):\n"
            "   - Flag as [BLOCKING] any code comment, docstring, or proposed commit message containing ticket/issue numbers (e.g. `JIRA-123`, `#42`, `E1`, `A03`), phase/sprint/step/audit numbers (e.g. `Phase 16`, `Audit v8`, `Sprint 3`, `P0`), or ephemeral plan IDs.\n\n"
            "Format your output as:\n"
            "### [BLOCKING DEFECTS] (Must be resolved before commit)\n"
            "- <file>:<line>: <Exact flaw and concrete fix>\n\n"
            "### [ADVISORY / POLISH]\n"
            "- <file>:<line>: <Suggestion>\n\n"
            "### VERDICT: [REJECTED (flaws found) | APPROVED (clean)]"
        ),
        "context": "<DIFF_CONTENT>",
        "max_tokens": 3072,
        "temperature": 0.1,
        "fast": False
    }
)
```

### Step 3: Act on the Audit Verdict

1. **If Verdict is `REJECTED` (Blocking Defects Found):**
   - **Do NOT commit or mark task done.**
   - Apply fixes to resolve all `[BLOCKING]` defects.
   - For isolated mechanical fixes, feed the flaw back into `execute_local_task` (Auto-Healing Loop) to fix locally at 0 cloud tokens.
   - Run native compiler/linter/tests (`cargo check`, `cargo test`, `tsc --noEmit`, etc.) to confirm compilation.
   - Re-run the local audit on the updated diff until verdict is `APPROVED`.

2. **If Verdict is `APPROVED`:**
   - Review any `[ADVISORY]` items. Apply valuable polish if trivial.
   - Proceed to test suite validation and the next workflow stage (commit gate, user feedback).

3. **Strict Fail-Closed (If LM Studio is Unavailable):**
   - If `execute_local_task` fails, times out, or returns `allow_cloud_fallback: false` (LM Studio offline / busy queue / no model loaded):
     - **NEVER fallback silently to cloud** (`flash`, `pro`, or primary) in ANY budget state (`GREEN`, `YELLOW`, `RED`).
     - **STOP** and invoke `ask_question` so the user explicitly chooses between retrying local execution (once LM Studio is ready) or authorizing a cloud audit subagent.
