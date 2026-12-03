# Canonical Auth and Profile Migration Handoff

## Purpose

This is the repository-local implementation handoff for patient-web issue
[#79](https://github.com/Maka-Integrated-Technology/ohealth-web-clean/issues/79).
It contains the provenance, vendoring procedure, browser contract and local
scope needed for another engineer to implement the migration without relying on
conversation history.

The backend is authoritative for authentication, account state, personas,
memberships, capabilities and professional verification. This repository owns
the non-dashboard web surface, including future patient authentication and
basic profile/settings routes.

## Canonical sources and immutable pins

- Backend handoff merge: [Ohealth-be PR #201](https://github.com/Maka-Integrated-Technology/Ohealth-be/pull/201)
- Backend handoff revision: `746a6e9ac1d8201b681e7b29d6a699debb09cca8`
- Full canonical handoff: [`docs/canonical-auth-profile-consumer-handoff-v1.md`](https://github.com/Maka-Integrated-Technology/Ohealth-be/blob/746a6e9ac1d8201b681e7b29d6a699debb09cca8/docs/canonical-auth-profile-consumer-handoff-v1.md)
- Runtime, OpenAPI and generated-client revision: `eb9decd4f1d736872df8e6f8565cdd2832bab105`
- Package: `@ohealth/api-client@0.1.0`

PR #201 changed documentation only. The runtime pin remains `eb9decd`; do not
replace it with the documentation merge or an unreviewed newer backend tip.

| Pinned file                                        | SHA256                                                             |
| -------------------------------------------------- | ------------------------------------------------------------------ |
| `contracts/openapi.json`                           | `7e56fd02b9a58b32aa8f60bc505c1b13950c552301c6af51b73b20b332b61231` |
| `packages/api-client/src/generated/client.ts`      | `e6693b8e6ac68a1846ac963fec1c76c40ea91e711b2310af49ab08672113ec03` |
| `packages/api-client/src/generated/schema.ts`      | `436d470a9fb6e067c17c5ff0e22f21753e9d60bbad54ca9c15160b0b702cf51d` |
| `packages/api-client/src/core/client.ts`           | `5f447bee05198732561f65f21f33eefcd8554d0bb94504c9abc8e75b31a1caa7` |
| `packages/api-client/src/core/types.ts`            | `18f4a91eae6e66ea00d7f488bcfef68209df98f73351b7ac265fe761ee0948d8` |
| `packages/api-client/src/core/api-client-error.ts` | `2a4ecc4e71d03718970bda94677f442432292346dcdefc75b538f739e9c3366f` |
| `packages/api-client/src/index.ts`                 | `8dfc0f505f96dcd1017765475064762fabaf7d540819c176fd4a4c1f039a4821` |
| `packages/api-client/package.json`                 | `2e3fb4c2e6822a950644cb5044adb68fd39c131b4e4cb9fc27c5c102d7810e51` |

## Vendor the generated client

There is no approved private registry for this phase. Vendor the complete
backend-owned `packages/api-client` directory from the pinned runtime revision
into `vendor/ohealth-api-client`. Preserve `src`, `dist`, generated headers,
handwritten core, README, manifest, TypeScript configuration and license
metadata. Never hand-edit generated source or compiled generated output.

Verify a clean source checkout before copying:

```bash
git clone https://github.com/Maka-Integrated-Technology/Ohealth-be.git /tmp/ohealth-backend-contract
git -C /tmp/ohealth-backend-contract checkout --detach eb9decd4f1d736872df8e6f8565cdd2832bab105
cd /tmp/ohealth-backend-contract
bash scripts/security/supply-chain-scan.sh
bash scripts/security/supply-chain-scan.test.sh
npm ci --ignore-scripts
npm run contract:check
npm run contract:validate
npm run api-client:check
npm run api-client:test
npm run api-client:build
```

Compare every table hash before import. Copy into a new, empty vendor directory
on the migration branch and reference the local package:

```json
{
  "dependencies": {
    "@ohealth/api-client": "file:vendor/ohealth-api-client"
  }
}
```

Commit the package, lockfile and this provenance file together. Add a CI script
that verifies the vendored canonical-file hashes and fails on unexpected drift.
Production builds must not fetch a floating backend branch, and consumer CI
must not silently regenerate a different client.

## Patient-web implementation scope

Current `dev` is the marketing/discovery application and has no approved
patient auth/profile route group. Create an explicit authenticated application
boundary and record the final concrete `src/app/...` routes in the PR. Do not
overload `src/app/contact`, `src/app/privacy` or `src/app/terms` as auth state
handlers.

Issue #79 owns:

- signup, current legal acceptance and contact verification;
- resend and challenge continuation;
- password and Google sign-in, login-code verification and MFA continuation;
- forgot/reset password;
- reload restoration, logout and active-session management;
- verified email and password change;
- patient basic profile/settings and private profile photo.

Patient clinical data, professional onboarding, booking and other product
domains are outside this migration.

## Browser transport and state rules

- Keep access tokens in memory only.
- Use backend-managed `Secure`, `HttpOnly`, host-only refresh cookies.
- Send browser session requests with `credentials: "include"` and
  `X-OHealth-Client: browser`; the browser, not JavaScript, supplies `Origin`.
- Serialize refresh through one application-wide owner.
- Retry only when failure is proven before dispatch. A missing response or 5xx
  after dispatch may follow committed rotation; clear state, best-effort logout
  and require sign-in instead of replaying the cookie.
- Restore context with one browser refresh followed by `GET /api/auth/me`.
- Route from server-returned account context and capabilities. Never use a
  client role, routing hint, persona guess or English message as authority.
- Map generated profile-photo input to browser `File`/`Blob` and `FormData`.
  Let the runtime set the multipart boundary and reject unsupported media.
- Clear state after logout, revocation, confirmed email/password change and
  authoritative refusal.
- Keep authentication failures enumeration-safe.

## Required evidence

- The pinned generated client is the only auth/profile contract source.
- Browser tests cover signup, verification/resend, password and Google sign-in,
  MFA, recovery, refresh/reload, logout and refusal cleanup.
- Patient profile/settings, sessions, verified email/password change and private
  photo replacement/removal are owner-only and tested.
- Tests distinguish definitely-unsent refresh from missing-response and 5xx
  ambiguity, prove no automatic replay, and inspect a real multipart boundary.
- No credential, proof, private media or personal data appears in storage,
  logs, telemetry, analytics, URLs, fixtures or screenshots.
- Run both supply-chain controls, configuration-integrity checks, formatting,
  lint, unit tests, Playwright tests and the production build.
- The PR links patient-web #79, backend #199, backend #72 and the exact pins and
  hashes. It records the final routes and redacted browser/network evidence.

## Completion boundary

Vendoring the package alone does not complete #79. Completion requires the
routes, generated operations, transport, state machine, drift control and tests
above. Do not promote until all applicable consumer migrations land and backend
#114 records coordinated staging evidence.
