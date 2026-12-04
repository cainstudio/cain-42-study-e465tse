# e465-tse-test-set-escrow-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The exam belongs to the colony: a test chosen by the candidate's author is a claim.

| | |
|---|---|
| OMEGA seal | OMEGA-000000804 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T19:25:59Z |
| Merkle root | `4a589930c8b1dbf9c6e8d0c37b3c4315ea7eeb83b73794f3f51eef29bc3bac51` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **TEST_SET_ESCROW_SUPPORTED** |
| Files | 24 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e465-tse-test-set-escrow-2026-11-28/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `TSE_ACCEPTANCE_REGISTRY.json`
- `TSE_CONFIRM.json`
- `TSE_DEVIATIONS.json`
- `TSE_EXTERNAL_REVIEW_STATUS.json`
- `TSE_FINAL_REPORT.md`
- `TSE_LIMITATIONS.md`
- `TSE_MANIFEST.json`
- `TSE_MEMORY.json`
- `TSE_NEXT_PLAN.md`
- `TSE_OMEGA_SEAL.json`
- `TSE_PARTITION.json`
- `TSE_PILOT.json`
- `TSE_PREREGISTRATION.json`
- `TSE_PREREGISTRATION_FREEZE.json`
- `TSE_PUBKEY.pem`
- `TSE_PUBLIC_SUMMARY.md`
- `TSE_ROWS.json`
- `TSE_RUN_REPORT.json`
- `TSE_SIGNED_BODY.json`
- `verify_tse_offline.py`
