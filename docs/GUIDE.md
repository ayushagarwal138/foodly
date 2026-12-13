# Foodly technical guide

[Local installation](../README.md) · [HTTP reference](API.md) · [Schema](../database/README.md) · [Test procedure](../database/STAGING_VALIDATION.md)

Foodly models the handoff from a customer's menu selection to a restaurant's fulfilment decision. An order belongs to one restaurant and one customer. Those two identities determine who can participate in its support conversation. An administrator has separate management endpoints.

## Architecture

```mermaid
flowchart LR
  U[Customer] --> R[React SPA]
  O[Restaurant owner] --> R
  A[Administrator] --> R
  R -->|JSON over HTTP with cookie| F[Spring Boot filters]
  F --> C[Controllers]
  C --> J[Spring Data JPA]
  J --> P[(PostgreSQL)]
  M[Flyway at startup] --> P
```

One Java application serves the API. The [entry point](../backend/src/main/java/com/example/demo/DemoApplication.java) starts Spring. Flyway applies versioned SQL and Hibernate validates mapped entities. Most business decisions are in [controllers](../backend/src/main/java/com/example/demo/controller), with [repositories](../backend/src/main/java/com/example/demo/repository) for persistence. The [service package](../backend/src/main/java/com/example/demo/service) focuses on identity and tokens. There is no separate order worker or event broker.

[App.js](../frontend/src/App.js) selects a dashboard using React Router. [AuthContext](../frontend/src/features/auth/AuthContext.js) loads the current identity before rendering protected screens. The customer subtree also has a cart provider. [api.js](../frontend/src/config/api.js) defines endpoint builders, JSON handling, credentials and request IDs. The [version filter](../backend/src/main/java/com/example/demo/web/ApiVersionForwardFilter.java) forwards versioned paths internally. Test both the browser path and direct controller path when changing filters.

## Screen map

Start at `/signup`, `/customer/login`, `/restaurant/login` or `/admin/login`. The root redirects to customer login. Each dashboard below has an index view and the listed child paths.

| Dashboard | Child paths | Main purpose |
| --- | --- | --- |
| [Customer](../frontend/src/components/customer/CustomerDashboard.js) | `restaurants`, `restaurant/:slug`, `favorites`, `wishlist`, `offers` | Browse, save restaurants or dishes and inspect promotions |
| Customer | `cart`, `orders`, `track`, `history`, `reviews`, `support`, `spending` | Checkout, track progress, discuss and review purchases |
| Customer | `account`, `settings` | Edit profile or try local preferences |
| [Restaurant](../frontend/src/components/restaurant/RestaurantLayout.js) | `menu`, `orders`, `reviews`, `profile`, `support`, `analytics` | Maintain listings, process orders and view aggregates |
| [Admin](../frontend/src/components/admin/AdminLayout.js) | `users`, `restaurants`, `orders`, `reviews`, `offers`, `analytics`, `settings` | Manage records and inspect platform summaries |

## Identity and access

1. Public signup validates username, email, password and role. The controller rejects admin signup, hashes local passwords with BCrypt and creates an active restaurant with an owner and a generated slug for restaurant signup.
2. Local login accepts username or email in the username field. The controller checks the selected role, blocked status and password. A successful response sets an HttpOnly cookie containing an HS256 JWT.
3. [JwtRequestFilter](../backend/src/main/java/com/example/demo/config/JwtRequestFilter.java) prefers a Bearer header, otherwise reads the cookie. It loads the account and authorities from the database. The client caches display and routing fields in local storage. The server uses the authenticated principal for ownership checks.
4. Logout expires the cookie. There is no token revocation list. The default token lifetime is 86,400,000 milliseconds. Blocking a user affects later user lookups.
5. [SecurityConfig](../backend/src/main/java/com/example/demo/config/SecurityConfig.java) defines path rules, credentialed CORS, method security and optional Google login. Several discovery reads are public even though the SPA places browsing inside the customer dashboard. Public restaurant list, ID and slug responses omit the owner account. The authenticated by-owner route supplies the owner profile.

**Admin demonstration.** Use a disposable database. Register a dedicated local customer, sign out, then as the database owner run the following only for that newly created account. Substitute its exact username and email. Expect one returned row. Sign in through the admin page. Remove the disposable database from use after the demo.

```sql
UPDATE users SET role = 'ADMIN'
WHERE username = 'demo_admin' AND email = 'demo_admin@example.test'
  AND role = 'CUSTOMER'
RETURNING id, username, role;
```

The alternative Java seed path is disabled by default. It requires `APP_SEED_ENABLED=true`, `APP_SEED_ADMIN_PASSWORD` and `APP_SEED_RESTAURANT_PASSWORD`. [DataSeeder](../backend/src/main/java/com/example/demo/config/DataSeeder.java) attempts to add admin and restaurant users, sample restaurants, dishes and a wishlist entry. Its second sample restaurant lacks the owner required by V1. Repeated wishlist inserts can conflict with V3. Leave seeding disabled for the walkthrough. [DataInitializer](../backend/src/main/java/com/example/demo/config/DataInitializer.java) uses the same flag for sample offers.

## Order lifecycle

```mermaid
sequenceDiagram
  participant C as Customer
  participant B as API
  participant D as PostgreSQL
  participant R as Restaurant
  C->>B: PUT cart with item IDs and quantities
  B->>D: Replace customer cart
  C->>B: POST orders with selected lines
  B->>D: Read menus, update tracked stock, save order and lines
  B-->>C: New order with saved total
  C->>B: DELETE cart
  R->>B: PUT order status
  B->>D: Save status and unread message on change
  C->>B: Poll orders and notifications
  B-->>C: Current status and unread context
```

[CartController](../backend/src/main/java/com/example/demo/controller/CartController.java) replaces the user's rows in a transaction. The cart reserves no inventory. [OrderController](../backend/src/main/java/com/example/demo/controller/OrderController.java) takes the posted lines, checks customer identity, positive quantities, item existence, availability and a common restaurant. For an item with `showQuantity=true` and a non-null count, it checks and subtracts stock. It snapshots name and price in each order line and sums database price times quantity. A runtime validation failure rolls back that order transaction. Clearing the cart is a separate client call.

| Example with two ₹120 dishes | Amount |
| --- | ---: |
| Stored order total | ₹240 |
| Cart display including the ₹5 fee | ₹245 |
| Cart display after the local 10% discount and fee | ₹221 |

[CartPage](../frontend/src/components/customer/CartPage.js) accepts any nonblank coupon locally, caps the discount at ₹50 and sends address and payment fields. Order placement ignores those fields, discounts and fees. Coupon validation exists separately. There is no payment capture, delivery address persistence on the order, refund settlement or automatic restocking on cancellation.

The API accepts `New`, `Accepted`, `Preparing`, `Out for Delivery`, `Delivered`, `Cancelled` and `Refunded`. It checks membership in this list without enforcing a transition graph. A changed owner status writes an unread restaurant message in the same transaction. Admin cancellation and refund set status directly.

## Communication, reviews and reporting

- [Tracking](../frontend/src/components/customer/OrderTrackingPage.js) uses five-second order and three-second chat timers. [History](../frontend/src/components/customer/OrderHistoryPage.js) refreshes every 30 seconds. Browser scheduling and request time affect visibility. There is no WebSocket or map-based tracking.
- [Support](../backend/src/main/java/com/example/demo/controller/SupportController.java) derives sender and participants from the order and account. Delivered and cancelled orders retain history but reject new chat messages. Refunded is outside that check. A recipient may mark one message or incoming messages for a specific order as read.
- [Reviews](../backend/src/main/java/com/example/demo/controller/ReviewController.java) check purchase ownership, item membership, restaurant, rating from 1 to 5 and a prior review for the order item. Delivery is not a prerequisite in this controller.
- Restaurant analytics sums order totals across statuses. [Customer spending](../frontend/src/components/customer/CustomerSpending.js) distinguishes all orders from delivered spend. [Platform analytics](../frontend/src/components/admin/PlatformAnalytics.js) filters delivered orders for revenue. Reconcile definitions before comparing totals.
- Restaurant list and ID responses use sample values of 4.5 for rating, 10 for review count and 30 for ETA. The customer offers page can fall back to expired sample offers on a failed request. Admin header notifications are simulated. Admin settings and customer preferences lack durable backend storage. The customer deletion prompt is a demo.

## Configuration and operations

See [application.properties](../backend/src/main/resources/application.properties) for all defaults. Use the [local command](../README.md) for password-only startup.

| Setting | Behaviour |
| --- | --- |
| `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` | JDBC connection. The corresponding `SPRING_DATASOURCE_*` variables are also supported. Use one set consistently. |
| `SERVER_PORT`, `CORS_ALLOWED_ORIGINS` | API defaults to 8080. Supply exact comma-separated frontend origins including scheme and port. Wildcard origins are rejected. |
| `JWT_SECRET`, `JWT_EXPIRATION`, `JWT_COOKIE_NAME` | Signing key, lifetime in ms and cookie name, defaulting to `FOODLY_ACCESS_TOKEN` for the name. |
| `JWT_COOKIE_SECURE`, `JWT_COOKIE_SAME_SITE` | Main configuration defaults to true and None. Use HTTPS outside local development. |
| `REACT_APP_API_BASE_URL` | Compiled into the SPA. Development defaults to localhost port 8080. A build without a base URL uses relative URLs. |
| `GOOGLE_OAUTH_ENABLED`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `OAUTH2_AUTHORIZED_REDIRECT_URI` | To try Google login remove the local exclusion, enable the feature, supply provider credentials and set the final SPA URL ending in `/auth/callback`. The provider returns to the API at `/login/oauth2/code/google`. The SPA callback redirects to customer. |
| `RATE_LIMIT_ENABLED`, `RATE_LIMIT_WINDOW_SECONDS`, `RATE_LIMIT_AUTH_LIMIT`, `RATE_LIMIT_MUTATION_LIMIT` | In-memory counters for selected writes, configured for 60 seconds, 10 auth and 120 other requests per client and path. Coverage depends on filter order and dispatch. |
| `APP_LOG_LEVEL`, `SECURITY_LOG_LEVEL` | Defaults are INFO and WARN respectively. Use request IDs for correlation and avoid logging credentials. |

### Deployment boundaries

[Compose](../docker-compose.yml) defines PostgreSQL 15, a Java container and an Nginx-served SPA. It mounts a separate bootstrap SQL file and publishes the frontend on port 80. Its optional proxy also binds port 80 and references absent root nginx files. The backend service does not pass the local OAuth exclusion or cookie overrides. Service startup order alone gives no database readiness guarantee. Review those settings before attempting Compose.

[Netlify](../frontend/netlify.toml) specifies a Render API URL and a content security policy with that hostname. Update both together and rebuild if hosting changes. A static page response does not establish API health. No tracked GitHub Actions workflow or Render blueprint configures deployment.

Before exposing real data, review cookie-based CSRF protection (currently disabled), public actuator and API documentation paths, Google account linking, trusted proxy handling and cross-role access tests. Add concurrency control, retry deduplication, precise currency arithmetic and a durable order transition policy. No throughput, availability or production security certification is implied.

### Diagnosis

| Symptom | First check |
| --- | --- |
| Empty Google client ID despite disabled login | Use the README exclusion for local password login. Main properties still declare a client registration. |
| Health works but the catalogue fails | Check Flyway history, database credentials and authenticated `/health/db`. Plain `/health` returns a static response. |
| Login succeeds and the dashboard redirects | Inspect the cookie and the next `/api/v1/auth/me` response. Keep localhost spelling consistent, check exact origin and cookie flags. |
| Order appears after a checkout error | Check order history before retrying. The cart deletion may have failed after order commit. |
| API changed but browser calls an old host | Rebuild with the API base and check hosting redirects and CSP. |
| Missing orders or unexpected totals | Compare customer ID, owner ID, restaurant ID, order status filters and the stored subtotal. |

For acceptance testing, follow [the validation checklist](../database/STAGING_VALIDATION.md).
