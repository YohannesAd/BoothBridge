# Architecture

Status: proposed design; this repository contains documentation only. [ADR 0003](decisions/0003-flutter-dotnet-architecture.md) replaces the earlier web/Java technology choices while retaining the modular monolith and relational ownership model from [ADR 0001](decisions/0001-modular-monolith.md) and [ADR 0002](decisions/0002-mariadb-selection.md).

## System boundary

Use one Flutter mobile client, one C#/ASP.NET Core Web API modular monolith, and one MariaDB database with InnoDB. Android is the first release target, with Google Play publication planned; iOS follows later. No separate web frontend or backend-for-frontend is required.

```mermaid
flowchart TD
    Mobile[Flutter / Dart: screens, local QR decoding, API client]
    Browser[System browser: OIDC authentication]
    Identity[Established OIDC provider: selection pending]
    API[ASP.NET Core Web API: authentication, thin controllers, DTO validation]
    Modules[Feature application services and business rules]
    Data[EF Core with compatible MariaDB provider]
    DB[(One MariaDB / InnoDB database)]
    Migrations[EF Core migrations]
    Destination[External destination in browser]

    Mobile -->|Authorization Code + PKCE| Browser
    Browser <-->|Sign-in| Identity
    Browser -->|Registered callback| Mobile
    Mobile <-->|Code exchange / refresh over HTTPS| Identity
    Mobile -->|HTTPS JSON /api/v1; bearer access token| API
    API --> Modules
    Modules --> Data
    Data --> DB
    Migrations --> DB
    Mobile -->|Explicit Open destination action| Destination
```

The API validates provider-issued access tokens and authorizes every operation. The mobile app never connects directly to MariaDB. OIDC callbacks return to the registered app, rather than backend web-login routes. Provider selection must support native public clients and access tokens intended for this API; see [security](security.md).

## Responsibilities and module boundaries

| Feature | Scope | Owns |
| --- | --- | --- |
| Identity | MVP | Validated issuer/subject to local account mapping and authenticated principal |
| Events | MVP | Event metadata and ownership checks used by child features |
| Companies | MVP | Event-specific company entries; explicit booth check-in is future scope |
| Links | MVP | Labeled URL validation/storage; optional same-company opportunity reference is future scope |
| Notes | MVP: company notes | Plain-text notes; event-only notes are future scope |
| Contacts | Future | Event-level and company-associated contacts |
| Opportunities | Future | Opportunity details and independent application state |
| Follow-ups | Future | Event/company tasks, due times, completion and reopening; notification delivery is separate future work |

Organize the backend by feature inside a single application project initially. Use namespaces/directories and narrow application interfaces for cross-feature calls. Keep persistence details inside each feature; do not access another feature's entities or queries directly. Child features depend on Events for ownership and Companies for parent validation; later opportunity references must also be checked within the same company/event. Identity does not depend on business features. Avoid cycles and catch-all shared business services.

Start with one DbContext, feature-owned entity configurations, and one migration history. EF Core already provides change tracking and transaction support; do not add generic repository/unit-of-work wrappers or a project/interface for every layer. Add abstractions only when they clarify a real boundary. Do not introduce microservices, Redis, Kafka, Kubernetes, event buses, or distributed transactions.

## Request and data flow

1. ASP.NET Core authentication middleware validates the API access token; authorization requires an authenticated user and the configured API permission.
2. A thin controller binds explicit request DTOs and validates structure. It delegates to a feature application service.
3. The service resolves the local account from validated identity claims, verifies event ownership and all referenced-record scopes, applies business rules, and defines the transaction boundary.
4. EF Core persists entities with database constraints and an application-managed numeric concurrency token. Map responses to DTOs; never serialize persistence entities.
5. Central exception handling and authentication/authorization handlers return the documented problem envelope. Flutter maps pending, success, validation, authentication, and concurrency outcomes to actionable screen states.

Flutter feature screens/widgets own presentation and transient drafts. Feature API clients and DTO mapping keep transport details out of widgets. Use a small shared HTTP client for the configured API origin, attaching access tokens only there, with token refresh coordinated by an established authentication library. Never forward API credentials to saved destinations. State management, QR, OIDC, secure storage, and URL-launch plugins remain implementation choices, evaluated for maintenance, licensing, platform support, and need.

Client validation improves feedback; backend validation and authorization remain authoritative. Share URL-policy fixture cases between Dart and C# to catch parser differences. Use `Cache-Control: no-store` for authenticated API responses. Keep event records and unsaved drafts in memory initially; offline storage/synchronization is deferred. Secure token storage is a separate requirement, not an offline data feature.

## Proposed repository organization

These paths are a plan; do not create application folders or configuration during this migration.

```text
boothbridge/
├── mobile/                 # Flutter application and unit/widget/integration tests
├── backend/                # ASP.NET Core API, feature modules, EF Core migrations, unit tests
├── tests/                  # Backend integration tests
├── docs/                   # Requirements, contracts, and ADRs
├── .github/workflows/      # GitHub Actions, planned
└── compose.yaml            # Local MariaDB, planned
```

Within `mobile/`, use `lib/features/<feature>/` for screens, application state, and API mapping as needed. Within the API project under `backend/`, use `Features/<Feature>/` for controllers/DTOs, application rules, and persistence configuration, plus a migrations directory. Reuse small technical security/error utilities. A small feature may need only a controller/DTO, service, and entity configuration; avoid empty layers and speculative projects.

## Persistence and transactions

- Use one relational schema with feature-owned tables and explicit foreign keys. The retained full model in [database design](database-design.md) labels future entities; do not scaffold them for the MVP.
- A write transaction includes ownership-sensitive reads, reference validation, and persistence. Links always belong to a company in the same owned event; later opportunity associations must match both company and event.
- EF Core migrations are the schema authority. Review generated SQL for the chosen MariaDB provider; do not mix Flyway with EF migrations or use `EnsureCreated` for managed environments. No applied migrations exist to convert.
- Configure the numeric version as an EF Core concurrency token and advance it on each successful change. Conditional updates/deletes enforce ETags atomically; see [API contracts](api-contracts.md). Use restrictive deletion while dependents exist.
- Transactions never span OIDC calls, camera interaction, external navigation, or arbitrary URL requests. The backend does not fetch saved destinations.

## Development and operations

Use free development tools and local Android emulator/device testing first. Plan Docker Compose for MariaDB with an isolated local volume and environment-provided credentials. Verify container-runtime licensing for the intended use; a paid managed database or hosted authentication plan is not required by this design. Choose a provider after checking local development options, native-client support, and production costs. Justify any paid service before adoption.

Before implementation, verify a supported combination of Flutter/Dart, Android tooling, .NET/ASP.NET Core, EF Core, a MariaDB provider, and MariaDB server versions. Providers have their own compatibility requirements; consult [Microsoft's provider guidance](https://learn.microsoft.com/en-us/ef/core/providers/) and the selected provider's documentation. Pin verified versions and record working commands after validation. Local HTTPS must work from the Android emulator/device with trusted development certificates; never disable TLS validation or ship cleartext development settings. [iOS builds need macOS and Xcode](https://docs.flutter.dev/deployment/ios); plan suitable simulator/device access before that phase.

Use one API deployment initially. There is no backend browser-session store in this design. GitHub Actions, hosting, deployment, migrations during release, backups/restores, observability, and Google Play signing/release configuration remain planned work. Start logs with correlation IDs, outcomes, and timings, excluding record contents, credentials, and full URLs.

## Tradeoffs and unresolved choices

- A modular monolith and one database simplify transactions and operations; changes still share a runtime/schema. Extract services only for measured needs.
- Flutter supports the Android-first camera and app-distribution workflow with a shared path toward iOS. Native plugin behavior, platform permissions, signing, and store releases still require platform-specific work; a web release is outside current scope.
- ASP.NET Core keeps business rules in one API. A separate Dart/C# contract adds DTO/version compatibility work; preserve the REST design and test both clients and server against it.
- EF Core reduces ORM/migration tooling overlap, but MariaDB provider support constrains version choices. Verify SQL translation, mappings, constraints, and concurrency against real MariaDB before accepting the baseline.
- Event-specific companies preserve privacy and avoid catalog reconciliation at the cost of repeated details. Future application state remains per opportunity, independent of booth check-in.
- Identity provider, token format/refresh/revocation settings, native callback registration, plugin choices, exact versions, hosting, performance budgets, and public-launch data lifecycle policies remain open. Follow the [roadmap](product-requirements.md#roadmap-and-milestone-acceptance).
