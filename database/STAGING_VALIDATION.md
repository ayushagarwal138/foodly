# PostgreSQL validation and application checks

[Database guide](README.md) · [HTTP walkthrough](../docs/API.md)

## Prepare a disposable environment

Use an isolated PostgreSQL database and test identities. For an upgrade, restore a sanitised backup onto a separate host and record the existing Flyway versions before startup. Verify the target host and database. Keep a recoverable backup of the original data.

Start the backend using the [setup instructions](../README.md) with the test connection and the appropriate frontend origin. Retain secure cookies for HTTPS. Confirm that migration and Hibernate validation complete. For an empty database expect V1 through V5. A pre-existing baseline may have a baseline marker for V1.

## Check the data

From the repository root, use a PostgreSQL connection URI for psql, without the JDBC prefix. Supply credentials through your local PostgreSQL client configuration.

```sh
export STAGING_DATABASE_URL='postgresql://YOUR_DB_USER@localhost:5432/foodly_local'
psql "$STAGING_DATABASE_URL" -c 'SELECT current_database(), current_user'
./database/validate-staging.sh
```

The wrapper checks for Flyway history, users, restaurants, menu items, orders, order items, wishlist and reviews. The SQL checks successful versions 3–5, duplicate owners, missing or duplicate slugs, duplicate wishlist entries and selected invalid prices, quantities and totals. Expect zero for every issue count and a successful exit. The temporary results table uses ON COMMIT DROP, so the file must run in a single transaction.

A pass covers only these queries. Check cart, offers, support, ownership and UI behaviour separately. On failure inspect the issue names and affected IDs, correct the data or introduce a reviewed migration, then rerun on a fresh rehearsal copy.

## Acceptance checklist

| Exercise | Expected observation |
| --- | --- |
| Sign up a restaurant and a customer in separate sessions | A slug is assigned and each session returns its own identity |
| Add an available item with stock 5 at ₹120 | Customer menu shows the item |
| Add two to cart, then place the order | Cart alone leaves stock at 5. Successful order returns New and ₹240. Stock becomes 3. Clear the cart separately. |
| Request four more or mix restaurants in one order | Rejection without a new order or partial stock change |
| Attempt access as an unrelated customer or owner using test records | No other party's private order or chat is returned |
| Change status to Accepted | Customer receives an unread status notification. Marking it read removes it from unread results. |
| Exchange messages and then set Delivered | History remains available. New messages receive 409. |
| Submit one review, then try a duplicate or a dish outside the order | Only the eligible first review is saved |
| Attempt to remove the referenced menu item | Deletion is blocked |
| Inspect the demo admin dashboard | Compare listed orders and delivered revenue with stored data |

Run `mvn clean package` in backend and `npm ci` followed by `npm run build` in frontend. Record warnings, failing requests, migration versions and the revision tested. Exercise simultaneous last-item orders and duplicate checkout retries separately before relying on inventory guarantees. Do not infer production readiness from this checklist.
