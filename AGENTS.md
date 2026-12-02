# Repository working agreements

These instructions apply to the entire repository and to human contributors and coding agents. Follow explicit task scope; a documentation request does not authorize application scaffolding, dependency installation, or Git publication.

## Current foundation

- This repository contains design documentation only. Treat documented application behavior and testing as planned until implementation and evidence exist.
- Preserve existing work and inspect `git status`, the active branch, and relevant files before editing. Do not discard unrelated changes.
- Keep documentation concise and consistent. Update affected requirements, API contracts, security guidance, and ADRs when changing a design.
- Never include real attendee or recruiter information, credentials, tokens, or private QR URLs. Use synthetic fixtures and reserved example domains.

## Architecture and implementation

- Use a modular monolith with feature-based organization; follow [architecture.md](docs/architecture.md).
- Keep Flutter screens and ASP.NET Core controllers thin. Separate presentation, request validation, application rules, and persistence.
- ASP.NET Core owns business rules and authorization. Flutter validation provides feedback and never replaces backend checks.
- Use explicit request/response DTOs; do not expose EF Core entities. Validate all client input server-side.
- Use established OIDC Authorization Code with PKCE through the system browser. Keep provider selection open until implementation; never embed a client secret in the mobile app. Follow [security.md](docs/security.md) for token storage and validation.
- Enforce event ownership on every scoped read and write, including nested references. IDs are not authorization.
- Keep booth check-in independent from application status. Scanning, saving, and opening a URL must not imply either status.
- Use EF Core migrations for schema changes; do not use `EnsureCreated` as a managed schema strategy. Preserve applied migration history and add a forward migration.
- Keep one backend and one MariaDB database. Avoid microservices, Redis, Kafka, Kubernetes, generic frameworks, speculative abstractions, and AI before a demonstrated need.
- The initial MVP is sign-in, events, companies, company notes, and reviewed saved URLs with manual entry and QR capture. Contacts, applications, check-in tracking, reminders/tasks, analytics, and offline support are future work.
- Verify Flutter/Dart, .NET, EF Core, MariaDB provider/server, and plugin compatibility during implementation; do not guess versions. Start with free tools and local Android testing; justify paid services. iOS work requires appropriate macOS/Xcode access.
- Introduce application paths, build commands, and ignore rules only during authorized implementation; do not commit mobile signing material, token stores, or generated outputs.
- Record significant decisions in `docs/decisions/NNNN-short-title.md`: context, decision, alternatives, consequences, status, and date. Supersede an ADR explicitly when reversing it.

## Git and GitHub conventions

- Use focused branches: `docs/<topic>`, `feat/<topic>`, `fix/<topic>`, `test/<topic>`, or `chore/<topic>`.
- This documentation migration uses `docs/flutter-dotnet-architecture`. Do not create commits, pushes, merges, or pull requests for this task.
- For future implementation work, identify the configured default branch before branching. Do not assume its name or change repository settings.
- When commits are requested, use short imperative Conventional Commit subjects, for example `docs: define QR link workflow` or `feat(links): save a company link`.
- Do not commit generated output, dependency caches, local environment files, or secrets. Commit lockfiles and build wrappers when introduced.
- Use the pull request template. Explain the problem, resulting behavior, scope, verification actually performed, and relevant risks or ADRs. Reference an issue when one exists.
- Require relevant checks and reviewer approval before merge as a proposed team policy; branch protection is not configured by this document. Prefer squash merges for focused PRs unless the team chooses otherwise.
- Never force-push, rewrite shared history, or perform destructive Git operations without explicit authorization. Do not publish changes merely because editing was authorized.

## Verification and reporting

- Discover commands from actual manifests and build files once they exist. Do not invent run commands, green checks, coverage figures, or deployment status.
- For documentation-only work, verify relative links, terminology, endpoint/schema consistency, examples, whitespace, and the diff. Do not install tooling just to check prose.
- For implementation work, run the relevant existing lint, type, unit, integration, and E2E checks; follow [testing-strategy.md](docs/testing-strategy.md). Explain checks that could not run and why.
- Test business rules and failure paths, especially cross-user access and unsafe URLs. Keep test data synthetic and tests deterministic.
- Keep security controls intact; do not bypass bearer-token validation, ownership checks, or native OIDC state/nonce/PKCE checks to make a test pass. If cookie-authenticated browser endpoints are introduced later, design their CSRF protection explicitly.
- Before handoff, review the diff and report changes, validation results, limitations, and open decisions. Stop at the requested review boundary.
