# Inji interoperability matrix

Generated 2026-12-24T00:37:13.710Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/c8f3ce37-441e-49fc-88ba-bf4ddee8b78b) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/d9473e7a-1f1d-4557-8098-2c4ad8a3185b) | [✅ Pass (issued)](http://localhost:8100/runs/541ec99b-d754-4f01-b8e6-c6d7c7436a14) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/3bf1e84c-103c-403c-bbc2-fd5167bc9c95) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/20cfbbf7-0c60-4b9a-8a4d-43c71b15cdeb) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/2eb0e7f5-aa3b-4348-acba-65ef90dc4126) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/5dc86f75-90dc-4d1f-90df-7736c0841573) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
