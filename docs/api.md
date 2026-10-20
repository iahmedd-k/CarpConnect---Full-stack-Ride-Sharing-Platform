# HTTP and realtime API

## Base URL and conventions

The API is mounted under `/api`. The local default is
`http://localhost:5000/api`; set the client's `VITE_API_URL` to the deployed
base URL, including `/api`.

Requests and responses use JSON. Protected endpoints require:

```http
Authorization: Bearer <JWT>
```

The client stores the token in `localStorage` as `carpconnect_token` and adds it
to API requests. Signup and login are public. The endpoint table marks routes
that do not use the `protect` middleware as **Public**; this indicates route
middleware only and is not a broader authorization assessment.

Errors are returned by the Express error handler as JSON with a `message`.
Development responses may also include a stack; production responses omit it.
Specific controllers can return additional fields and status codes. Payloads are
not defined by a shared API schema in the repository.

## Endpoint catalog

`{id}`, `{rideId}`, `{matchId}`, and `{userId}` are path parameters. Unless
marked **Public**, a route uses `protect`.

### Health

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/api/health` | Public | API liveness response. |

### Authentication and subscriptions — `/api/auth`

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/signup` | Public | Register a rider, driver, or both-role account. |
| POST | `/login` | Public | Authenticate an account. |
| GET | `/me` | Protected | Read the current account. |
| PATCH | `/profile` | Protected | Update profile settings. |
| PATCH | `/change-password` | Protected | Change account password. |
| POST | `/email-verification/send` | Protected | Send email verification OTP. |
| POST | `/email-verification/verify` | Protected | Verify the current user's email OTP. |
| GET | `/subscription/plans` | Protected | List subscription plans. |
| POST | `/subscription/checkout` | Protected | Create a Stripe checkout session. |
| POST | `/subscription/sync` | Protected | Synchronize a subscription from a Stripe session. |
| POST | `/subscription/cancel` | Protected | Cancel/downgrade a subscription. |
| POST | `/subscription/dev-upgrade` | Protected | Development plan bypass; do not enable in production. |

### Ride offers — `/api/rides/offers`

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/me` | Protected, driver | List the current driver's offers. |
| POST | `/` | Protected, driver | Create an offer. |
| GET | `/` | Protected | List offers. |
| GET | `/{id}` | Protected | Read offer details. |
| POST | `/{id}/cancel` | Protected, driver | Cancel an offer. |
| PATCH | `/{id}/status` | Protected, driver | Update offer status. |
| PUT | `/{id}` | Protected, driver | Update offer details. |
| PATCH | `/{id}/seats` | Protected, driver | Update available seats. |

### Ride requests — `/api/rides/requests`

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/` | Protected, rider | Create a ride request. |
| PUT | `/{id}` | Protected, rider | Update a request. |
| GET | `/me` | Protected | List the current rider's requests. |
| GET | `/driver/open` | Protected, driver | List open requests for a driver. |
| POST | `/{id}/reject` | Protected, driver | Reject/hide a request for a driver. |
| POST | `/{id}/counter` | Protected, driver | Submit a counter-offer. |
| POST | `/{id}/counter/respond` | Protected, rider | Accept or decline a counter-offer. |
| POST | `/{id}/cancel` | Protected, rider | Cancel a request. |
| GET | `/` | Public | List requests, with optional location filtering. |

### Ride operations — `/api/rides`

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/track/{rideId}` | Public | Read public ride-tracking data. |
| GET | `/active` | Protected | Read the current user's active ride. |
| POST | `/optimize/{matchId}` | Protected | Retrieve or apply route optimization. |
| GET | `/search-dest` | Public | Search for rides by destination. |
| GET | `/address-suggestions` | Public | Get address suggestions. |
| GET | `/address-resolve` | Public | Resolve an address to coordinates. |
| POST | `/book-direct` | Protected | Book a ride directly. |
| PUT | `/offers/{id}/complete` | Protected | Complete a live ride. |

### Matching — `/api/match`

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/rides/match` | Protected | Match ride offers and requests. |
| POST | `/matches` | Protected | Create a match. |
| GET | `/matches/{id}` | Protected | Read match details. |
| PUT | `/matches/{id}/status` | Protected | Update match status. |

### Bookings — `/api/bookings`

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/` | Protected | Create a booking. |
| GET | `/` | Protected | List the user's bookings. |
| GET | `/{id}` | Protected | Read booking details. |
| DELETE | `/{id}` | Protected | Cancel a booking. |
| PUT or PATCH | `/{id}/status` | Protected | Update booking status. |
| PUT or PATCH | `/{id}/confirm` | Protected | Driver confirms a pending booking. |
| PUT or PATCH | `/{id}/reject` | Protected | Driver rejects a pending booking. |
| PUT or PATCH | `/{id}/arrived` | Protected | Mark arrival. |
| PUT or PATCH | `/{id}/picked-up` | Protected | Mark pickup. |
| PUT or PATCH | `/{id}/completed` | Protected | Complete a booking. |
| GET | `/spending` or `/summary/spending` | Protected | Read rider spending summary. |
| GET | `/summary/earnings` | Protected | Read driver earnings summary. |

The source registers `GET /{id}` before `GET /spending`; because both are
one-segment paths, verify that the `/spending` alias reaches its summary
handler before relying on it. `/summary/spending` and `/summary/earnings` are
also declared.

### Chat — `/api/chat`

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/` | Protected | Send a persisted chat message through HTTP. |
| GET | `/{rideId}` | Protected | Read chat history. |
| GET | `/{rideId}/participants` | Protected | Read chat participants. |
| GET | `/{rideId}/session` | Protected | Read chat session information. |
| DELETE | `/{messageId}` | Protected | Delete a message. |
| POST | `/{rideId}/read` | Protected | Mark messages as read. |

### Other resources

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/api/emissions/me` | Protected | Read the current user's emissions summary. |
| GET | `/api/emissions/history` | Protected | Read emissions history. |
| GET | `/api/emissions/{rideId}` | Protected | Read a ride emissions report. |
| GET | `/api/history/rides` | Protected | Read ride history. |
| GET | `/api/history/bookings` | Protected | Read booking history. |
| GET | `/api/history/emissions` | Protected | Read emissions history. |
| GET | `/api/history/ratings` | Protected | Read ratings history. |
| GET | `/api/history/ride/{id}` | Protected | Read detailed ride history. |
| PATCH | `/api/history/bookings/{id}/hide` | Protected | Hide a booking history item. |
| PATCH | `/api/history/bookings/clear` | Protected | Clear booking history. |
| PATCH | `/api/history/rides/{id}/hide` | Protected | Hide a ride history item. |
| PATCH | `/api/history/rides/clear` | Protected | Clear ride history. |
| GET | `/api/notifications` | Protected | List notifications. |
| PATCH | `/api/notifications/read-all` | Protected | Mark all notifications read. |
| PATCH | `/api/notifications/{id}/read` | Protected | Mark one notification read. |
| POST | `/api/reviews` | Protected | Create a review. |
| GET | `/api/reviews/user/{userId}` | Public | List reviews for a user. |
| GET | `/api/reviews/history` | Protected | Read current user's review history. |
| GET | `/api/reviews/{id}` | Protected | Read review details. |
| PUT | `/api/reviews/{id}` | Protected | Update a review. |
| DELETE | `/api/reviews/{id}` | Protected | Delete a review. |
| GET | `/api/users/community` | Protected | Read community data. |
| GET | `/api/users/{id}/profile` | Protected | Read a user's profile. |

## Socket.IO events

Socket.IO shares the API server's origin. The client derives the socket origin
from `VITE_API_URL` by removing `/api`.

| Direction | Event | Purpose |
|---|---|---|
| Client → server | `join:chat` | Join a ride chat; the handler requires an authenticated socket user and checks ride participation. |
| Client → server | `leave:chat` | Leave a ride chat room. |
| Client → server | `chat:send` | Broadcast a chat message event to the ride chat room. |
| Client → server | `join:ride` | Join a ride event room. |
| Client → server | `driverLocationUpdate` | Submit a driver's location event. |
| Server → client | `chat:message`, `chat:error` | Chat message and chat access/error notifications. |
| Server → client | `bookingStatusUpdated`, `requestUpdated` | Booking and request state updates. |
| Server → client | `notification`, `newNotification` | Notification updates. |
| Server → client | `driverLocationUpdate`, `routeDeviationAlert` | Ride location and route deviation events. |

The HTTP chat endpoints persist and query message records. Socket event payloads
and authorization details are implemented in `Server/server.js` and the
corresponding controllers; the list above is an overview, not a complete event
schema.

## Source of truth

The route modules in `Server/routes/` define the authoritative method, path, and
middleware catalog. Check those modules and controller implementations before
relying on an undocumented payload or response shape.
