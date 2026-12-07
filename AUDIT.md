# Audit status

This repository is part of the CAIN-42 evidence family. Independent review infrastructure:
<https://github.com/cainstudio/cain-42-independent-review>.

- Status: `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`
- Verification is **record-level**: it checks hashes, Merkle bindings, Ed25519 seals and the
  bundle's own standalone verifier. It does not prove a scientific claim.
- Engine source is withheld (FIRME AI CORPORATION IP).
- External reviewers: 0. External reproductions: 0.

## Commands

```bash
python3 -m venv .audit-venv && . .audit-venv/bin/activate
python -m pip install -r requirements-audit.txt
python3 -I verify_all.py --profile full --seed my-seed
```

Statuses: `PASS`, `PARTIAL` (a required check was not run), `FAIL`, `BLOCKED` (missing dependency or
timeout), `UNSUPPORTED` (no verifier). `PARTIAL` and `BLOCKED` are never reported as `PASS`.
