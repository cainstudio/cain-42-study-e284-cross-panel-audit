# e284-cross-panel-audit-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000238 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T14:46:19Z |
| Merkle root | `7a09e3c74d96ef8747b9567cb58f2d629c42808ff09eccefb676993008f3021f` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e284-cross-panel-audit-2026-11-25/`.

## Contents

- `E284_FINAL_REPORT.md`
- `E284_LIMITATIONS.md`
- `E284_MANIFEST.json`
- `E284_NEXT_PLAN.md`
- `E284_PREREGISTRATION.json`
- `E284_PREREGISTRATION_FREEZE.json`
- `E284_RESULTS.json`
- `E284_REVIEWER_INVITATION.md`
- `E284_REVIEWER_REGISTRY.json`
- `E284_ROWS.json`
- `E284_RUN_REPORT.json`
- `E284_SALT_REVEALED.json`
- `E284_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e284_offline.py`
