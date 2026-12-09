# Inji interoperability matrix

Generated 2026-12-09T04:58:35.804Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/90ae9e84-03b5-4c73-9fcc-94d25dcad6c0) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/0b82426e-119a-4d71-b113-2c77233cdc6a) | [✅ Pass (issued)](http://localhost:8100/runs/bc6c6d6a-2df3-49ef-84c9-2324edc515a3) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/3003bda9-7213-4283-ae07-a8918d5c19cf) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/ded7081c-ebe4-416f-b62d-691beb5a6382) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/1f32edcf-7513-48f2-830e-8d5b3c817636) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/6b66f06e-1abd-4cb8-8ee3-468dba1a3fdb) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
