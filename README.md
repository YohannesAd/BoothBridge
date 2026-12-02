# BoothBridge

An Android-first mobile application for organizing connections and career opportunities collected at career fairs and conferences, inspired by attending AfroTech 2026. iOS support is planned later.

BoothBridge will let attendees organize companies by event, capture notes, review scanned URLs, save useful links, and explicitly open them when ready. Contacts, application tracking, and follow-up features are future work.

## Current status

**Documentation only.** No application code, dependency manifests, automated tests, CI workflows, Docker Compose configuration, or deployment exist. All described behavior is planned; verified setup and run commands will be added during implementation.

## Initial MVP

- Secure sign-in through an established OIDC provider; provider selection remains open.
- Create and list private events; add event-specific companies and plain-text company notes.
- Manually enter or scan a QR URL, review the complete destination, and save a labeled link to a company.
- Review and explicitly reopen saved HTTPS links. Scanning, saving, and opening never imply booth check-in or a job application.
- Enforce per-user ownership in the backend, including all nested references.

Contacts, application tracking, booth check-in tracking, reminders/follow-up tasks, analytics, offline support, sharing, and AI are deferred. Their retained design is labeled as future scope in the documents.

## Planned technology

| Area | Direction |
| --- | --- |
| Mobile | Flutter + Dart; Android first, iOS later |
| Backend | C# + ASP.NET Core Web API; one modular monolith |
| Persistence | One MariaDB database with InnoDB; Entity Framework Core and a compatible MariaDB provider; EF Core migrations |
| API | HTTPS REST + JSON; explicit DTOs and owner-scoped operations |
| Identity | OIDC Authorization Code with PKCE through the system browser; established provider undecided |
| Verification | Flutter unit/widget and integration tests; xUnit backend unit/integration tests against real MariaDB |
| Local development | Free development tools, local Android emulator/device testing, planned Docker Compose for MariaDB |
| Automation | GitHub Actions planned; no workflows configured |

No SDK, database, or package versions are selected by this migration. Verify support, licensing, and compatibility together during implementation, especially the [.NET/EF Core/MariaDB provider combination](https://learn.microsoft.com/en-us/ef/core/providers/). Do not assume the newest releases work together. Use free tooling initially; justify any paid service before adopting it. [iOS builds require macOS and Xcode access](https://docs.flutter.dev/deployment/ios).

## Documentation

- [Product requirements, acceptance criteria, and roadmap](docs/product-requirements.md)
- [Architecture and proposed repository structure](docs/architecture.md)
- [Database design and conceptual ERD](docs/database-design.md)
- [REST API contracts: MVP and future scope](docs/api-contracts.md)
- [Testing strategy](docs/testing-strategy.md)
- [Security design](docs/security.md)
- [ADR 0001: Modular monolith (partially superseded)](docs/decisions/0001-modular-monolith.md)
- [ADR 0002: MariaDB selection (partially superseded)](docs/decisions/0002-mariadb-selection.md)
- [ADR 0003: Flutter and ASP.NET Core migration](docs/decisions/0003-flutter-dotnet-architecture.md)
- [Contributor and agent conventions](AGENTS.md)

## Roadmap

1. Finalize architecture and the development environment, including compatible versions and local HTTPS/device connectivity.
2. Build a minimal Flutter → ASP.NET Core → MariaDB vertical slice locally; keep any pre-authentication experiment isolated from real data and deployment.
3. Implement secure authentication and prove per-user ownership before expanding business workflows.
4. Implement event, company, company-note, and saved-link workflows with manual URL entry first.
5. Implement QR scanning and destination review on real Android devices.
6. Complete automated testing, CI, deployment, and Google Play release preparation. Add relevant tests with each earlier slice.

The next step is environment and compatibility validation, followed by the smallest local vertical slice. See the [milestone acceptance criteria](docs/product-requirements.md#roadmap-and-milestone-acceptance). No application scaffolding is included in this documentation migration.
