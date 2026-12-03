# AGENTS.md

`medusa-plugin-comgate` — Comgate payment provider for Medusa v2 (REST v2.0 JSON API). Published to npm. `README.md` is the user documentation.

## Commands

Use Node.js 22.22 or later for development (the dev dependencies use the latest Medusa). `engines` describes the stores that install the plugin, not the development setup.

```bash
bun install
bun run check     # format:check + lint + typecheck + unit tests (CI runs this)
bun run format    # oxfmt, rewrites files
bun run build     # medusa plugin:build -> .medusa/server
COMGATE_MERCHANT=… COMGATE_SECRET=… bun run smoke   # live Comgate test API, no Medusa needed
```

## Layout

- `src/providers/comgate/service.ts` payment provider; `lib/client.ts` Comgate HTTP client (retries, credential redaction); `types.ts` options.
- `src/providers/comgate/__tests__/` unit tests with mocked `fetch`; `package-contract.spec.ts` guards the published package shape.
- `src/api/hooks/payment/comgate_comgate/route.ts` answers the portal's `GET` check on the webhook path.

## Rules

- **Medusa compatibility is a contract.** Peer dependencies stay `2.x` and `engines` keeps Node 20.19, so stores on older Medusa can install and update. Dev dependencies track the latest Medusa.
- TypeScript stays on the newest release with a JS compiler API (6.x): ts-jest and `medusa plugin:build` need it, 7.x has none.
- The webhook never trusts the PUSH body: status, amount and currency come from the Comgate API, and the amount must equal the payment session. Keep it that way.
- Never log or return credentials (`secret`, Basic token, `proxy_key`).
- Refunds and pre-auth captures retry only when the connection never opened.
- No runtime dependencies.
- User documentation (README, CHANGELOG) is written in ASD-STE100 Simplified Technical English: short sentences, active voice, one instruction per sentence.
- Every user-visible change gets a CHANGELOG entry under the next version.
- Release: branch `release/x.y.z`, PR to `main`, CI green, merge, then `npm publish` from `main`.
