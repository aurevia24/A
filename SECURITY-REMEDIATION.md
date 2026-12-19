# Aurevia credential exposure remediation

## Status and scope

The reachable commit `7701a7b4517acd4fcf3a97fa32c8e323dbf0f3fc` contains credential/configuration assignments in its commit-message body (reported at lines 4–140), and a historical `.env` blob contains credential assignments. No assigned values were printed or recorded here. In the current working tree, `.env` exists but is ignored and not tracked; its contents were not inspected during this verification. The blank `.env` file previously tracked by `HEAD` was removed in commit `c29e3a0e093ddb3ec733e505a5a30ff0f14b0fe4`.

Whether any value is real, currently active, or used by production could not be verified. Treat any real credential in the exposed material as compromised until its owner confirms it is unused and revoked. The owner subsequently authorized credential rotation only. This session cannot access the provider consoles or provision replacement values, so no credentials have been rotated or invalidated and no production settings have been changed. Published-history cleanup remains unauthorized; no Git history or remote refs were rewritten.

### Credential-like variable names found in reachable history

The following names were extracted from reachable historical `.env` files and commit messages using a local parser that emitted names only. Values were neither displayed nor saved. This is a potential-exposure inventory; actual credential validity and provider use remain unverified.

```text
ADMIN_PASSWORD
AI_SECRETS_ENCRYPTION_KEY
AKEDLY_API_KEY
AKEDLY_WEBHOOK_SECRET
AKEDLY_WIDGET_SECRET
ALPACA_API_KEY
ALPACA_SECRET_KEY
ALPHA_VANTAGE_API_KEY
AUREVIA_E2E_DATABASE_URL
AUREVIA_E2E_DIRECT_URL
BINANCE_API_KEY
BREVO_API_KEY
COINGECKO_API_KEY
COINMARKETCAP_API_KEY
CRON_SECRET
DATABASE_URL
DIDIT_API_KEY
DIDIT_WEBHOOK_SECRET
DIRECT_URL
FINNHUB_API_KEY
FMP_API_KEY
GEMINI_API_KEY
GNEWS_API_KEY
GROQ_API_KEY
KYC_ENCRYPTION_KEY
MARKET_DATA_API_KEY
MASSIVE_API_KEY
NEXTAUTH_SECRET
OPENAI_API_KEY
OPENROUTER_API_KEY
POSTGRES_PASSWORD
PUSH_DELIVERY_CRON_SECRET
PUSH_SUBSCRIPTION_ENCRYPTION_KEY
QVERIS_API_KEY
RESEND_API_KEY
SMTP_PASSWORD
STAGING_DATABASE_URL
STAGING_DIRECT_URL
TERMII_API_KEY
TOTP_ENCRYPTION_KEY
TWELVE_DATA_API_KEY
TWILIO_AUTH_TOKEN
VAPID_PRIVATE_KEY
VERIFICATION_CODE_SECRET
VERIFICATION_EMAIL_API_KEY
VERIFICATION_SMS_API_KEY
WITHDRAWAL_DESTINATION_ENCRYPTION_KEY
```

## Broader rotation checklist

This checklist is not evidence that every listed variable was found in the historical exposure.

For every row, exposure is **potential**; active status is **unverified**; rotate if the exposed value is a real credential. Replacement values must be configured only in the owning provider and the appropriate secret store (Render for production, GitHub Actions secrets for CI, and an ignored local `.env` for development). Never put replacements in source control or frontend variables.

| Variable | Provider / service | Depends on | Rotation notes |
|---|---|---|---|
| `ADMIN_PASSWORD` | Aurevia administrator account | Admin authentication | Owner-controlled password reset; verify the account and recovery process first. |
| `DATABASE_URL`, `DIRECT_URL`, `POSTGRES_PASSWORD` | PostgreSQL provider | Application database and Prisma | Rotate through the DB provider; update matching runtime secrets together. Preserve the existing database and records. |
| `STAGING_DATABASE_URL`, `STAGING_DIRECT_URL` | Staging database provider | Staging app and migrations | Confirm these target staging before rotation; do not substitute a new or empty database. |
| `AUREVIA_E2E_DATABASE_URL`, `AUREVIA_E2E_DIRECT_URL` | Local E2E PostgreSQL | Browser tests | Rotate only if these point to a shared environment; E2E must remain disposable and local. |
| `NEXTAUTH_SECRET` | Aurevia authentication | Session/token signing | Coordinate rotation; existing sessions may be invalidated. |
| `VERIFICATION_CODE_SECRET` | Aurevia verification | Email/SMS verification codes | Coordinate expiry/reissue behavior before rotation. |
| `AI_SECRETS_ENCRYPTION_KEY` | Aurevia application encryption | Stored AI-provider credentials | Do not replace in place; requires key-versioning and verified re-encryption/restore. |
| `KYC_ENCRYPTION_KEY` | Aurevia KYC storage | Encrypted KYC data | Do not replace in place; requires key-versioning and verified re-encryption/restore. |
| `TOTP_ENCRYPTION_KEY` | Aurevia MFA | Stored TOTP seeds | Do not replace in place; requires key-versioning and verified re-encryption/restore. |
| `PUSH_SUBSCRIPTION_ENCRYPTION_KEY` | Aurevia push notifications | Stored push subscriptions | Do not replace in place; requires key-versioning and verified re-encryption/restore. |
| `WITHDRAWAL_DESTINATION_ENCRYPTION_KEY` | Aurevia wallet | Stored withdrawal destinations | Do not replace in place; requires key-versioning and verified re-encryption/restore. |
| `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `QVERIS_API_KEY` | AI providers | Assistant/model services | Rotate in each provider console; check quotas and revoke only after replacement is verified. |
| `TWELVE_DATA_API_KEY`, `ALPHA_VANTAGE_API_KEY`, `FINNHUB_API_KEY`, `FMP_API_KEY`, `MASSIVE_API_KEY`, `COINGECKO_API_KEY`, `COINMARKETCAP_API_KEY`, `MARKET_DATA_API_KEY` | Market-data providers | Quotes, charts, market health | Rotate at the corresponding provider; identify the owner of the generic market-data key first. |
| `ALPACA_API_KEY`, `ALPACA_SECRET_KEY` | Alpaca | Broker/market-data integration | Confirm the account is paper-only and external execution remains disabled before changing credentials. |
| `BINANCE_API_KEY` | Binance | Exchange data integration | Verify scopes and disable withdrawals/trading permissions unless explicitly required. |
| `BREVO_API_KEY`, `RESEND_API_KEY`, `SMTP_PASSWORD` | Email providers | Verification and notifications | Rotate at the sending provider; verify sender/domain configuration without exposing test messages. |
| `TERMII_API_KEY`, `TWILIO_AUTH_TOKEN` | SMS providers | Verification and notifications | Rotate in provider consoles; validate delivery in staging. |
| `TWILIO_ACCOUNT_SID` | Twilio | SMS account identifier | Treat as sensitive metadata; verify with the account owner and replace only if provider guidance requires it. |
| `VERIFICATION_EMAIL_API_KEY`, `VERIFICATION_SMS_API_KEY` | Configured verification providers | Account verification | Identify the configured provider and rotate its key; production provider mapping is unverified. |
| `DIDIT_API_KEY`, `DIDIT_WEBHOOK_SECRET` | Didit KYC | Identity verification/webhooks | Rotate in the provider console; update webhook verification only after coordinated endpoint validation. |
| `AKEDLY_API_KEY`, `AKEDLY_WEBHOOK_SECRET`, `AKEDLY_WIDGET_SECRET` | Akedly | KYC/widget/webhooks | Confirm the integration is enabled, then rotate each credential at the provider and update its matching secret. |
| `SUPABASE_SERVICE_ROLE_KEY`, `KYC_SUPABASE_SERVICE_ROLE_KEY` | Supabase | Server-side storage/KYC | Rotate service-role keys in Supabase; confirm storage policies and service URLs before updating runtime secrets. |
| `CRON_SECRET`, `PUSH_DELIVERY_CRON_SECRET` | Aurevia scheduled endpoints | Background jobs/push delivery | Rotate with all authorized callers updated; do not expose in client code or logs. |
| `VAPID_PRIVATE_KEY` | Web Push | Push delivery | Coordinate with subscriptions; replacing the key can require users to resubscribe. |
| `GNEWS_API_KEY` | GNews | News feed | Rotate at the provider and update the server-side secret. |

`NEXT_PUBLIC_SUPABASE_ANON_KEY`, public URLs, sender addresses, feature flags, and other non-secret configuration are not listed as credentials. Verify their access policies separately; do not rotate a publishable key as if it were a service-role key.

## Owner-run rotation procedure

1. Assign an owner to each provider and confirm whether its exposed value was real, active, and used in production. This environment could not verify provider account state.
2. Prepare replacement secrets in the provider console. Use least privilege and provider-supported overlap where available.
3. Before changing runtime settings, test the replacement in an isolated staging environment and verify the corresponding integration.
4. Update only the matching secret in the provider dashboard or GitHub Actions secret store. Do not change unrelated production environment variables.
5. For encryption keys, first implement and test versioned keyrings and re-encryption/restore procedures. Never overwrite an encryption key before existing ciphertext is verified readable.
6. For `NEXTAUTH_SECRET`, schedule session impact and communicate expected reauthentication. Preserve user accounts, balances, ledger entries, and all other production records.
7. Revoke the old credential only after replacement verification; check provider audit logs and application health without exposing values.

## Published-history cleanup (not authorized or executed)

Credential rotation and history rewriting are separate operations. History cleanup requires explicit owner approval, repository-administrator coordination, and a complete ref/artifact inventory. Before any authorized rewrite: freeze writes, preserve a private recoverable backup, inventory branches/tags/pull-request refs and mirrors, remove the affected commit-message material, verify every reachable ref and artifact, coordinate collaborator re-clones, and confirm the replacement history with the repository owner. No force-push or rewrite was performed.

## Final verification update

This update records the latest verification against the existing working tree. It does not replace the rotation inventory or claim deployment readiness.

### Results

| Area | Status | Evidence / limitation |
|---|---|---|
| Repository identity | PASS | Repository root `/workspaces/Aurevia`, branch `main`, origin `aurevia3036/Aurevia`, application directory `/workspaces/Aurevia/Aurevia-main/Aurevia/aurevia`. `HEAD=c29e3a0e093ddb3ec733e505a5a30ff0f14b0fe4` is a direct child of the then-cached `origin/main=e1dced8eac374e71dd7660a463fa9fab9ef1a0f1`; no remote-only commits at that check (`origin/main...HEAD` count 0/1). The commit contains 42 paths. At the start of this registration follow-up, seven unstaged paths were present: five registration files, app `package.json`, and this report. |
| Current production HTTP responses | PASS | At 2026-11-30T01:18:17Z, `/` and `/login` returned HTTP 200; at 01:18:18Z `/register` and `/api/health` returned 200; at 01:18:19Z `/api/health/market` returned 200. This confirms point-in-time reachability only, not deployed revision or resolution of earlier 503s. |
| Root cause of earlier 503s | UNVERIFIED | Render logs/version metadata are unavailable. Local source can return 503 for database health failure or before `app.prepare()` completes, but neither is confirmed as the production cause. |
| Exit 143 diagnosis | UNVERIFIED | At 01:01:49Z, CPU PSI `avg10=79.06`; at 01:23:37Z, CPU PSI improved to `avg10=4.76` with 1.3 GiB available RAM. A TypeScript retry still exited 143. At 01:24:17Z cgroup memory/CPU limits were unlimited with zero OOM/kill events; no matching compiler process remained. Kernel logs did not expose OOM/SIGTERM records. Exit 143 indicates SIGTERM, but its sender remains unknown; do not infer OOM. No unrelated processes were stopped. |
| TypeScript | BLOCKED | Two sequential `npm run typecheck -- --incremental false` attempts exited 143 (SIGTERM); logs `/tmp/aurevia-typecheck-20261130.log` and `/tmp/aurevia-typecheck-20261130-retry.log`. The second attempt followed a marked improvement in CPU pressure; neither produced compiler diagnostics or a result. |
| ESLint | BLOCKED | Prior full/focused invocations and targeted `./node_modules/.bin/eslint components/PortfolioExtras.tsx components/InvestmentExperience.tsx components/InvestmentProgressCard.tsx tests/e2e/application.spec.ts` exited 143. Not rerun after the latest full-suite SIGTERM, to avoid compounding resource pressure. No passing result. |
| Prettier | BLOCKED | No repository-local Prettier binary is installed. No formatter check completed; no formatter dependency or files were changed to force a result. |
| Prisma schema | PASS | Current `prisma validate` accepted the schema. Client generation was previously terminated with exit 143, so generated-client freshness is unverified. |
| Local database migrations | PASS | All 75 current migrations (73 inherited from `origin/main` plus 2 additions) applied to a fresh disposable local PostgreSQL database. No production database was accessed or migrated. |
| Migration safety | PASS | No pre-existing migration file changed relative to `origin/main`. The two additions are additive: one adds `User.displayCurrencyMode` and updates only the new display-preference mode based on the existing preferred currency; the other creates a watchlist snapshot table and user FK. It does not drop or rewrite ledger/account data. Applied only to a disposable local DB; no production migration ran. |
| Full Vitest suite | PASS | `npm test -- --maxWorkers=1` exited 0 on 2026-11-30T01:15Z: 176 files, 964 tests passed in 64.41 seconds. Full log: `/tmp/aurevia-vitest-full-20261130.log`. |
| Focused Vitest suite | PASS | `npm test -- --maxWorkers=1 tests/currency-location.test.ts tests/display-currency.test.ts tests/currency-preference-route.test.ts tests/currency-rates-route.test.ts tests/market-watchlists.test.ts tests/market-watchlists-route.test.ts tests/market-health-route.test.ts` passed 7 files / 40 tests (exit 0). The registration suite `npm test -- --maxWorkers=1 tests/register-route.test.ts` passed 18/18 tests with exit 0 at 2026-11-30T01:56:26Z. Earlier focused runs passed 50 across 9 files and watchlist/avatar-testimonial subsets of 8 and 10 tests. |
| Next.js production build | BLOCKED | Previous `npm run build` attempts (Turbopack and webpack) exited 143 during Prisma generation/build startup. Not rerun after current TypeScript SIGTERM. No successful current-tree build. The historical successful GitHub Actions build is for `origin/main` commit `e1dced8eac374e71dd7660a463fa9fab9ef1a0f1`, not this repair commit. |
| Playwright / Chromium | BLOCKED | `npm run dev` now honors an explicitly supplied `AUREVIA_NEXT_DIST_DIR` and defaults to `.next-dev`; Playwright requests `.next-e2e`, and `next.config.mjs` uses that environment variable. The isolated runner serializes `.next-e2e` build access with `.next-e2e.lock`; the directories do not collide. Shell syntax/override checks passed. `npx playwright install chromium` was terminated with exit 143; Chromium is absent and browser tests did not run. |
| Currency preferences and display | UNVERIFIED | Focused currency/location/rate tests passed. An authenticated preference E2E covers portfolio, activity, and transactions and now asserts localized portfolio display, but Chromium did not run. Guest auto-detection/persistence and actual refresh behavior remain unverified in a browser. |
| Watchlist persistence | UNVERIFIED | The additive per-user snapshot table, account-scoped APIs, revision compare-and-swap, and localStorage merge/import are implemented; unit/route tests pass. No browser-backed cross-device database test ran, so persistence and isolation are not fully verified end-to-end. Migration has not been run in production. |
| Registration and responsive layout | PARTIAL | The current registration route regression suite passed 18/18 tests (exit 0), including identical status/body/cache/content-type/cookie/location response checks for new registration versus existing email, phone collision, email unique-constraint race, and phone unique-constraint collision. The client handles `REGISTRATION_ACCEPTED` with a neutral confirmation and no automatic sign-in; E2E coverage asserts that behavior and verifies successful account creation after a lost response, but Chromium was unavailable and those browser tests were not run. |
| Profile-photo upload/persistence/display and testimonials | BLOCKED | Avatar-route and client-story unit tests passed (10 earlier focused tests). E2E coverage exists for upload/display and testimonials, but Chromium did not start; browser persistence and five-star rendering are unverified. |
| Homepage hydration / refresh / direct routes | BLOCKED | E2E coverage exists for homepage visibility, refresh, and direct routes, but no current-tree browser test ran. |
| Authenticated dashboard refresh | BLOCKED | E2E coverage includes dashboard refresh/authenticated flows, but no current-tree browser test ran. |
| Market health and unavailable assets | UNVERIFIED | Focused market-health/provider tests passed. Public asset-failure and browser outage behavior were not executed in Chromium; live provider outage behavior remains unverified. |
| Dependency audit | PASS | The previously run package audit reported zero vulnerabilities. |
| Production financial integrity | UNVERIFIED | USD is the accounting currency in source; display-currency changes are presentation preferences. Complete current-tree concurrency, rollback, idempotency, and double-entry suites did not finish. No real trade or financial transaction was performed. |
| GitHub workflow | PARTIAL | `.github/workflows/deploy-render.yml` keeps verification on pushes and pull requests to `main`, but restricts its deploy job to manual dispatch from `main` with explicit `yes` confirmation. The production environment is referenced; required reviewers must still be configured in GitHub settings. The workflow pins the dispatch SHA, uses the Render API, and validates service URL, repository, expected root directory, branch, service type, and disabled native Auto-Deploy before triggering. YAML parsing, trigger/deploy-gate assertions, embedded Bash syntax, and service-guard fixtures passed; no workflow was activated. |
| Render service identity/configuration | BLOCKED | No authenticated Render API access or verified service ID/configuration was available; no `render.yaml` exists. The workflow requires `RENDER_SERVICE_ID` and `RENDER_API_KEY` in the protected `production` environment and fails closed if the service does not match the production URL/repository/expected root directory/main branch or native Auto-Deploy is active. The live service root directory, deployed build/start settings, health-check settings, native auto-deploy state, deployment ID/status, and explanation for historical 503s remain unverified. No deployment was triggered. |
| Branch reconciliation | BLOCKED | `main` and `aurevia-engineering-repair` have unrelated histories. No reconciliation, reset, commit, push, or history rewrite was performed. |
| Current security controls | UNVERIFIED | No secret values were read or printed. Historical credential assignments remain HIGH risk. Authentication, authorization, upload storage, rate limits, webhook verification, cache privacy, and transaction protections were not all revalidated end-to-end against the current tree. |
| Historical credentials | FAIL | Historical `.env` material and a commit message contain credential assignments. Treat every real exposed credential as compromised until provider owners verify and rotate/revoke it. Provider-console access was unavailable; none were rotated or revoked. |
| Deployment readiness | BLOCKED | Current-tree type/lint/build/browser checks did not complete, the Render service and native auto-deploy configuration are unverified, and production migration authorization is outstanding. Do not deploy from this evidence. |

### Security finding summary

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | `.env` in historical commit `21a68a6e41a2` | Historical blob; line range not retained | Historical credential assignments remain reachable in Git history; active status is unverified. | 9/10 |
| 2 | 🟠 HIGH | Historical commit message for `7701a7b4517acd4fcf3a97fa32c8e323dbf0f3fc` | 4–140 | Credential/configuration assignments in commit-message text; values are intentionally not reproduced. | 9/10 |
| 3 | 🟡 MEDIUM | `app/api/register/route.ts` | 97-118, 261-269 | Registration previously disclosed account or phone collision status. The local patch returns the same generic `200` `REGISTRATION_ACCEPTED` status/body/relevant headers for new registration and email/phone conflicts. Route regression coverage passed 18/18 at 01:56:26Z; browser-level confirmation and no-auto-sign-in remain unverified. | 9/10 |

These are exposure findings, not evidence that each value is currently valid. The committed `.env` deletion removes the blank tracked file from the current revision, while the ignored working-tree `.env` remains untracked; neither operation removes historical objects. No values were printed in this report.

The registration route and client now use a generic accepted response and neutral confirmation for successful registration and email/phone collisions; the response does not trigger automatic sign-in. The E2E test mocks the registration endpoint and checks that confirmation without forcing an authentication failure. The lost-response registration E2E test expects a generic confirmation, verifies the account was created, and asserts the caller remains unauthenticated. The latest focused run, `npm test -- --maxWorkers=1 tests/register-route.test.ts`, passed 18/18 tests with exit 0 at 2026-11-30T01:56:26Z. It compares status, JSON body, cache-control, content-type, set-cookie, and location between a successful new-user registration and existing-email, phone-collision, email unique-race, and phone unique-constraint responses. Browser tests were not run.

### Production configuration and migration notes

- The application has a Node 24.22.2 Dockerfile; its repository build and start commands are `npm run build` and `npm start`. The connected Render service's actual root directory and settings are not verified.
- The production health endpoint checks the database and can return 503 when database connectivity fails. The custom server also returns 503 while `app.prepare()` has not marked the application ready. Either could explain a transient startup/health 503, but neither explanation is confirmed as the cause of the earlier production responses.
- `20261129175000_display_currency_auto` adds `User.displayCurrencyMode` and classifies existing non-USD preferences as `MANUAL`; `20261130001500_market_watchlist_snapshots` adds a per-user JSON snapshot table with a cascading user foreign key. Both were tested only on disposable local PostgreSQL. Production migration approval and execution remain outstanding.
- Dashboard/provider access required to close the Render blockers: an authorized Render dashboard/API session to verify the service ID against the production domain, linked repository/branch, service root directory, build/start commands, health-check settings, native auto-deploy toggle, current deployment/version/logs, and required environment-variable names (values must remain private). Repository-admin access is required to configure required reviewers for the `production` GitHub Environment and provision its `RENDER_API_KEY` secret and `RENDER_SERVICE_ID` variable. The workflow no longer uses `RENDER_DEPLOY_HOOK_URL`; no deploy hook is called by repository workflows or scripts. Provider-console access is required for owners to assess and rotate any real historically exposed credentials, subject to explicit authorization.
- No production environment variables, Render settings, user data, financial records, or production database were changed.

### Prior repair commit and registration security patch

Commit `c29e3a0e093ddb3ec733e505a5a30ff0f14b0fe4` records the prior repair set, including `.env` deletion, `.gitignore`, workflow update, currency/watchlist work, and this report. The root `.env` remains locally present but ignored; its contents were not inspected. The current uncommitted follow-up changes `Aurevia-main/Aurevia/aurevia/package.json` so E2E development-server output-directory overrides work.

Application changes:

- `Aurevia-main/Aurevia/aurevia/app/api/currency-location/route.ts`
- `Aurevia-main/Aurevia/aurevia/app/api/currency-preference/route.ts`
- `Aurevia-main/Aurevia/aurevia/app/api/currency-rates/route.ts`
- `Aurevia-main/Aurevia/aurevia/app/api/health/market/route.ts`
- `Aurevia-main/Aurevia/aurevia/app/api/market/watchlists/route.ts`
- `Aurevia-main/Aurevia/aurevia/app/layout.tsx`
- `Aurevia-main/Aurevia/aurevia/app/wallet/transactions/page.tsx`
- `Aurevia-main/Aurevia/aurevia/components/AccountActivityExperience.tsx`
- `Aurevia-main/Aurevia/aurevia/components/AccountAppPreferences.tsx`
- `Aurevia-main/Aurevia/aurevia/components/DisplayCurrencyPanel.tsx`
- `Aurevia-main/Aurevia/aurevia/components/InvestmentExperience.tsx`
- `Aurevia-main/Aurevia/aurevia/components/InvestmentProgressCard.tsx`
- `Aurevia-main/Aurevia/aurevia/components/LiveMarketDashboard.tsx`
- `Aurevia-main/Aurevia/aurevia/components/MarketExperience.tsx`
- `Aurevia-main/Aurevia/aurevia/components/OrdersExperience.tsx`
- `Aurevia-main/Aurevia/aurevia/components/PortfolioExperience.tsx`
- `Aurevia-main/Aurevia/aurevia/components/PortfolioExtras.tsx`
- `Aurevia-main/Aurevia/aurevia/components/Providers.tsx`
- `Aurevia-main/Aurevia/aurevia/components/UserDashboardExperience.tsx`
- `Aurevia-main/Aurevia/aurevia/components/WalletExperience.tsx`
- `Aurevia-main/Aurevia/aurevia/lib/currency-location.ts`
- `Aurevia-main/Aurevia/aurevia/lib/display-currency-context.tsx`
- `Aurevia-main/Aurevia/aurevia/lib/display-currency.ts`
- `Aurevia-main/Aurevia/aurevia/lib/free-market-quotes.ts`
- `Aurevia-main/Aurevia/aurevia/lib/market-watchlists.ts`
- `Aurevia-main/Aurevia/aurevia/next-env.d.ts`
- `Aurevia-main/Aurevia/aurevia/package.json`
- `Aurevia-main/Aurevia/aurevia/playwright.config.ts`
- `Aurevia-main/Aurevia/aurevia/prisma/schema.prisma`
- `Aurevia-main/Aurevia/aurevia/prisma/migrations/20261129175000_display_currency_auto/migration.sql`
- `Aurevia-main/Aurevia/aurevia/prisma/migrations/20261130001500_market_watchlist_snapshots/migration.sql`
- `Aurevia-main/Aurevia/aurevia/tests/currency-location.test.ts`
- `Aurevia-main/Aurevia/aurevia/tests/currency-preference-route.test.ts`
- `Aurevia-main/Aurevia/aurevia/tests/currency-rates-route.test.ts`
- `Aurevia-main/Aurevia/aurevia/tests/e2e/application.spec.ts`
- `Aurevia-main/Aurevia/aurevia/tests/display-currency.test.ts`
- `Aurevia-main/Aurevia/aurevia/tests/market-health-route.test.ts`
- `Aurevia-main/Aurevia/aurevia/tests/market-watchlists-route.test.ts`
- `Aurevia-main/Aurevia/aurevia/tests/market-watchlists.test.ts`

This report includes the prior repair history and the current registration security verification. The `package.json` dist-directory override is a separate local change, required for Playwright's `.next-e2e` configuration, and is excluded from the registration security commit.

### Final readiness decision

**NOT READY / UNVERIFIED FOR PRODUCTION DEPLOYMENT.** Current-tree TypeScript, ESLint, build, and Chromium checks did not complete; exact Render service identity/configuration and native auto-deploy status are unknown; production migration approval is outstanding; historical credentials remain unrotated. A deployment must not be triggered based on the available evidence.

### Latest local-verification continuation (2026-11-30)

- At that verification snapshot, local `main` at `c29e3a0e093ddb3ec733e505a5a30ff0f14b0fe4` was a direct child of cached `origin/main` at `e1dced8eac374e71dd7660a463fa9fab9ef1a0f1`. No fetch, push, merge, rebase, amend, or reset had been performed at that point.
- At that verification snapshot, the registration patch, the existing `Aurevia-main/Aurevia/aurevia/package.json` edit, and report edits were unstaged. The package script supports an explicitly set `AUREVIA_NEXT_DIST_DIR` and defaults to `.next-dev`. Playwright requests `.next-e2e`, which is selected by `next.config.mjs`; the isolated E2E runner locks that build output. Shell override checks passed.
- Focused Vitest command passed 7 files / 40 tests. The full command `npm test -- --maxWorkers=1` passed 176 files / 964 tests in 64.41 seconds (exit 0; `/tmp/aurevia-vitest-full-20261130.log`).
- Next in the requested sequence, `npm run typecheck -- --incremental false`, exited 143 (SIGTERM; `/tmp/aurevia-typecheck-20261130.log`). After host CPU pressure fell from `avg10=68.43` to `4.76` and available memory was about 1.3 GiB, the same command was retried once and again exited 143 (`/tmp/aurevia-typecheck-20261130-retry.log`). Neither run produced TypeScript diagnostics; the signal sender is unknown and cgroup OOM counters stayed at zero. ESLint/build/browser checks were not queued after repeated termination; previous targeted ESLint/build attempts and Chromium installation also exited 143.
- At 2026-11-30T01:18:17–01:18:19Z, `/`, `/login`, `/register`, `/api/health`, and `/api/health/market` each returned HTTP 200. This is a reachability sample only; it does not verify Render deployment revision or explain previous 503s.
- The current tree contains 75 migration directories: 73 inherited migrations and 2 new migrations. No inherited migration file changed. The new migrations add one preference column and its classification update, and a separate per-user watchlist snapshot table/FK. All 75 were applied only to a disposable local database. No production migration ran.
- E2E source coverage exists for homepage refresh, login/registration/responsive layout, avatar upload, testimonials, currency preference/display, watchlist refresh/account isolation, and authenticated flows. None of those browser tests were executed in this continuation. The revised registration E2E test mocks `POST /api/register`, expects the generic confirmation page and login link, and no longer mocks or forces a failed credential callback.
- A names-only parser inventoried potential historical credential variable names above; no values were read or printed. Historical exposure remains unresolved.
- Clean Linux follow-up, one task at a time from the app root: `npm ci`; focused Vitest command above; `npm test -- --maxWorkers=1`; `npm run typecheck`; `npm run lint`; `DATABASE_URL=postgresql://test:test@127.0.0.1:5432/aurevia_e2e DIRECT_URL=postgresql://test:test@127.0.0.1:5432/aurevia_e2e npx prisma validate`; `npm run build`; `npx playwright install --with-deps chromium`; then `npm run test:e2e:chromium` (requires Docker for the isolated disposable PostgreSQL runner). Prettier cannot be checked with the current dependency set because no repository-local Prettier binary is installed.

### Requested follow-up: fix all reported issues

The safe repository remediation is committed: the blank tracked `.env` was removed, `.gitignore` excludes `/.env` and `/.env.*` while allowing `.env.example`, and `git check-ignore -v .env` confirms the ignore rule. The root `.env` remains locally present but untracked and ignored.

The two reported historical exposures cannot be fully remediated under the active restrictions and available access. The exposed commit-message/blob material remains in Git history; rewriting it is prohibited by the task instructions, and no provider consoles or replacement credentials are available to rotate/revoke exposed credentials. No secret rotation or history rewrite was performed. A code commit and push of the registration fix do not resolve the historical exposure. Until the credential owners rotate every real exposed credential and an authorized, coordinated history-cleanup plan is approved, both findings remain HIGH and unresolved.
