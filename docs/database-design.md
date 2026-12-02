# Database design

Status: proposed logical design, not an existing schema or migration. Use one MariaDB/InnoDB database through EF Core and a compatible MariaDB provider. Verify supported server/provider/EF Core/.NET versions together during implementation; no version is pinned here. [ADR 0003](decisions/0003-flutter-dotnet-architecture.md) updates the tooling and version baseline from [ADR 0002](decisions/0002-mariadb-selection.md).

## MVP and future scope

The initial schema needs accounts, events, event-specific companies, saved links, and company notes. Contacts, opportunities/application state, booth check-in fields, event-only notes, and follow-up tasks below are retained future design, not requirements for the first migration. Add their tables, fields, indexes, and foreign keys only with the corresponding feature through forward migrations. In the MVP, `note.company_id` is required; `saved_link.opportunity_id` and its foreign key are deferred. The API may represent the future opportunity reference as null without storing a column.

## Ownership and modeling rules

- An account owns many events. Every business record belongs to exactly one event, directly or through its company; authorization always resolves to the event owner.
- `event_company` represents an attendee's company entry at a particular event. There is no global company catalog or sharing in the MVP. Identical company names across events or within an event are allowed.
- A company has many saved links, contacts, opportunities, notes, and tasks. Contacts, notes, and tasks may instead belong directly to the event without a company.
- Each future opportunity is one privately tracked posting/application attempt with its own application status. No separate application table is proposed for that feature. A future company booth check-in is a different field with different meaning.
- A saved link always belongs to a company and may additionally refer to one opportunity at that company. Company-wide links can be used for several opportunities without creating a join table.
- Notes and tasks attach to an event or company, not directly to a contact or opportunity in this version. Direct associations can be added if validated by usage.

## Conceptual ERD

```mermaid
erDiagram
    APP_USER ||--o{ EVENT : owns
    EVENT ||--o{ EVENT_COMPANY : contains
    EVENT_COMPANY ||--o{ SAVED_LINK : has
    EVENT_COMPANY ||--o{ OPPORTUNITY : tracks
    OPPORTUNITY o|--o{ SAVED_LINK : optionally_groups
    EVENT ||--o{ CONTACT : contains
    EVENT ||--o{ NOTE : contains
    EVENT ||--o{ FOLLOW_UP_TASK : contains
    EVENT_COMPANY o|--o{ CONTACT : optionally_groups
    EVENT_COMPANY o|--o{ NOTE : optionally_groups
    EVENT_COMPANY o|--o{ FOLLOW_UP_TASK : optionally_groups

    APP_USER {
        uuid id PK
        string oidc_issuer
        string oidc_subject
        string display_name
    }
    EVENT {
        uuid id PK
        uuid owner_id FK
        string name
        date start_date
        date end_date
        string time_zone
    }
    EVENT_COMPANY {
        uuid id PK
        uuid event_id FK
        string name
        string check_in_status
        datetime check_in_recorded_at
    }
    SAVED_LINK {
        uuid id PK
        uuid event_id FK
        uuid company_id FK
        uuid opportunity_id FK "nullable"
        string label
        string url
        string category
        string source
    }
    CONTACT {
        uuid id PK
        uuid event_id FK
        uuid company_id FK "nullable"
        string name
        string kind
    }
    OPPORTUNITY {
        uuid id PK
        uuid event_id FK
        uuid company_id FK
        string title
        string application_status
        date applied_on
    }
    NOTE {
        uuid id PK
        uuid event_id FK
        uuid company_id FK "nullable"
        text body
    }
    FOLLOW_UP_TASK {
        uuid id PK
        uuid event_id FK
        uuid company_id FK "nullable"
        string title
        string status
        datetime due_at
        datetime completed_at
    }
```

The diagram omits common audit fields and the direct event relationships for links/opportunities for readability. Those tables still carry `event_id` for enforced scope, as described below. Optional foreign keys do not permit cross-event references.

The diagram shows the full retained model, including future entities/fields. It is not a scaffold for the initial migration.

## Columns and value conventions

All tables have a server-generated UUID `id`, `created_at`, `updated_at`, and a numeric `version` starting at zero. Configure `version` as an application-managed EF Core concurrency token, increment on successful writes, and include the original version in atomic update/delete predicates. Do not rely on SQL Server `rowversion` semantics; see [EF Core concurrency guidance](https://learn.microsoft.com/en-us/ef/core/saving/concurrency). Use `CHAR(36)` with an ASCII binary collation for UUIDs initially; explicitly verify .NET Guid mapping with the chosen provider. Binary UUID storage is a possible later optimization. Use `utf8mb4` for user text, UTC `DATETIME(6)` for instants, and `DATE` for event/application calendar dates. Verify precision and .NET date/time mappings in MariaDB integration tests; set connections to UTC and store the event's IANA time zone separately.

| Table | Additional columns and constraints |
| --- | --- |
| `app_user` | `oidc_issuer VARCHAR(255)` and `oidc_subject VARCHAR(255)`, both required and compared case-sensitively; unique together. Optional `display_name VARCHAR(120)`. No password or provider token columns. |
| `event` | Required `owner_id`, `name VARCHAR(120)`, `start_date`, `end_date`, `time_zone VARCHAR(64)`; optional `location VARCHAR(160)`. End date must be on or after start date. |
| `event_company` | Required `event_id`, `name VARCHAR(120)`; optional `booth_location VARCHAR(80)`. Future check-in adds required `check_in_status VARCHAR(24)` default `NOT_CHECKED_IN` and nullable `check_in_recorded_at`. |
| `saved_link` | Required `event_id`, `company_id`, `label VARCHAR(120)`, `url VARCHAR(2048)`, `category VARCHAR(24)`, `source VARCHAR(16)`; optional `opportunity_id` is future. URL contains the validated canonical HTTPS destination. No uniqueness constraint on URL. |
| `contact` (future) | Required `event_id`, `name VARCHAR(120)`, `kind VARCHAR(24)`; optional `company_id`, `role VARCHAR(120)`, `email VARCHAR(254)`, `phone VARCHAR(40)`. Store phone as display text, not a numeric value. |
| `opportunity` (future) | Required `event_id`, `company_id`, `title VARCHAR(160)`, `application_status VARCHAR(24)` default `NOT_APPLIED`; optional `location VARCHAR(160)`, `applied_on`. Duplicate titles/postings are allowed. |
| `note` | Required `event_id`, `body TEXT` limited to 10,000 characters, and `company_id` in MVP; future event-only notes allow null `company_id`. Plain text only. |
| `follow_up_task` (future) | Required `event_id`, `title VARCHAR(160)`, `status VARCHAR(16)` default `OPEN`; optional `company_id`, `due_at`, `completed_at`. |

### Controlled values and invariants

Store enum values as strings with database check constraints, not ordinal numbers. These values are also the API values. Link category/source are MVP; check-in, application, contact kind, and task state are future. Their invariants apply when those features are introduced.

| Field | Values | Rules |
| --- | --- | --- |
| Company check-in | `NOT_CHECKED_IN`, `CHECKED_IN` | Marking checked in sets the server's current UTC `check_in_recorded_at`; repeating the same state preserves it. Undoing clears it. |
| Opportunity application | `NOT_APPLIED`, `APPLIED`, `INTERVIEWING`, `OFFER`, `ACCEPTED`, `REJECTED`, `WITHDRAWN` | Attendee may select any state to correct history. `NOT_APPLIED` requires a null `applied_on`; other states allow a user-supplied date or null. Never infer an application date from link activity. |
| Link category | `APPLICATION`, `CHECK_IN`, `CAREERS`, `OTHER` | Descriptive only; it changes no workflow status. |
| Link source | `QR`, `MANUAL` | Informational, not proof of provenance or trust. |
| Contact kind | `RECRUITER`, `NETWORKING`, `OTHER` | No account or email address is required for a contact. |
| Task status | `OPEN`, `COMPLETED` | Completing sets `completed_at` to the server's current UTC time; repeating preserves it; reopening clears it. |

Enforce nonblank required text and declared limits at the API/service layer. Use database `NOT NULL`, foreign keys, enum checks, date-order checks, and status/timestamp consistency checks as a second line of protection. URL parsing, IANA zone validation, and ownership checks remain application responsibilities.

## Reference integrity and deletion

- `event.owner_id` references `app_user.id`. Every other business table references its event. Event/owner IDs and a link/opportunity's company are immutable; moving those records requires recreation.
- Add `UNIQUE(id, event_id)` to `event_company`. Child `(company_id, event_id)` foreign keys enforce that company and event match; a null company on a contact, note, or task retains its direct event reference.
- Add `UNIQUE(id, company_id, event_id)` to `opportunity`. A saved link's optional `(opportunity_id, company_id, event_id)` foreign key enforces a same-company opportunity. Its required company foreign key still applies when opportunity is null.
- A note's company may change within the same owned event but cannot be cleared in the MVP. Future optional company references on contacts/notes/tasks may be changed or cleared within the same owned event. A future link opportunity reference may be changed or cleared within its fixed company.
- Use restrictive foreign keys: no cascading record deletion. Event/company deletion returns a dependency conflict until children are deleted or optional associations are cleared. Delete or unlink referencing links before deleting an opportunity.
- Leaf deletion is a hard delete after explicit UI confirmation. No soft deletion, automatic contact deduplication, application history, or account-wide cascade is implied. Account removal and retention policy must be designed before public launch.

## Indexes and migrations

- Index `event(owner_id, created_at, id)` for owned event lists.
- Index company/link/contact/opportunity/note/task lists by `(event_id, created_at, id)` and company-scoped lists by `(company_id, created_at, id)` where relevant. Create the composite indexes required by the scoped foreign keys explicitly.
- Add `(event_id, status, due_at, id)` for task filtering and `(event_id, application_status, created_at, id)` for opportunity filtering. Validate plans with realistic data before adding further indexes.
- Unique OIDC issuer/subject pairs identify an account; display names and email addresses do not. Do not automatically merge identities by email.
- Use [EF Core migrations](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/) as the sole schema authority. Review generated provider-specific SQL and explicitly configure constraints, indexes, delete behavior, precision, and concurrency tokens. Commit migrations and the current model snapshot; add forward migrations rather than rewriting applied migrations. Do not use `EnsureCreated` or automatic schema recreation for managed databases. There is no applied Flyway history to migrate.
- Run migrations against a blank real MariaDB instance in xUnit integration tests, then prove EF Core mappings, constraints, and transaction behavior. Add upgrade tests when a released baseline exists. Pin tests and planned local Compose to the chosen runtime release; EF Core InMemory or SQLite cannot prove MariaDB behavior. Verify pending model changes with tooling appropriate to the selected EF Core version.
- No SQL migration, sample database, backup process, or restore test exists yet. Before production, implement tested backups and recovery, separate migration/runtime privileges, and a deployment migration procedure.
