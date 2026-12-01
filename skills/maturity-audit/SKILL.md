---
name: maturity-audit
description: >-
  Standardized zero-prompt project maturity audit. Triggers automatically on any maturity-audit request ("lance un audit de maturité", "maturity audit", "audit complet"). Synthesizes Rraw and RomuEq criteria across 13 universal axes (including performance & bottlenecks and security & cybersecurity) plus 4 conditional domain packs, with quantitative thresholds, local Inquisitor review, and a scored evidence-backed report.
---

# Maturity Audit — Antigravity Skill

## 1. When to Use (Automatic Trigger)

Activate **immediately** when the user requests a project maturity audit (e.g., *"lance un audit de maturité"*, *"maturity audit"*, *"audit complet"*, *"audit du projet"*).

No further criteria, scope, or axis selection is required from the user. This skill auto-activates all **13 universal axes** and conditionally activates **domain packs (A/B/C/D)** based on detected workspace crates and features.

---

## 2. Universal Evaluation Axes (13 Mandatory)

| # | Axis | Quantitative Thresholds | Anti-Patterns to Hunt |
|---|------|-------------------------|-----------------------|
| 1 | **Crate/Module Architecture & Boundaries** | 0 circular deps (`cargo metadata` graph); every domain crate independently reusable; 0 "split-brain" duplication between frontend and core | Hollow integration crates (re-export only); duplicated domain logic in UI layer; god-crate with excessive public surface |
| 2 | **File & Function Sizing (Cognitive Debt / SRP)** | File LOC: flag >400–700 L, critical >1,000 L, target 100% `src/` <1,000 L. Function LOC: target 30–80 L, flag >=150–250 L. **0** `#[allow(clippy::too_many_lines)]` | >1,000 L "kitchen-sink" files; giant `process()`/`render()` functions; single-responsibility violations |
| 3 | **State Modeling, Structs & Typestate** | Flag god-structs >18–30 fields; flag boolean explosion (>5 bools); 0 duplicate mirror fields; ephemeral UI fields must carry `#[serde(skip)]`; prefer algebraic enums + typestate (`Unconfigured -> Prepared -> Running`) | Flat 40-field `App` struct; `is_x`/`is_y`/`is_z` boolean soup; serialized UI-only state; implicit string/bool state machines |
| 4 | **Function Arity & API Ergonomics** | Max 5–6 params; flag >=6; **0** `#[allow(clippy::too_many_arguments)]`; enforce `Context<'a>` / parameter structs | 10+ argument functions; positional-bool soup; missing context/config struct |
| 5 | **Idiomaticity, Safety & Lints** | **0** `unwrap()`/`expect()`/`panic!()`/`todo!()` in production `src/`; `#![forbid(unsafe_code)]` on core crates; 100% `// SAFETY:` on justified `unsafe`; **0** `clippy --all-targets -- -D warnings`; **0** `#[allow(clippy::...)]` without rationale; **0** `TODO`/`FIXME`/dead code/unused `Cargo.toml` deps; `cargo fmt --check` clean; hot-path `.clone()` count reported | Silent `unwrap` in hot paths; blanket `#[allow]`; unused deps; unformatted code; lazy `.clone()` |
| 6 | **Tests, Coverage & QA** | Unit + integration + stress suites present; CI line-coverage gate >=85% core / >=90% critical DSP; **0** `thread::sleep` in tests/polling; `cargo-fuzz` targets & `Criterion` benchmarks where applicable | `sleep(500ms)` as test synchronization; missing integration/edge-case tests; low core coverage; unfuzzed parsers |
| 7 | **Concurrency, Threading & Cancellation** | Non-blocking UI/hot-paths; MPSC / lock-free channels; epoch cancellation; cooperative `AtomicBool` abort; 0 data races; bounded queues | `Mutex` held across `await`/I/O; unbounded `Vec` as queue; missing cancellation token; blocking `recv()` on UI thread |
| 8 | **Persistence & Data Integrity** | Atomic writes (`.tmp` + `fsync` + `rename`); debounced saves; schema versioning / checksums (e.g. CRC32); clear source-of-truth precedence; bounded TOCTOU-safe reads (<=16 MiB); bounded LRU caches | Direct `write_all` without atomic rename/fsync; unbounded cache; missing schema migration; sidecar precedence conflicts |
| 9 | **Internationalization (i18n)** | Zero-alloc catalogs; **0** hardcoded UI strings; **0** `if lang == Fr` branches; templated `t_fmt`; non-English strings absent from domain crates; bundle-safe `.app` resource paths | Hardcoded strings in UI or domain crates; `match lang { Fr => ..., En => ... }`; CWD-relative paths failing inside `.app` bundles |
| 10 | **CI/CD & Governance** | Multi-OS CI (Linux/macOS/Windows) + release workflows; nightly workflows; ADRs present; synced `README.md` & `docs/agent/{SESSION_STATE,TASKS,HANDOFF}.md` | Single-OS CI; stale README; missing ADRs or out-of-sync agent tracking docs |
| 11 | **Comment & Commit Hygiene (Timeless Codebase)** | **0** ticket/issue numbers (`JIRA-123`, `#42`, `E1`, `A03`, `T-12`); **0** phase/sprint/step/audit numbers (`Phase 16`, `Audit v8`, `Sprint 3`, `P0`) in code comments, docstrings, or Git commit messages | `// Fix for JIRA-456` or `// Phase 3 workaround`; commit messages referencing audit versions, ticket IDs, or step numbers |
| 12 | **Performance, Allocations & Bottlenecks** | **0** unintended $O(N^2)$ loops or repeated linear scans on hot paths; **0** redundant hot-path `.clone()` / intermediate `Vec` copies (prefer slices, `Arc<[T]>`, `Vec::with_capacity`); **0** sync I/O stalls on hot/UI threads; dirty-flag / memoization caching for expensive recomputations; bounded memory/LRU ceilings; `Criterion` or native benchmarks covering critical paths with explicit latency/throughput budgets | `Vec::contains`/linear scan inside render or inner loops; per-frame full recomputation without dirty flags; un-sized `Vec::new()` growth in tight loops; missing benchmarks on core algorithms; unbounded caches causing memory bloat |
| 13 | **Security & Cybersecurity** | Execute `security-audit` domains S1–S6: **0** critical/high CVEs (`cargo audit`); `cargo deny check` clean; **0** hardcoded secrets or log/error PII leaks; `checked_*`/`saturating_*` on parser offsets/sizes & bounded decompression; `canonicalize` + prefix confinement (or `cap-std`) + TOCTOU-safe opens; 100% `// SAFETY:` on `unsafe`/FFI; GitHub Actions pinned by 40-char SHA | Floating `@v4` actions; hardcoded tokens/keys; unchecked integer arithmetic in parsers; path traversal; undocumented `unsafe`; `pull_request_target` PR checkout |

---

## 3. Conditional Domain-Specific Axis Packs (Auto-Activated)

Activate every pack matching crates or features detected in the workspace.

### Pack A — Real-Time Audio / DSP

| Check | Threshold / Rule |
|-------|------------------|
| Audio callback safety | **0** heap alloc, **0** I/O, **0** `eprintln!`, **0** blocking locks, **0** `panic!()` inside `process_block` / audio callback |
| Buffering | Lock-free SPSC or `TripleBuffer`; zero `Mutex` on audio thread |
| DSP kernels | SIMD biquads (AVX2/NEON); vectorized FIR/IIR where applicable |
| Click-free transitions | Crossfade / mute ramps >= 1 sample; no hard zero discontinuities |
| Timing | Mock-timer drift tests; deterministic latency & jitter bounds |

### Pack B — Image / Color Science / GPU / EDR

| Check | Threshold / Rule |
|-------|------------------|
| Decoders | Pure-Rust (no C/C++ FFI) if pure-Rust is mandated |
| CPU <-> GPU parity | `DeltaE_00 < 0.5–1.0` on reference image set |
| Parallelism | Rayon for CPU; WGSL compute for GPU |
| EDR pipeline | Zero-copy `Arc<[f32]>` / `Rgba16Float` -> Metal EDR; no intermediate `Vec` copies |
| Fallback | GPU fast-path with CPU fallback audited; no silent degradation |
| Frame budget | < 8.33 ms (120 FPS) end-to-end render |

### Pack C — Desktop GUI / UX

| Check | Threshold / Rule |
|-------|------------------|
| UI-thread I/O | **0** sync `read_dir`, **0** per-frame `fsync`, **0** sync batch loads on UI thread |
| Frame rate | 60–120 FPS via dirty-flag caching; no redundant full re-layout per frame |
| Scrolling | Virtualized (windowed) for large lists (> 200 items) |
| Undo/Redo | 100% transaction coverage across all mutating actions, sliders, resets, and tools |
| Modality | Modal / tool mutual exclusion enforced; no overlapping modals |
| Headless tests | UI simulation tests (no display required) covering key tool transitions |

### Pack D — Network, Web, Auth & Crypto

| Check | Threshold / Rule |
|-------|------------------|
| TLS & Network | TLS 1.2+/1.3 strict; **0** `danger_accept_invalid_certs`; explicit connect/read/write timeouts; SSRF IP-range checks |
| Auth & Sessions | JWT `exp`/`iss`/`aud` + pinned `alg`; **0** `CORS: *` with credentials; `argon2id`/`bcrypt`; constant-time compare (`subtle`) |
| Injections & Crypto | Parameterized SQL (**0** `format!` SQL); **0** `sh -c` with user input; `OsRng` CSPRNG; `AES-GCM`/`ChaCha20-Poly1305` (**0** MD5/SHA-1/ECB) |

---

## 4. Execution Methodology (Zero-Cloud-Waste Dual-Pass)

### Step 1 — Quantitative Metrics (Native CLI, 0 cloud tokens)

Collect hard numbers before forming opinions:

```bash
# Largest source files (LOC)
find crates src -name '*.rs' 2>/dev/null | xargs wc -l 2>/dev/null | sort -rn | head -40

# Anti-pattern scans (production paths)
grep -rnE '\.(unwrap|expect)\(|panic!\(|todo!\(' crates src --include='*.rs' 2>/dev/null | wc -l
grep -rn '#\[allow(clippy::' crates src --include='*.rs' 2>/dev/null
grep -rn 'thread::sleep' crates src tests --include='*.rs' 2>/dev/null
grep -rnE '(//|/\*).*(\bJIRA-[0-9]+|#[0-9]+\b|\bPhase [0-9]+|\bAudit v[0-9]+|\bSprint [0-9]+)' crates src --include='*.rs' 2>/dev/null

# Recent git commit hygiene
git log -n 20 --oneline

# Hot-path allocation & benchmark checks
grep -rn '\.clone()' crates src --include='*.rs' 2>/dev/null | wc -l
cargo bench --workspace --no-run 2>/dev/null || echo "no benches"

# Lints, formatting, tests, coverage, CI
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --check
cargo test --workspace
cargo llvm-cov --workspace --summary-only 2>/dev/null || echo "llvm-cov not installed"
gh run list --limit 5 --json conclusion,displayTitle 2>/dev/null || echo "gh unavailable"

# Security & Supply Chain (Axis 13 / security-audit)
cargo audit 2>/dev/null || echo "cargo-audit unavailable"
cargo deny check 2>/dev/null || echo "cargo-deny unavailable"
grep -rnE 'danger_accept_invalid_certs|Command::new\("sh"\)|sh -c' crates src 2>/dev/null
grep -rnE 'uses:\s+\S+@v[0-9]+' .github/workflows 2>/dev/null
```

Adapt commands for non-Rust repositories (`tsc --noEmit`, `eslint`, `pytest`, `ruff`, etc.).

### Step 2 — Local Inquisitor Pass (0 cloud tokens)

Invoke `execute_local_task(role="inquisitor")` on the hottest files (top files by LOC, `unsafe` blocks, audio callbacks, persistence modules, state structs, parsers, FS/network/auth handlers) to hunt for:
- Split-brain / duplicated domain logic
- Performance bottlenecks ($O(N^2)$ loops, hot-path `.clone()`/allocations, redundant per-frame recomputation, blocking I/O)
- Concurrency bugs (lock ordering, missing cancellation, data races)
- State leaks (ephemeral UI fields serialized to disk)
- Security & CWE defects (unchecked parser math, path traversal, TOCTOU, secret leaks, FFI invariants, TLS/auth/crypto flaws)
- Domain-pack violations (A/B/C/D)

### Step 3 — Baseline Comparison

If a previous maturity audit exists in `docs/` or the conversation's brain artifacts, diff current metrics and scores against it to report exact per-axis deltas.

---

## 5. Mandatory Report Structure (Artifact Output)

Generate a structured Markdown artifact (and save to `docs/` if requested by the user) with the following sections in order:

### 5.1 Executive Summary & Scope Metrics

| Metric | Value |
|--------|-------|
| Crates / Modules | N |
| Total source files | N |
| Production LOC / Test LOC | N / N |
| Tests (pass / fail / ignored) | N / N / N |
| Linter (`clippy -D warnings`) | Pass / Fail (N warnings) |
| Coverage (core / critical) | N% / N% |
| Security (`cargo audit` CVEs / Secrets / `unsafe`) | N / N / N |
| CI last run | Pass / Fail |

### 5.2 Multi-Axis Scorecard (`/10`)

| Axis | Previous | Current | Delta | Key Finding |
|------|----------|---------|-------|-------------|
| 1 – Architecture | /10 | /10 | ± | ... |
| 2 – Sizing | /10 | /10 | ± | ... |
| ... | ... | ... | ... | ... |
| 11 – Comment & Commit Hygiene | /10 | /10 | ± | ... |
| 12 – Performance & Bottlenecks | /10 | /10 | ± | ... |
| 13 – Security & Cybersecurity | /10 | /10 | ± | ... |
| Pack A/B/C/D (if active) | /10 | /10 | ± | ... |
| **Composite** | **/10** | **/10** | **±** | |

### 5.3 Per-Crate Metrics & Architecture Diagram

- Table: `Crate | Files | LOC | Max File LOC | Max Fn LOC | unwrap/expect | allow(clippy) | Coverage %`
- Mermaid `flowchart TD` or `graph TD` showing crate dependencies and highlighted bottlenecks.

### 5.4 Evidence-Backed Findings

Every finding MUST include clickable `file:line` links, exact counts/snippets, and the violated axis, triaged into:
- **P0** — Blocking, CI-breaking, real-time violation, safety/data-loss, exploitable security vulnerability / exposed secret
- **P1** — State modeling, monoliths, UX stalls, i18n/persistence gaps
- **P2** — Performance, maintainability, polish, hygiene

### 5.5 Prioritized Remediation Roadmap

Ordered table: `Priority | Action | Axis | Est. Score Gain | Verification Command`.

> [!IMPORTANT]
> All proposed future commits and code comments in the remediation roadmap **MUST NEVER** contain ticket numbers, phase numbers, sprint labels, or audit version numbers (Axis 11). Use timeless, domain-descriptive titles only.
