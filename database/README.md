# Foodly database guide

[Application setup](../README.md) · [Staging checks](STAGING_VALIDATION.md) · [JPA models](../backend/src/main/java/com/example/demo/model)

Use an empty PostgreSQL database for a new installation. The API runs [Flyway migrations](../backend/src/main/resources/db/migration) by default. Hibernate then validates the mapped schema. The H2 test configuration uses create-drop and disables Flyway, so passing Java tests cannot establish migration compatibility.

## Relationships

```mermaid
erDiagram
  users ||--o| restaurants : owns
  restaurants ||--o{ menu_items : lists
  users ||--o{ cart : selects
  menu_items ||--o{ cart : appears_in
  users ||--o{ orders : places
  restaurants ||--o{ orders : receives
  orders ||--o{ order_items : contains
  menu_items ||--o{ order_items : identifies
  users ||--o{ wishlist : saves
  users ||--o{ reviews : writes
  orders o|--o{ reviews : supports
  menu_items ||--o{ reviews : receives
  orders o|--o{ chat_messages : groups
  restaurants o|--o{ offers : scopes
```

The diagram shows the main relationships. See the SQL for additional foreign keys and deletion rules.

| Table | Meaning and constraints |
| --- | --- |
| users | Shared account store. Unique username and email, constrained role, optional password for provider accounts, provider identity and blocked flag. |
| restaurants | Required owner, unique per owner after V3. Slug supports readable URLs. An active flag can change independently of the row. |
| menu_items | Restaurant, price, category, dietary label, availability and optional count. A nonnegative count alone does not prevent simultaneous purchases. |
| cart | One row per customer and menu item pair. Quantity must be positive. |
| orders | Customer, restaurant, status, creation time and total. Stores no customer delivery address or settlement details. |
| order_items | Order and menu reference with name, price and quantity snapshots. Menu price changes leave the saved line price intact. |
| reviews | Customer, order, restaurant, dish, score from 1 to 5, text and flag. Order deletion can null the order reference. |
| wishlist | Restaurant or dish targets. Separate partial unique indexes apply to the two types. |
| offers | Code, display fields, validity, activation and optional restaurant scope. A missing restaurant reference can denote a general offer. |
| chat_messages | Participant IDs, order reference, sender side, message, time and read state. Also stores owner status notifications. |

## Migration history

| Version | Purpose |
| --- | --- |
| [V1](../backend/src/main/resources/db/migration/V1__baseline_schema.sql) | Initial tables, constraints and indexes, including restaurant and availability lookups |
| [V2](../backend/src/main/resources/db/migration/V2__oauth_existing_schema_compatibility.sql) | Allows passwordless provider accounts and adds missing identity fields on older schemas |
| [V3](../backend/src/main/resources/db/migration/V3__database_integrity_hardening.sql) | Checks amounts and stock, enforces owner uniqueness, removes duplicate wishlist entries, adds partial indexes and restricts menu deletion for order lines and reviews |
| [V4](../backend/src/main/resources/db/migration/V4__restaurant_slug_backfill.sql) | Fills empty slugs, trims separators, suffixes duplicates and indexes non-null slugs |
| [V5](../backend/src/main/resources/db/migration/V5__order_item_quantity_check.sql) | Adds a positive order-line quantity check where needed |

Baseline-on-migrate defaults to true. A populated schema without Flyway history can be baselined at version 1, skipping the initial SQL. Inspect its structure and rehearse on a copy first. V3 deletes duplicates. Some foreign keys cascade deletions, others restrict or set references to null. Back up before migration or administrative deletion. Preserve applied migration files and add a new version for changes.

## Other scripts

- [migration.sql](migration.sql) is a separate Compose entrypoint bootstrap for an empty PostgreSQL volume. Avoid layering it onto the fresh Flyway procedure.
- [neon-setup.sql](neon-setup.sql) contains provider setup SQL. Review its statements for the target environment.
- [init-dev.sql](init-dev.sql) contains old fixtures, placeholder password hashes and expired 2024 offers. [add-unread-messages.sql](add-unread-messages.sql) alters the schema and marks existing messages read. Neither is a routine startup step.
- [validate-staging.sh](validate-staging.sh) runs the [current checks](preflight-current-integrity-checks.sql). The [V3 wrapper](validate-staging-v3.sh) and [V3 SQL](preflight-v3-integrity-checks.sql) are historical. Use the current pair for V5.
