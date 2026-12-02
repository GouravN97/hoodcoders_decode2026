# Inji interoperability matrix

Generated 2026-12-02T16:20:03.770Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/3d38bcfe-9de6-483c-8146-f7e1bc362d61) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/02c606ad-d420-42e9-84cf-b00487d72c46) | [✅ Pass (issued)](http://localhost:8100/runs/55985bd9-f220-418c-bea9-6e193beeb4d5) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/c5f607c8-e225-49cc-ace4-0e386e6587cd) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/1947dcaf-27a4-440a-87c6-1a4e2a61c782) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/53a6faaf-5960-4ecd-b887-d33da77d1686) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/7d4866ae-0baa-4d78-ae87-cf0cf8b23c2c) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
