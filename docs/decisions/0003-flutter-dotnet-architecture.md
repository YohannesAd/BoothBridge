# ADR 0003: Adopt Flutter and ASP.NET Core for an Android-first application

- Status: accepted design direction; implementation pending
- Date: 2026-12-01
- Scope: mobile client, backend technology, authentication boundary, persistence tooling, and MVP scope
- Supersedes: the Next.js/Java/Spring and server-session choices in [ADR 0001](0001-modular-monolith.md); the fixed MariaDB release and JPA/Flyway tooling choices in [ADR 0002](0002-mariadb-selection.md). Their modular monolith and MariaDB/InnoDB decisions remain accepted.

## Context

BoothBridge is intended for Android publication on Google Play, with iOS support later, and as a software engineering portfolio project. Earlier documentation assumed a mobile-first Next.js website, a Java/Spring backend, and browser cookie sessions. The repository still contains documentation only, so there is no application code, deployed data, or applied migration history to migrate.

The initial product needs secure sign-in, private events, event-specific companies and notes, reviewed manual/QR URLs, and explicit reopening. Contacts, application/check-in tracking, reminders/tasks, analytics, offline support, and AI do not need to be implemented to validate that workflow.

## Decision

- Use Flutter/Dart for an Android-first mobile app; add iOS later with appropriate macOS/Xcode access.
- Use one C#/ASP.NET Core Web API modular monolith and one MariaDB/InnoDB database. Retain feature boundaries, explicit DTOs, server-side validation, per-user event ownership, and REST/JSON over HTTPS.
- Use EF Core with a compatible MariaDB provider and EF Core migrations as the sole schema authority. Select supported runtime, provider, and database versions together during implementation; no versions are pinned here.
- Use an established OIDC provider with native Authorization Code + PKCE through the system browser. Keep provider selection open. The mobile public client has no embedded client secret, uses protected OS-backed token storage, and sends API access tokens in the Authorization header. The API validates tokens and owns authorization; it does not issue its own login tokens or keep browser sessions.
- Preserve the core REST paths, relationships, scoped reference checks, restrictive deletion, concurrency semantics, and URL policy. Replace web-session/CSRF endpoints with the native OIDC flow; retain `/me`. Label expanded resource/status contracts as future scope.
- Treat scanning, saving, and opening as separate user actions; none changes check-in or application state. Do not fetch or redirect to arbitrary saved destinations on the server.
- Use free development tools and local Android testing first. Docker Compose for MariaDB and GitHub Actions are planned. No microservices, Redis, Kafka, Kubernetes, or paid service adoption is required. Justify paid services separately.

The [architecture](../architecture.md), [security](../security.md), and [roadmap](../product-requirements.md#roadmap-and-milestone-acceptance) describe the proposed structure and staged implementation. This ADR authorizes a documentation direction, not application scaffolding or publication.

## Alternatives considered

| Alternative | Assessment |
| --- | --- |
| Retain Next.js + Spring Boot | Valid web architecture, but no longer matches the selected mobile client and C# backend direction; requires a separate mobile delivery plan. |
| Flutter + Spring Boot | Meets the native-client need and preserves Java choices; does not meet the selected ASP.NET Core backend direction. |
| Separate Android/iOS clients | Offers direct platform APIs, but duplicates client work before an iOS release is needed. Flutter still requires real platform testing. |
| Flutter with direct database access or client-only backend rules | Cannot safely enforce per-user ownership from an untrusted app; retain the API security boundary. |
| Microservices or managed platform expansion | Adds operations, cost, and distributed consistency without an MVP requirement. |
| Retain Flyway alongside EF Core | Possible, but two schema authorities add coordination. With no applied migrations, EF Core migrations are the simpler default. |

## Consequences and revisit conditions

- One API/database preserves local transactions and keeps authorization in one place. Feature boundaries still need review and integration tests.
- Dart and C# add contract coordination; native plugins, callback handling, secure storage, and store signing need platform-specific verification. Native delivery also requires release/version compatibility planning.
- MariaDB remains selected, but EF Core provider support and licensing must be verified before choosing versions. SQL behavior must be tested on the chosen MariaDB release.
- Mobile tokens replace opaque web sessions. Local logout clears credentials but cannot promise immediate invalidation of every issued access token; provider revocation and lifetime behavior must be decided and tested.
- Android can be developed and tested locally with free tools. iOS requires macOS/Xcode access; store publication and hosted services may carry costs that require a separate justified decision.
- Historical ADR text remains as evidence of the earlier design, with supersession annotations. No deployed data migration is needed now. Future changes to topology, identity trust, persistence, or offline synchronization require an ADR and appropriate migration/security plans.
