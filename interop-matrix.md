# Inji interoperability matrix

Generated 2026-12-03T20:39:43.430Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/f11e59ea-9216-43d3-a4f0-467a442de33c) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/a3ec4de3-aa3e-44bf-bf32-1a48dc4119be) | [✅ Pass (issued)](http://localhost:8100/runs/6c2b0277-dd39-46bb-ad2e-834a3b2ea981) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/11058652-31e6-4509-b4a6-89c88b7aed37) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/db19f92d-99e8-4286-9886-2b6fd7c94ccb) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/6c68a7e1-1812-4dff-97bb-1f28ae336b2b) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/b5bde9c3-c9a5-4525-9567-100586dfa524) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
