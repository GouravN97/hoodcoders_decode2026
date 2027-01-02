# Inji interoperability matrix

Generated 2027-01-02T01:26:26.144Z from 8 finished runs. Each cell is the latest run of that combination; negative tests (tampers, expected Invalid or Expired) are left out, so each cell says whether the normal path works. Versions are the ones the catalog reported when the run was created.

| Issuer | Wallet | Verifier | JSON-LD VC (`ldp_vc`) | SD-JWT VC (`vc+sd-jwt`) | mDoc / mDL (`mso_mdoc`) |
| --- | --- | --- | --- | --- | --- |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  |  | [✅ Pass (Valid)](http://localhost:8100/runs/7e034adb-3ec4-4d27-834b-525ed56f1687) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue only) | [✅ Pass (issued)](http://localhost:8100/runs/f761ada4-8e30-42de-bd29-7df1ee38a1e8) | [✅ Pass (issued)](http://localhost:8100/runs/9c58bc09-f73c-4c88-9755-ec3deb19885b) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab |  | [✅ Pass (Valid)](http://localhost:8100/runs/54060607-dad1-4f9d-ab42-540f2d5683c4) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | [✅ Pass (Valid)](http://localhost:8100/runs/a7bc2319-69b4-4a01-b08d-340013ade866) | [✅ Pass (Valid) · 2/2 passed](http://localhost:8100/runs/10e62ae2-696e-453c-b36a-b6cd65adf3e5) |  |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 |  | [✅ Pass (Valid)](http://localhost:8100/runs/4e914ed0-fbf5-4fa0-ba82-94206e3dbb0d) |  |

Legend: ✅ pass · ⚠️ pass with warnings · ❌ fail · ❔ inconclusive · ➖ known unsupported. In brackets: what the verifier answered or, for issue-only runs, whether the credential was issued into the wallet.
