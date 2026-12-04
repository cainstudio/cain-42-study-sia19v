# sia19v-mutation-audit-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Mutation audit of the statistics that certify every verdict in the line.

| | |
|---|---|
| OMEGA seal | OMEGA-000001255 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T20:13:49Z |
| Merkle root | `8b0c6e1c95662a3be595f9dd8d8f011417a098df9471af23d06dabb258c3b1c9` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **STATISTICAL_CORE_UNDER_TESTED_REPAIR_PROVEN** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/sia19v-mutation-audit-2026-11-30/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SEEDS.revealed.json`
- `SIA19V_DESIGNATION.json`
- `SIA19V_ENGINE_FREEZE.json`
- `SIA19V_PREREGISTRATION.json`
- `SIA19V_ROWS.json`
- `SIA19V_RUN_REPORT.json`
- `VERIFICATION_RESULTS.json`
- `verify_sia19v_offline.py`
