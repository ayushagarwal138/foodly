# HTTP reference

[Technical guide](GUIDE.md) · [Setup](../README.md) · [Controller source](../backend/src/main/java/com/example/demo/controller)

The table below covers the 63 paths and 88 method/path pairs reported by the packaged application's `/api-docs` at commit `611c438`. It lists mappings, including handlers that deliberately refuse an action. Consult `/swagger-ui.html` locally for schema details. Map-based request bodies need the examples below.

## Calling convention

Use JSON, send cookies on authenticated requests and keep separate cookie jars for each role. The React client prefixes business routes with `/api/v1`. For example, `/api/v1/orders` forwards to `/api/orders` and `/api/v1/auth/me` forwards to `/auth/me`. Health routes are unprefixed. OpenAPI lists the controller paths.

### Reproduce an order locally

Start the API as in the README. Use fresh sample names and disposable credentials. The following shell commands store temporary cookies in a private directory. Use the returned IDs in subsequent calls.

```sh
base=http://localhost:8080/api/v1
jars=$(mktemp -d)
foodly_request() {
  curl -sS -b "$jars/$1" -c "$jars/$1" -X "$2" "$base/$3" \
    -H 'Content-Type: application/json' --data-binary "${4:-}" -w '\n%{http_code}\n'
}

foodly_request owner POST auth/signup '{"username":"chef","email":"chef@example.test","password":"local-demo-123","role":"RESTAURANT","restaurantName":"Curry Hut","restaurantAddress":"Demo Road","restaurantPhone":"1234567890","cuisineType":"Indian"}'
foodly_request buyer POST auth/signup '{"username":"reader","email":"reader@example.test","password":"local-demo-456","role":"CUSTOMER"}'
foodly_request buyer GET auth/me
```

Signup issues the cookie. Substitute the owner's returned `restaurantId` for 1, then the new menu item's `id` for 1 in the lines.

```sh
foodly_request owner POST restaurants/1/menu '{"name":"Dosa","price":120,"category":"Breakfast","veg":true,"isAvailable":true,"showQuantity":true,"quantityAvailable":5}'
foodly_request buyer GET restaurants/1/menu/customer
foodly_request buyer PUT cart '{"items":[{"menu_item_id":1,"qty":2}]}'
foodly_request buyer POST orders '{"items":[{"menu_item_id":1,"qty":2}]}'
```

Expect `status` equal to `New`, `total` equal to 240, and an item with `menuItemId` and `quantity`. The response field names differ from the input. Only after successful creation, clear the cart. Substitute the returned order ID for 1 in the order and message requests.

```sh
foodly_request buyer DELETE cart
foodly_request owner PUT orders/1/status '{"status":"Accepted"}'
foodly_request buyer GET support/messages/notifications
foodly_request buyer POST support/messages '{"orderId":1,"message":"Thanks"}'
foodly_request owner GET 'support/messages?orderId=1'
foodly_request owner PUT 'support/messages/mark-all-read?orderId=1' '{}'
foodly_request owner PUT orders/1/status '{"status":"Delivered"}'
foodly_request buyer POST reviews '{"orderId":1,"menuItemId":1,"rating":5,"text":"Good"}'
foodly_request buyer GET orders/my
foodly_request buyer POST auth/logout '{}'
foodly_request owner POST auth/logout '{}'
```

Discard the temporary cookie directory after use. For a subsequent password login use `POST auth/login` with `username`, `password` and `role`. A customer login returns ID and role. Read `auth/me` for username, email and optional restaurant ID.

## Access and payload notes

| Area | Intended use and exceptions |
| --- | --- |
| Auth | Username length 3–80, valid email and password length 8–128 on signup. Use CUSTOMER or RESTAURANT. RESTAURANT_OWNER is also recognised. ADMIN cannot register publicly. Google redirects require separate configuration. |
| Customers | Use your own ID for profile and saved items. Update username or name and email. Wishlist POST and DELETE use JSON with type RESTAURANT or DISH, name, restaurant, restaurantId and menuItemId for a dish. Favourites group restaurants and dishes. Customer creation and deletion handlers refuse direct requests. |
| Restaurants | Discovery, slug, customer menu and review reads have public rules. By-owner, full menu, order and analytics views target owners. Menu availability PATCH accepts isAvailable, quantityAvailable, showQuantity and veg. Check can-delete before removal. Existing order, review or cart references may block removal. |
| Cart and orders | Use the customer for cart, creation and my orders. The owner can list restaurant orders and change status. The generic order DELETE refuses requests. For platform listings use admin routes. Generic GET orders and GET customers require admin inside controllers while direct URL rules restrict those paths to other roles. |
| Reviews | Customer submission requires an order ID, menu item ID and integer rating from 1 through 5. Restaurant review listing has a public rule. |
| Support | History and bulk read require orderId in the query. Optional customerId and restaurantId must match the order. Notification output includes unreadCount and notifications. Only recipients can mark individual messages read. |
| Offers | Public listings include type, category, restaurant and upcoming expiry filters. Authenticated validation accepts code and optional restaurantId. Inspect valid in the response even on HTTP 200. Admin methods manage records and activation. |
| Admin | ADMIN methods list and delete records. POST or PATCH performs the named management action. Refund changes the order status. Avoid testing deletes on valuable data. |
| Health | Root and health are public liveness responses. The authenticated database check queries restaurant count. |

## Errors

The [exception advice](../backend/src/main/java/com/example/demo/exception/GlobalExceptionHandler.java) maps validation and invalid arguments to 400, denied access to 403, missing elements to 404 and unexpected exceptions to 500. Custom exceptions include 401 for missing identity and 409 for conflicts. The rate limiter can return 429. Security filters, plain-text responses and explicit controller responses can differ. Some missing records or permission failures throw generic exceptions and become 500.

Example after attempting to post a message on a delivered order, with the request identifier abbreviated

```json
{"requestId":"…","error":{"code":"CHAT_CLOSED","message":"Chat is disabled for delivered or cancelled orders.","details":[]}}
```

## Controller mappings

| Path | Methods | OpenAPI operation IDs in the same order |
| --- | --- | --- |
| `/` | GET | `health` |
| `/api/admin/orders` | GET | `getAllOrders_1` |
| `/api/admin/orders/{id}` | DELETE | `deleteOrder_1` |
| `/api/admin/orders/{id}/cancel` | POST, PATCH | `cancelOrder`, `cancelOrder_1` |
| `/api/admin/orders/{id}/refund` | POST, PATCH | `refundOrder`, `refundOrder_1` |
| `/api/admin/restaurants` | GET | `getAllRestaurants_1` |
| `/api/admin/restaurants/{id}` | DELETE | `deleteRestaurant_1` |
| `/api/admin/restaurants/{id}/approve` | POST, PATCH | `approveRestaurant`, `approveRestaurant_1` |
| `/api/admin/restaurants/{id}/deactivate` | POST, PATCH | `deactivateRestaurant`, `deactivateRestaurant_1` |
| `/api/admin/reviews` | GET | `getAllReviews` |
| `/api/admin/reviews/{id}` | DELETE | `deleteReview` |
| `/api/admin/reviews/{id}/flag` | POST, PATCH | `flagReview`, `flagReview_1` |
| `/api/admin/users` | GET | `getAllUsers` |
| `/api/admin/users/{id}` | DELETE | `deleteUser` |
| `/api/admin/users/{id}/block` | POST, PATCH | `blockUser`, `blockUser_1` |
| `/api/admin/users/{id}/unblock` | POST, PATCH | `unblockUser`, `unblockUser_1` |
| `/api/cart` | GET, PUT, DELETE | `getCart`, `updateCart`, `clearCart` |
| `/api/customers` | GET, POST | `getAllCustomers`, `createCustomer` |
| `/api/customers/{id}` | GET, PUT, DELETE | `getCustomerById`, `updateCustomer`, `deleteCustomer` |
| `/api/customers/{id}/favorites` | GET | `getFavorites` |
| `/api/customers/{id}/wishlist` | GET, POST, DELETE | `getWishlist`, `addToWishlist`, `removeFromWishlist` |
| `/api/offers` | GET, POST | `getAllOffers`, `createOffer` |
| `/api/offers/admin/all` | GET | `getAllOffersForAdmin` |
| `/api/offers/category/{category}` | GET | `getOffersByCategory` |
| `/api/offers/expiring-soon` | GET | `getOffersExpiringSoon` |
| `/api/offers/restaurant/{restaurantId}` | GET | `getOffersForRestaurant` |
| `/api/offers/type/{type}` | GET | `getOffersByType` |
| `/api/offers/validate-coupon` | POST | `validateCoupon` |
| `/api/offers/{id}` | PUT, DELETE | `updateOffer`, `deleteOffer` |
| `/api/offers/{id}/toggle` | PUT | `toggleOfferStatus` |
| `/api/orders` | GET, POST | `getAllOrders`, `placeOrder` |
| `/api/orders/my` | GET | `getMyOrders` |
| `/api/orders/restaurant/{restaurantId}` | GET | `getOrdersForRestaurant_1` |
| `/api/orders/{id}` | GET, PUT, DELETE | `getOrderById`, `updateOrder`, `deleteOrder` |
| `/api/orders/{orderId}/status` | PUT | `updateOrderStatus` |
| `/api/restaurants` | GET, POST | `getAllRestaurants`, `createRestaurant` |
| `/api/restaurants/by-owner/{ownerId}` | GET | `getRestaurantByOwnerId` |
| `/api/restaurants/slug/{slug}` | GET | `getRestaurantBySlug` |
| `/api/restaurants/{id}` | GET, PUT, DELETE | `getRestaurantById`, `updateRestaurant`, `deleteRestaurant` |
| `/api/restaurants/{id}/analytics` | GET | `getAnalytics` |
| `/api/restaurants/{id}/menu` | GET, POST | `getMenuForRestaurant`, `addMenuItem` |
| `/api/restaurants/{id}/menu/customer` | GET | `getMenuForCustomer` |
| `/api/restaurants/{id}/orders` | GET | `getOrdersForRestaurant` |
| `/api/restaurants/{id}/reviews` | GET | `getReviewsForRestaurant` |
| `/api/restaurants/{restaurantId}/menu/{menuItemId}` | PUT, DELETE | `updateMenuItem`, `deleteMenuItem` |
| `/api/restaurants/{restaurantId}/menu/{menuItemId}/availability` | PATCH | `updateMenuItemAvailability` |
| `/api/restaurants/{restaurantId}/menu/{menuItemId}/can-delete` | GET | `canDeleteMenuItem` |
| `/api/reviews` | POST | `createReview` |
| `/api/reviews/my` | GET | `getMyReviews` |
| `/api/reviews/restaurant/{restaurantId}` | GET | `getRestaurantReviews` |
| `/api/support/messages` | GET, POST | `getMessages`, `addMessage` |
| `/api/support/messages/mark-all-read` | PUT | `markAllMessagesAsRead` |
| `/api/support/messages/notifications` | GET | `getUnreadNotifications` |
| `/api/support/messages/restaurant/{restaurantId}` | GET | `getMessagesForRestaurant` |
| `/api/support/messages/unread-count` | GET | `getUnreadMessageCount` |
| `/api/support/messages/{messageId}/mark-read` | PUT | `markMessageAsRead` |
| `/auth/google` | GET | `googleLogin` |
| `/auth/login` | POST | `login` |
| `/auth/logout` | POST | `logout` |
| `/auth/me` | GET | `me` |
| `/auth/signup` | POST | `signup` |
| `/health` | GET | `healthCheck` |
| `/health/db` | GET | `databaseHealthCheck` |
