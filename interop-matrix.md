# Inji interoperability matrix

Generated 2026-12-08T06:51:21.881Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/85f1f656-e397-41f6-8d35-043756d59445) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/c9c413af-1959-4b69-abf2-73dfa34938ed) | [✅ Pass (issued)](http://localhost:8100/runs/6f51d6d7-d56e-4c03-bba7-9a86833a8a4f) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/f90bff0d-9a31-4604-9bfe-b69ceb3d76ad) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/1bc9956c-a8c1-4e6a-b81f-0f19906edc3f) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/b683b33e-0050-43d5-a99a-ac17cc481265) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/ff0af3d0-c970-4731-bc48-c6ea3bd67ef2) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
