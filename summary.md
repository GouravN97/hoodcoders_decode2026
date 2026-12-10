# Interop suite: nightly

**Failed** — 30 lanes: 21 pass · 5 fail · 3 known gap · 1 error.

Run from 2026-12-10T08:57:59.884Z to 2026-12-10T09:00:56.276Z against http://localhost:8101. Versions are the ones the catalog reported for each run.

| Issuer | Wallet | Verifier | Format | Proof | Test | Expected | Observed | Verdict | Result | Run |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | SD-JWT VC | ES256 | valid path | Valid | Valid | Pass | ✅ pass | [f2ec2161](http://localhost:8100/runs/f2ec2161-e58a-43cf-9aad-a6544b463c6c?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | JSON-LD VC | — | valid path | Valid | — | Fail | ❌ fail | [ab45d30d](http://localhost:8100/runs/ab45d30d-22ab-4c27-bf32-f59171e4365b?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | SD-JWT VC | ES256 | valid path | Valid | Valid | Pass | ✅ pass | [1acb1060](http://localhost:8100/runs/1acb1060-e194-4ccf-8291-ce13c6911573?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue-only) | SD-JWT VC | ES256 | issue-only | Valid | — | Pass | ✅ pass | [766cb834](http://localhost:8100/runs/766cb834-4d44-423d-8650-c1c6747eea6b?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | — (issue-only) | JSON-LD VC | — | issue-only | Valid | — | Fail | ❌ fail | [009be552](http://localhost:8100/runs/009be552-5693-4421-a865-948325b9d2d0?view=inspector) |
| — (present-only) | Mock wallet 0.1.0 | Inji Verify 0.18.2 | SD-JWT VC | ES256 | present-only | Valid | Valid | Pass | ✅ pass | [2e1e2ef1](http://localhost:8100/runs/2e1e2ef1-5a0f-4e53-bf67-5851e98858ec?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | SD-JWT VC | ES256 | T-SIG-FLIP | Invalid | Invalid | Pass | ✅ pass | [c5119769](http://localhost:8100/runs/c5119769-0d55-4cbd-b3a1-6917ed96a41f?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | JSON-LD VC | — | T-SIG-FLIP | Invalid | — | Fail | ❌ fail | [73e03fcd](http://localhost:8100/runs/73e03fcd-a701-4008-960f-fd768c3d39e4?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | SD-JWT VC | ES256 | T-CLAIM-EDIT | Invalid | Invalid | Pass | ✅ pass | [ccdc7de0](http://localhost:8100/runs/ccdc7de0-653d-46b4-8a7e-fb1122238a20?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | JSON-LD VC | Ed25519Signature2020 | T-CLAIM-EDIT | Invalid | — | Fail | ❌ fail | [3f106ee9](http://localhost:8100/runs/3f106ee9-aa8b-435d-b23b-3b6dec7930a0?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | SD-JWT VC | ES256 | T-EXPIRED | Valid but expired | Valid but expired | Pass | ✅ pass | [3643b1ac](http://localhost:8100/runs/3643b1ac-81c6-4325-a20a-0e845fc30cd1?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | JSON-LD VC | Ed25519Signature2020 | T-EXPIRED | Valid but expired | — | Fail | ❌ fail | [1336637e](http://localhost:8100/runs/1336637e-9d0a-48e4-bdba-deb5a8296425?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | SD-JWT VC | ES256 | T-WRONG-TYPE | Invalid | Valid | Fail | 🟠 known gap | [d0fe935f](http://localhost:8100/runs/d0fe935f-7a08-4a23-ad8c-2340e5dd5bd4?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | JSON-LD VC | Ed25519Signature2020 | T-WRONG-TYPE | Invalid | — | Fail | 🟠 known gap | [1034cc1d](http://localhost:8100/runs/1034cc1d-49eb-4458-9be9-9047e08bb75f?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify 0.18.2 | SD-JWT VC | ES256 | T-NONCE-REPLAY | Invalid | Valid | Fail | 🟠 known gap | [f1fafe86](http://localhost:8100/runs/f1fafe86-a003-458e-abb1-a6c13df61ed6?view=inspector) |
| inji-certify | mock-wallet | inji-verify | JSON-LD VC | — | T-NONCE-REPLAY | Invalid | — | — | 💥 error | — |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | SD-JWT VC | ES256 | T-SIG-FLIP | Invalid | Invalid | Pass | ✅ pass | [50fb34c9](http://localhost:8100/runs/50fb34c9-3f41-40a2-ad88-408a34f7cd18?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | SD-JWT VC | ES256 | T-CLAIM-EDIT | Invalid | Invalid | Pass | ✅ pass | [d817d55b](http://localhost:8100/runs/d817d55b-b0a8-4a54-bea2-c0288b21afb1?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | SD-JWT VC | ES256 | T-WRONG-TYPE | Invalid | Invalid | Pass | ✅ pass | [9f21a496](http://localhost:8100/runs/9f21a496-a7ba-48c1-9fc5-43fa3df8b723?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | SD-JWT VC | ES256 | T-NONCE-REPLAY | Invalid | Invalid | Pass | ✅ pass | [f9de64a5](http://localhost:8100/runs/f9de64a5-ecbb-4cbd-a3bc-55c6b30ef0d3?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | SD-JWT VC | ES256 | T-EXPIRED | Valid but expired | Valid but expired | Pass | ✅ pass | [0f189dfa](http://localhost:8100/runs/0f189dfa-e3e0-4525-9617-d9abd6fed441?view=inspector) |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | mDoc / mDL | — | valid path | Valid | Valid | Pass | ✅ pass | [22298b55](http://localhost:8100/runs/22298b55-473c-4343-a01e-0263562cac67?view=inspector) |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | mDoc / mDL | — | T-SIG-FLIP | Invalid | Invalid | Pass | ✅ pass | [e2c2ed64](http://localhost:8100/runs/e2c2ed64-4efa-43cd-93ce-36b95adfa8de?view=inspector) |
| Inji Certify (mock mDoc) 0.14.0 | Mock wallet 0.1.0 | Mock verifier 0.1.0 | mDoc / mDL | — | T-CLAIM-EDIT | Invalid | Invalid | Pass | ✅ pass | [546a6bde](http://localhost:8100/runs/546a6bde-9627-4143-865a-37e73e3c754d?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab | SD-JWT VC | ES256 | valid path | Valid | Valid | Pass | ✅ pass | [25f81cbf](http://localhost:8100/runs/25f81cbf-d223-42fc-81db-a7d06f893f01?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab | SD-JWT VC | ES256 | T-SIG-FLIP | Invalid | Invalid | Pass | ✅ pass | [1ee444f2](http://localhost:8100/runs/1ee444f2-2ae5-4118-b3f9-184a99d52608?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab | SD-JWT VC | ES256 | T-CLAIM-EDIT | Invalid | Invalid | Pass | ✅ pass | [22c8647e](http://localhost:8100/runs/22c8647e-d5f3-40ee-93c8-af6ac4d71ed4?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab | SD-JWT VC | ES256 | T-WRONG-TYPE | Invalid | Invalid | Pass | ✅ pass | [39461d31](http://localhost:8100/runs/39461d31-c79a-4d8e-9f05-0a69ebcd0e4a?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab | SD-JWT VC | ES256 | T-NONCE-REPLAY | Invalid | Rejected | Pass with warnings | ✅ pass | [5b2688c4](http://localhost:8100/runs/5b2688c4-31bf-4366-a883-37f3f6a43331?view=inspector) |
| Inji Certify 0.14.0 | Mock wallet 0.1.0 | Inji Verify (MOSIP Collab) collab | SD-JWT VC | ES256 | T-EXPIRED | Valid but expired | Valid but expired | Pass | ✅ pass | [c19f9fc1](http://localhost:8100/runs/c19f9fc1-d755-4c66-8924-8f0ddca7bb7c?view=inspector) |

## Failures

- **inji-certify → mock-wallet → inji-verify · ldp_vc**: observed no result, expected Valid; at oid4vci.credential: POST https://certify.localhost:8443/v1/certify/issuance/credential failed: The operation was aborted due to timeout (HTTP 502)
- **inji-certify → mock-wallet → inji-verify · ldp_vc · issue-only**: observed no result, expected Valid; at oid4vci.credential: POST https://certify.localhost:8443/v1/certify/issuance/credential failed: The operation was aborted due to timeout (HTTP 502)
- **inji-certify → mock-wallet → inji-verify · ldp_vc · T-SIG-FLIP · expect INVALID**: observed no result, expected Invalid; at oid4vci.credential: POST https://certify.localhost:8443/v1/certify/issuance/credential failed: The operation was aborted due to timeout (HTTP 502)
- **inji-certify → mock-wallet → inji-verify · ldp_vc · T-CLAIM-EDIT · expect INVALID**: observed no result, expected Invalid; at verify.result: GET http://127.0.0.1:3003/v1/verify/vp-result/txn_3f106ee9aa8b435db23b3b6dec7930a0 failed: The operation was aborted due to timeout
- **inji-certify → mock-wallet → inji-verify · ldp_vc · T-EXPIRED · expect EXPIRED**: observed no result, expected Valid but expired; at verify.result: GET http://127.0.0.1:3003/v1/verify/vp-result/txn_1336637e9d0a48e4bdbadeb5a8296425 failed: The operation was aborted due to timeout
- **inji-certify → mock-wallet → inji-verify · ldp_vc · T-NONCE-REPLAY · expect INVALID**: POST /api/runs?trigger=nightly: 400 No earlier untampered JSON-LD VC run passed this verifier, so there is no vp_token to replay. Run a normal full run first.

## Known gaps

- **inji-certify → mock-wallet → inji-verify · vc+sd-jwt · T-WRONG-TYPE · expect INVALID** (gap 1: Inji Verify accepts a wrong credential type): still present — observed Valid, expected Invalid; at verify.result: Expected INVALID, verifier returned VALID
- **inji-certify → mock-wallet → inji-verify · ldp_vc · T-WRONG-TYPE · expect INVALID** (gap 1: Inji Verify accepts a wrong credential type): still present — observed no result, expected Invalid; at verify.result: GET http://127.0.0.1:3003/v1/verify/vp-result/txn_1034cc1d49eb44589be99047e08bb75f failed: The operation was aborted due to timeout
- **inji-certify → mock-wallet → inji-verify · vc+sd-jwt · T-NONCE-REPLAY · expect INVALID** (gap 2: Inji Verify does not check the SD-JWT key-binding nonce): still present — observed Valid, expected Invalid; at verify.result: Expected INVALID, verifier returned VALID
