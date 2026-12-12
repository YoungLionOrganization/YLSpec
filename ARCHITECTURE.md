# YLSpec · architecture

Inspected [03844f1aad](https://github.com/YoungLionOrganization/YLSpec/commit/03844f1aad336911d23e84952ca5a32ef4f1179e) on main. Read [agent rules](AGENTS.md) before editing. Use the IDs in the [roadmap](ROADMAP.md#verification-plan) to select the relevant section.

## System boundary

UTF-8 TOML 1.1 enters a portable C11 core. The CLI, bindings and editors consume the document contract. Versioned grammar governs acceptance.

**Local references** — [docs/specification.md](docs/specification.md), [docs/compatibility.md](docs/compatibility.md), [docs/publishing.md](docs/publishing.md), [docs/architecture.mmd](docs/architecture.mmd).

**Verification entry point** — Run the core tests, scripts/check_docs.py and the affected binding checks. Include both accepted and rejected vectors.

Each section identifies the implementation or distribution surface and the behavior to preserve. The two checks are acceptance criteria. They do not certify the baseline.

## 1. Document grammar

[docs/specification.md](docs/specification.md) · [src/ylspec.c](src/ylspec.c)

Version 0.1 requires _ylspec and data tables and permits extensions. Root validation precedes profile interpretation.

### 1.1 Baseline

Parse a minimal valid document with an extensions table.

### 1.2 Boundary case

Reject an extra root field, a BOM and literal NUL as separate fixtures.

## 2. C ownership

[docs/c-api.md](docs/c-api.md) · [tests/test_core.c](tests/test_core.c)

Callers rely on documented ownership for values and errors across successful and failed parses.

### 2.1 Baseline

Parse and release repeated documents under a memory checker.

### 2.2 Boundary case

Exercise early failure and confirm cleanup leaves no invalid access.

## 3. Binding parity

[scripts/bindings.py](scripts/bindings.py) · [tests/test_python.py](tests/test_python.py)

Language adapters must preserve core semantics without redefining the specification.

### 3.1 Baseline

Compare a shared typed vector in C and Python.

### 3.2 Boundary case

Pass a rejected vector to every changed binding and compare error classification.
