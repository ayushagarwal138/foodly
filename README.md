# Foodly

Foodly is a food ordering project with a React web app, a Spring Boot API and PostgreSQL. A customer orders from one restaurant, the owner updates the order, and both can discuss it in an order-specific chat. The app also includes an admin dashboard.

[Technical guide](docs/GUIDE.md) · [API reference](docs/API.md) · [Database guide](database/README.md) · [Validation checklist](database/STAGING_VALIDATION.md)

| Role | What you can explore |
| --- | --- |
| Customer | Browse restaurants and menus, save favourites, manage a cart, order, follow status, chat, review ordered items and view spending |
| Restaurant | Edit a profile and menu, control availability and optional stock counts, update orders, respond to messages and view analytics |
| Admin | Manage users, restaurants, orders, reviews and offers, and view platform summaries |

**Scope.** This is a demonstration of ordering and restaurant management. Screens poll the API for updates. There is no courier GPS, payment gateway or money transfer on refund. The cart can display a discount and delivery fee, but the API saves the menu subtotal. Stock checks run during checkout. Concurrent purchases of the last item remain an open issue.

## Application previews

These screenshots show an earlier demo. Some labels have changed since then. Select any image to see it at full size.

| Admin dashboard | Restaurant dashboard |
| :---: | :---: |
| [![Admin dashboard with platform statistics and quick actions](docs/screenshots/admin-dashboard.png)](docs/screenshots/admin-dashboard.png) | [![Restaurant dashboard with sales and recent orders](docs/screenshots/restaurant-dashboard.png)](docs/screenshots/restaurant-dashboard.png) |

| Customer dashboard | Cart |
| :---: | :---: |
| [![Customer dashboard with restaurant search and spending summary](docs/screenshots/customer-dashboard.png)](docs/screenshots/customer-dashboard.png) | [![Cart with item quantity, delivery address and order summary](docs/screenshots/cart.png)](docs/screenshots/cart.png) |

## Run locally

Use JDK 21, Maven, Node.js with npm, OpenSSL and a running PostgreSQL instance. The local verification used PostgreSQL 16 and Node 24. The example assumes a shell with Unix syntax, a local database role allowed to create databases, and an unused database name.

From the repository root, create the database once and start the API. Replace the two credential values with those of the database owner.

```sh
createdb -h localhost -U YOUR_DB_USER foodly_local
cd backend
export DATABASE_URL=jdbc:postgresql://localhost:5432/foodly_local
export DATABASE_USERNAME=YOUR_DB_USER
export DATABASE_PASSWORD=YOUR_DB_PASSWORD
export JWT_SECRET="$(openssl rand -base64 48)"
export CORS_ALLOWED_ORIGINS=http://localhost:3000
export JWT_COOKIE_SECURE=false JWT_COOKIE_SAME_SITE=Lax
export GOOGLE_OAUTH_ENABLED=false
export SPRING_AUTOCONFIGURE_EXCLUDE=org.springframework.boot.autoconfigure.security.oauth2.client.servlet.OAuth2ClientAutoConfiguration
mvn clean package
java -jar target/foodly-backend-1.0.0.jar
```

The exclusion lets password login work locally without a Google client ID. The cookie overrides are for local HTTP only. Generating a new signing key invalidates previous tokens. Keep credentials out of Git. Flyway initializes the empty database. Check [health](http://localhost:8080/health) and [Swagger UI](http://localhost:8080/swagger-ui.html).

In a second terminal from the repository root, run

```sh
cd frontend
npm ci
npm start
```

Open [signup](http://localhost:3000/signup). Create a restaurant account and add an available menu item. Use a separate browser profile to register a customer, find the restaurant and order. Return to the owner window to update the status. The [technical guide](docs/GUIDE.md) includes admin setup, examples, limitations and troubleshooting.

## Development

- [Backend](backend/src/main/java/com/example/demo) uses Spring Boot 3.5.3, Spring Security and Spring Data JPA. Run `mvn test` in `backend` for the H2 suite.
- [Frontend](frontend/src) uses React 18, React Router 6, Tailwind CSS and Recharts. Run `npm run build` in `frontend` for a static build.
- [Migrations](backend/src/main/resources/db/migration) define the database changes. Run the [PostgreSQL checks](database/STAGING_VALIDATION.md) separately.
- [Compose](docker-compose.yml) and [Netlify settings](frontend/netlify.toml) are configuration examples. Review their environment and port assumptions before use.

Created by Ayush Agarwal · [LinkedIn](https://www.linkedin.com/in/ayushagarwal5/) · [Portfolio](https://ayush-agarwal.vercel.app/)
