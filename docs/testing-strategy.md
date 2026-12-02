# Testing strategy

Status: planned verification. No test files, dependencies, runnable commands, CI workflows, coverage reports, or recorded passing application checks exist. Add relevant tests with each implementation slice; do not wait until the release milestone. The [product scope and roadmap](product-requirements.md#roadmap-and-milestone-acceptance) distinguish initial MVP checks from future-feature checks.

## Test layers

| Layer | Tools/direction | What to prove |
| --- | --- | --- |
| Backend unit | xUnit; select test doubles only where needed | Application rules, owner-scope decisions, date handling, reference validation, DTO mapping, and URL policy without starting the API. |
| Mobile unit | Flutter/Dart unit tests | URL-policy feedback, API DTO mapping, presentation/application state transitions, draft handling, and authentication failure recovery. Mock transport/platform boundaries, not private implementation methods. |
| Mobile widget | Flutter widget tests | Accessible forms, labels, text scaling, pending/error/success feedback, reviewed destinations, manual fallback, and separate save/open actions. |
| Backend integration | xUnit with ASP.NET Core test hosting and disposable real MariaDB | EF Core migrations/mappings, actual constraints, transactions, numeric concurrency tokens, scoped queries, pagination, HTTP contracts, and authentication/authorization middleware. Choose a free container harness during implementation; do not use EF Core InMemory or SQLite as MariaDB evidence. |
| Mobile integration | Flutter integration tests on Android emulator/device | Critical journeys across Flutter, API, identity, and persisted records using synthetic data and a controlled OIDC provider. |
| Device/exploratory | Real Android devices initially; iOS simulator/device later | Camera permissions/decoding/lifecycle, native callbacks and secure storage, external browser launching, accessibility, small layouts, and interrupted networks. Emulators do not prove real-camera behavior. iOS requires macOS/Xcode access. |

## Required MVP scenarios

| Area | High-value checks |
| --- | --- |
| Ownership | Two synthetic accounts; the second cannot list/read/patch/delete the first's event or children. Test every ID filter and scoped association, including a company from another event owned by the same user. |
| Identity/API security | Valid access token maps issuer/subject to one account. Reject missing/expired tokens, wrong issuer/audience, bad signatures, ID tokens, and missing API permission. Verify `401`/Bearer challenges, `403`, safe problem bodies, and no private caching through actual middleware. If opaque tokens are selected, test configured introspection failures too. |
| Native authentication | System-browser PKCE flow, state/nonce mismatch, canceled/stale callbacks, registered redirects, refresh failure/rotation where configured, secure persistence/backup settings, sign-out credential cleanup, and documented revocation limitations. API credentials never reach saved destinations. |
| URL policy | Preserve valid HTTPS path/query/fragment/escapes. Reject unsupported schemes, relative URLs, credentials, literal IPs, local/internal hosts, unusual ports, whitespace/control characters, backslashes, and invalid DNS labels. Share IDN/punycode/parser edge-case fixtures between Dart and C#. Prove the server never fetches destinations. |
| QR flow | One reviewed result per scan; no navigation on decode; manual fallback after denied/unavailable camera; invalid payload feedback; release camera on exit/backgrounding. Pending submission is disabled; save failure retains the active draft and success only offers an explicit open action. |
| Navigation | Revalidate and confirm existing saved links, then launch only the chosen HTTPS URI in an external browser. Capture/stub launch calls in automated tests; verify platform behavior manually on real Android. Never attach API headers or report third-party completion. |
| Database | Blank-schema EF Core migration, real Guid/date/time/precision mappings, required company notes, scoped composite foreign keys, transaction rollback, duplicate URLs, and restricted parent deletion. Add upgrade tests when a released baseline exists. Test the chosen MariaDB release's isolation behavior. |
| Concurrency | Two writers with the same ETag: one succeeds, one receives `412`. Test missing/malformed `If-Match`, conditional deletion, atomic version increments, and simultaneous dependency creation/deletion. |
| Validation | Blank/overlong fields, unknown/server-managed/null fields, malformed JSON/UUIDs, invalid enums, date order, IANA zones, and pagination/filter limits. Nonnull future opportunity references/filters are rejected in the MVP. |
| Company notes | Plain-text display preserves line breaks and does not interpret markup. Every note requires an in-scope company for the initial MVP. Restart/refetch shows persisted content without an offline cache. |
| Recovery | Network interruption, expired tokens, validation errors, dependency conflicts, stale forms, and uncertain POST results produce useful feedback without false success, automatic duplicate submission, or an offline queue. Process termination may discard an unsaved draft. |

Use an injected clock for date/timestamp rules. Parameterize URL cases and check behavior/invariants rather than mocks that mirror implementation lines. Do not remove security controls or replace production authorization policies just to pass protected tests.

## Checks when future features are introduced

- Check-in and application state remain independent. Scanning, saving, opening, and category changes affect neither. Correcting one opportunity leaves company check-in and sibling opportunities unchanged; test reset/date/timestamp rules.
- Contact, opportunity, and task endpoints enforce the same ownership/reference/filter rules as the MVP. A link's optional opportunity must match its company/event; referenced opportunities cannot be deleted until links are cleared or deleted.
- Event-only notes and tasks support their documented nullable associations. Test task completion/reopening timestamps, filtering, and event-zone display across daylight-saving boundaries; application dates use an injected clock and event time zone.
- Add privacy/permission/data-retention tests with reminders, analytics, offline storage, or AI only after those features have an approved design. They are not prerequisites for the initial MVP test suite.

## Core integration journeys

1. **Local technical slice:** Flutter reaches the local API and proves a MariaDB round trip with synthetic data. This is connectivity evidence, not secure business-workflow evidence.
2. **Authenticated manual workflow:** sign in → create event → add company/note → review/save manual HTTPS link → restart/refetch → review and explicitly open. Prove another account cannot access the records.
3. **QR capture:** deterministic synthetic QR payload → review → label → save → explicit open. Separately exercise denied-camera fallback and a real-device scan.
4. **Recovery/deletion:** reject unsafe URLs, retain a failed draft, resolve a stale edit, remove child records, and delete parents in the documented order.

Stub external destination launching in automated journeys; do not submit applications, contact people, depend on live career pages, or claim an external process completed. Use a controlled test identity provider for full OIDC journeys, plus a later manual smoke check against the selected provider. Backend token-validation tests can use controlled signing keys/metadata with the actual middleware. Never use production accounts or bypass production policies.

## Test data and CI plan

- Use reserved example domains, fabricated company names, generated UUIDs, and synthetic identity claims. No private QR tokens or real personal details.
- Isolate user/event scope per test; use disposable MariaDB databases/containers and deterministic cleanup. Never run against production. Pin the database image to the verified runtime version used by local Compose/deployment.
- Redact credentials, headers, query strings, URLs, notes, and future contact details. Limit screenshots/traces to synthetic data and configure short artifact retention when workflows are introduced.
- Plan GitHub Actions jobs for Flutter formatting/static analysis/unit/widget checks, backend build/xUnit unit tests, MariaDB integration tests, and a small Android integration journey. Choose runnable commands only from actual project manifests/tooling once introduced. A container-capable runner is required for database containers; Android automation needs an emulator/device-capable environment.
- Use free local tools and Android emulator/device testing first. Add wider device checks for camera/navigation changes. iOS CI/signing is later work requiring macOS/Xcode; do not silently introduce a paid service.
- Documentation-only work requires relative-link, terminology, example, API/schema consistency, whitespace, and diff checks. No placeholder workflow is needed and no application tests can run yet.
- Once configured, relevant checks and reviewer approval should gate merges. Do not mask flakes with unexplained retries; retain actionable diagnostics and fix isolation.

## Release evidence and unresolved items

Coverage percentages do not replace critical-path and negative-path evidence. Before Google Play preparation is complete, verify release-mode permissions, trusted HTTPS, callback registration, signing-key handling, privacy/data disclosures, and the then-current store requirements. No release checks have run.

Exact SDK/provider/plugin versions, test helpers/container harness, runnable commands, CI runner/job choices, Android support range, test OIDC provider, performance budgets, deployment checks, and device coverage remain open. Record verified commands and actual results during implementation, without claiming infrastructure exists from this plan alone.
