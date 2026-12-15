# Inji interoperability matrix

Generated 2026-12-15T15:03:18.144Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/4f200891-e139-4f1e-89a9-27e78930532f) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/3e2be310-6f71-46ba-bd82-89bc9ac86e10) | [✅ Pass (issued)](http://localhost:8100/runs/aa39f739-54a4-495a-b8dd-c1bbeacbc09f) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/506745d1-c4f1-4b6c-b4b4-29fa4d9bbfb9) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/9ce36b73-400e-4f7e-9266-f9ee473d84b9) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/9bd7ca67-fabc-493f-accb-6868d89c5c5f) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/1774d80c-c9c6-45ef-bd98-f992641e361f) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
