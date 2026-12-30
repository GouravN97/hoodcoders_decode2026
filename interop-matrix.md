# Inji interoperability matrix

Generated 2026-12-30T01:28:46.440Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/b0ef4a75-71de-4b0d-bb74-1403520ddcf0) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/833e68ee-18aa-4a70-8c3c-40bfa6de25be) | [✅ Pass (issued)](http://localhost:8100/runs/d81b02b5-aa31-4ff2-92e4-250ef3a535bd) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/6e3427ae-4778-42bc-8a54-fb24d15fae4d) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/a946a086-6bef-49b6-a239-1efa21bca953) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/95ecf19b-45b0-40a5-9f01-00163f46b4a1) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/421b6b30-c8ca-457f-a06d-8c1198b9a95a) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
