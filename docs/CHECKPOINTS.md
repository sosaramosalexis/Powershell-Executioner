# Executioner Checkpoints

## E0 — Repository foundation

**Status: Documentation established; implementation not started.**

Scope:
- Define Executioner's responsibility as the controlled execution boundary.
- Document separation from PSI and Reporter.
- Establish the trust model, deny-by-default posture, and execution-disabled foundation.
- Record the current PSI request envelope without inventing response fields.
- Define staged implementation and security exit criteria.

Evidence:
- `README.md`
- `docs/FOUNDATION.md`
- `docs/INTEGRATION-CONTRACT.md`

Next checkpoint: **E1 — Protocol models and parser**, beginning only after reviewing the foundation and confirming the response contract against PSI's authoritative implementation.

## Checkpoint rules

- Work on feature branches; keep `main` protected.
- Require relevant CI checks to pass on the exact same commit SHA before marking a code checkpoint complete.
- Do not advance after a failed required check.
- Keep execution disabled until an explicitly approved, security-reviewed milestone.
- Record evidence, decisions, and the next checkpoint here.
