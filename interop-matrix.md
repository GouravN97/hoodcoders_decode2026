# Inji interoperability matrix

Generated 2026-12-10T09:00:56.310Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/22298b55-473c-4343-a01e-0263562cac67) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [❌ Fail (not issued)](http://localhost:8100/runs/009be552-5693-4421-a865-948325b9d2d0) | [✅ Pass (issued)](http://localhost:8100/runs/766cb834-4d44-423d-8650-c1c6747eea6b) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/25f81cbf-d223-42fc-81db-a7d06f893f01) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [❌ Fail (no result)](http://localhost:8100/runs/ab45d30d-22ab-4c27-bf32-f59171e4365b) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/2e1e2ef1-5a0f-4e53-bf67-5851e98858ec) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/1acb1060-e194-4ccf-8291-ce13c6911573) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
