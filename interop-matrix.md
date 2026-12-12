# Inji interoperability matrix

Generated 2026-12-12T10:42:34.545Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/f3efb16c-57f0-4f7e-a7ac-59ae4dd8679f) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/2af7d37c-3f98-4333-8226-5e5981c621cc) | [✅ Pass (issued)](http://localhost:8100/runs/094b084a-28ec-4d47-82ea-0b444a928a4d) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/ce65a25e-b68b-4087-9556-07485f6bd7b9) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/a7d9ba1b-0252-4571-9f36-7810e736ef43) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/09ae2a4b-5ebb-4c5b-93ae-d4aa42fbc6c4) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/b4404d60-f5f2-42a0-9188-90d4280d5358) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
