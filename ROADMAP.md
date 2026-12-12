# YLSpec · roadmap

## Proposed delivery order

Use the linked checks to identify gaps first. If the current implementation already passes, record the evidence and skip the change. These proposals carry no release commitment.

1. Version accepted and rejected document vectors with the normative text. [Checks 1.1 and 1.2](ARCHITECTURE.md#L15-L27)
2. Close C ownership gaps under failure injection. [Checks 2.1 and 2.2](ARCHITECTURE.md#L29-L41)
3. Align CLI and bindings with the approved grammar and migration notes. [Checks 3.1 and 3.2](ARCHITECTURE.md#L43-L55)

## Verification plan

Baseline `03844f1aad`. Read the [architecture preamble](ARCHITECTURE.md#system-boundary) and [agent rules](AGENTS.md). These proposed checks track evidence separately from feature delivery. Existing release plans and policies retain their priority.

Start with 1.1. Use its baseline for downstream comparisons. Within each group establish the normal case before the edge case. Record revision, environment, path, input and observed result beside each completed leaf. Keep partial work open and add child IDs without renumbering. Recheck parents after every change.

- [ ] 1.0 Document grammar — [contract](ARCHITECTURE.md#L15-L19)
  - [ ] 1.1 Parse a minimal valid document with an extensions table. [Evidence criteria](ARCHITECTURE.md#L21-L23)
  - [ ] 1.2 Reject an extra root field, a BOM and literal NUL as separate fixtures. [Evidence criteria](ARCHITECTURE.md#L25-L27)

- [ ] 2.0 C ownership — [contract](ARCHITECTURE.md#L29-L33)
  - [ ] 2.1 Parse and release repeated documents under a memory checker. [Evidence criteria](ARCHITECTURE.md#L35-L37)
  - [ ] 2.2 Exercise early failure and confirm cleanup leaves no invalid access. [Evidence criteria](ARCHITECTURE.md#L39-L41)

- [ ] 3.0 Binding parity — [contract](ARCHITECTURE.md#L43-L47)
  - [ ] 3.1 Compare a shared typed vector in C and Python. [Evidence criteria](ARCHITECTURE.md#L49-L51)
  - [ ] 3.2 Pass a rejected vector to every changed binding and compare error classification. [Evidence criteria](ARCHITECTURE.md#L53-L55)
