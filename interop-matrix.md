# Inji interoperability matrix

Generated 2026-12-22T02:18:41.165Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/67cc6bbf-a64f-403f-9cd6-d05228758010) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/05eabb40-27b4-4db2-a39e-d04dbe4c656b) | [✅ Pass (issued)](http://localhost:8100/runs/67a4a24d-f8dc-4293-8683-9134f1ed7dfa) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/975328d1-d4c9-4b6b-92e0-4a22492233ee) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/01dca3f0-fab0-4fb0-8b1d-a2206ac12ec0) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/3b952780-15b8-4bf7-90fb-09a5bb377504) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/7952bacd-b959-4d7e-a92c-9fbe30afa8e5) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
