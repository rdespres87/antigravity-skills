---
name: security-audit
description: >-
  Standardized zero-prompt security & cybersecurity audit. Triggers automatically on
  security audit requests ("audit de sécurité", "security audit", "audit cyber",
  "threat model"). Covers supply chain, secrets, parsers/anti-DoS, filesystem/path
  traversal, unsafe/FFI, network/TLS, auth/crypto, with CLI scans, local Inquisitor
  CWE review, and an evidence-backed report.
---

# Security Audit — Antigravity Skill

## 1. When to Use (Automatic Trigger)

Activate **immediately** — zero user prompt required — when the user requests a security or cybersecurity audit (e.g., *"audit de sécurité"*, *"security audit"*, *"audit cyber"*, *"threat model"*, *"security review"*, *"CWE review"*) or when referenced by `maturity-audit` **Axis 13 (Security & Cybersecurity)**.

Scope is derived automatically from the repository's attack surface (Section 4).

---

## 2. Universal Security Domains (S1–S6)

Every audit evaluates all six domains below. Each domain carries **quantitative thresholds** and **anti-patterns** (immediate **P0** on detection).

### S1 — Supply Chain & Dependencies

| Threshold | Gate |
|-----------|------|
| `cargo audit` critical / high CVEs | **0** |
| `cargo deny check` license / source / ban violations | **0** |
| Committed lockfile (`Cargo.lock`, `package-lock.json`, `poetry.lock`, `go.sum`) | **Present** |
| GitHub Actions pinned by full 40-char commit SHA | **100%** |
| SBOM generated (CycloneDX / SPDX) | **Present** |

**Anti-patterns (P0):**
- `uses: owner/repo@v1` or `@v4` (floating tag) in `.github/workflows/*.yml`.
- Wildcard `*` version ranges in non-dev dependencies; missing `--frozen` / `--locked` in CI.

### S2 — Secrets, PII & Information Disclosure

| Threshold | Gate |
|-----------|------|
| Hardcoded secrets / tokens / API keys in source | **0** |
| Secrets in git history (`gitleaks` / `trufflehog`) | **0** |
| PII / secret / internal path leaks in logs or error messages | **0** |
| Key material held in `Vec<u8>` / `String` without `zeroize` | **0** |

**Anti-patterns (P0):**
- Hardcoded API keys/tokens, `.env` committed to git, logging secrets, or returning stack traces / internal paths / DB connection strings in external errors.

### S3 — Input Validation, Parsers & Anti-DoS

| Threshold | Gate |
|-----------|------|
| Unchecked arithmetic on offsets/sizes (`+`, `-`, `*` without `checked_*`/`saturating_*`) | **0** |
| Unbounded allocation / recursion / decompression | **0** |
| `cargo-fuzz` targets covering binary/network parsers | **100%** |
| Max input size enforced before parsing | **Present** |

**Anti-patterns (P0):**
- Integer overflow/wrap-around in size/offset math (`input.len() * 4` without `checked_mul`).
- Unbounded `serde_json::from_slice`, recursive descent without depth cap, or zip/gzip decompression without output/ratio bounds (zip-bomb).

### S4 — Filesystem, Path Traversal & TOCTOU

| Threshold | Gate |
|-----------|------|
| `canonicalize` + prefix confinement (or `cap-std`) on user-supplied paths | **100%** |
| Symlink validation before open | **100%** |
| Sensitive files created with `0600` / directories `0700` | **100%** |
| TOCTOU window between `metadata()` and `open()` | **0** (`OpenOptions` + `O_NOFOLLOW` or `cap-std`) |

**Anti-patterns (P0):**
- `std::fs::read(format!("/data/{}", user_input))` without canonicalization + prefix check.
- `symlink_metadata()` followed by `File::open()` race window; world-readable keys/tokens.

### S5 — Memory Safety, `unsafe`, FFI & OS Hardening

| Threshold | Gate |
|-----------|------|
| `#![forbid(unsafe_code)]` on pure-Rust core crates (targeted FFI crates excepted) | **100%** |
| `// SAFETY:` invariant comment on every `unsafe` block | **100%** |
| Null-pointer / bounds / lifetime validation at FFI boundary | **100%** |
| macOS Hardened Runtime + minimal entitlements on shipped binaries | **Present** |

**Anti-patterns (P0):**
- Undocumented `unsafe`, unchecked `*const c_char` at `extern "C"` boundary, `transmute` across unrelated types.

### S6 — CI/CD & Build Integrity

| Threshold | Gate |
|-----------|------|
| All GitHub Actions pinned by full 40-char SHA | **100%** |
| `GITHUB_TOKEN` permissions scoped to minimum | **100%** |
| Release artifacts signed (Sigstore / cosign / GPG) + checksums | **Present** |
| `pull_request_target` workflows checking out PR head ref | **0** |

**Anti-patterns (P0):**
- `pull_request_target` + `actions/checkout` of PR head (arbitrary code execution via PR), `permissions: write-all` / missing `permissions:` block, unsigned release binaries.

---

## 3. Conditional Domain Pack — Network, Web, Auth & Crypto

> **Activation rule:** Auto-activated when the repository contains network listeners, HTTP servers/clients, auth middleware, TLS contexts, crypto primitives, or database drivers.

### C1 — Network & TLS
- TLS 1.2+ (1.3 preferred); **0** `danger_accept_invalid_certs(true)` / `danger_accept_invalid_hostnames(true)`.
- Explicit connect / read / write timeouts on every socket/client.
- SSRF protection: user-supplied URLs validated against private/loopback/link-local IP ranges.

### C2 — Authentication, Authorization & Session
- JWT: `exp`, `iss`, `aud` validated; `alg` explicitly pinned (no `none`).
- CORS: **0** `Access-Control-Allow-Origin: *` with `credentials: true`; CSRF protection on state-changing endpoints.
- Password hashing: `argon2id` or `bcrypt` (cost >= 12); constant-time comparison (`subtle::ConstantTimeEq`) for tokens/signatures.

### C3 — Cryptography & Data-at-Rest
- Modern AEAD (`AES-256-GCM` or `ChaCha20-Poly1305`); **0** MD5 / SHA-1 / ECB in security/integrity paths.
- CSPRNG (`OsRng` / `getrandom`) for all keys, tokens, and nonces; no hardcoded IVs/nonces.

### C4 — Safe Process & SQL Execution
- Parameterized SQL queries only (**0** `format!` / string interpolation in SQL).
- Process execution via `Command::new(binary).arg(...)` with discrete args (**0** `sh -c` / `bash -c` with user input).

---

## 4. Execution Methodology (Zero-Cloud-Waste Dual-Pass)

### Step 1 — Native CLI Scans (0 Cloud Tokens)

```bash
# Rust supply chain
cargo audit 2>/dev/null || echo "cargo-audit unavailable"
cargo deny check 2>/dev/null || echo "cargo-deny unavailable"

# Dangerous patterns & secret heuristics
rg -n 'danger_accept_invalid_certs|danger_accept_invalid_hostnames' crates src 2>/dev/null
rg -n 'Command::new\("sh"\)|Command::new\("bash"\)|sh\s+-c' crates src 2>/dev/null
rg -n '\bunsafe\b' crates src --include='*.rs' 2>/dev/null
rg -n 'format!\(.*(SELECT|INSERT|UPDATE|DELETE)' crates src 2>/dev/null
rg -n 'uses:\s+\S+@v[0-9]+' .github/workflows 2>/dev/null
rg -ni '(api_key|secret|token|password)\s*[:=]\s*["\x27][a-zA-Z0-9_\-]{8,}' crates src 2>/dev/null

# Non-Rust / secret scanners (when available)
# npm audit --omit=dev | pip-audit | bandit -r . | govulncheck ./...
# gitleaks detect --source . --no-banner
```

### Step 2 — Local Inquisitor Pass (0 Cloud Tokens)

Invoke `execute_local_task(role="inquisitor")` against every attack-surface file (parsers, FS/path handlers, `unsafe`/FFI blocks, network/auth/crypto modules). For each file, trace untrusted input -> sink, verify bounds checks, path canonicalization, constant-time comparisons, and TOCTOU windows. Tag every finding with its specific CWE ID at `file:line`.

### Step 3 — Threat Surface & Baseline Comparison

If a prior security audit exists in `docs/` or brain artifacts, diff the current threat surface against it: new attack-surface files, removed mitigations, changed trust boundaries, and regression of previously-closed findings.

---

## 5. Mandatory Report Structure (Artifact Output)

### 5.1 Security Executive Summary

| Metric | Value |
|--------|-------|
| Critical / High CVEs | N / N |
| Secrets found | N |
| `unsafe` / FFI blocks | N |
| Unpinned CI actions | N |
| Attack-surface files scanned | N |
| Conditional Pack active | Yes / No |

### 5.2 Security Domain Scorecard (`/10`)

| Domain | Previous | Current | Delta | Key Finding |
|--------|----------|---------|-------|-------------|
| S1 – Supply Chain & Dependencies | /10 | /10 | ± | ... |
| S2 – Secrets, PII & Info Disclosure | /10 | /10 | ± | ... |
| S3 – Input Validation, Parsers & Anti-DoS | /10 | /10 | ± | ... |
| S4 – Filesystem, Path Traversal & TOCTOU | /10 | /10 | ± | ... |
| S5 – Memory Safety, `unsafe` & FFI | /10 | /10 | ± | ... |
| S6 – CI/CD & Build Integrity | /10 | /10 | ± | ... |
| Conditional Pack (if active) | /10 | /10 | ± | ... |
| **Composite** | **/10** | **/10** | **±** | |

### 5.3 Threat Surface & Trust Boundaries

```mermaid
flowchart LR
  U[Untrusted Inputs] --> P[Parsers / Auth]
  P --> C[Core Logic]
  C --> F[Persistence / FS]
  C --> E[Exec / FFI]
  F --> D[Data Stores]
  E --> X[External Systems]
```

### 5.4 Evidence-Backed Findings

Every finding MUST include clickable `file:line` links, CWE-ID, exploitability assessment, and triage:
- **P0** — Exploitable vulnerability, exposed secret, RCE/injection, parser integer overflow, disabled TLS verification
- **P1** — Missing bounds/canonicalization, unpinned CI actions, weak permissions, missing fuzzing
- **P2** — Hardening polish, missing SBOM, defense-in-depth improvements

### 5.5 Prioritized Remediation Roadmap

| Priority | Action | Domain | CWE | Verification Command |
|----------|--------|--------|-----|----------------------|
| P0 | ... | S... | CWE-... | `...` |

> [!IMPORTANT]
> All proposed commits and code comments in the remediation roadmap **MUST NEVER** contain ticket numbers, phase numbers, sprint labels, or audit version numbers. Use timeless, domain-descriptive titles only.
