# Data model

The API stores application records as MongoDB documents through Mongoose. The
models are in `Server/models/`; ObjectId references connect the ride lifecycle
entities.

## Core collections

| Model | Role and notable data |
|---|---|
| `User` | Account identity, password hash, rider/driver role, vehicle and ride preferences, subscription state, ratings, verification state, and profile data. |
| `RideOffer` | Driver-owned route, departure time, seats, fare, preferences, recurrence, route metrics, and offer status. Origin/destination are GeoJSON points. |
| `RideRequest` | Rider-owned origin/destination, departure window, group size, optional price ceiling, counter-offer, recurrence, and request status. |
| `Match` | Links an offer and request to driver and rider(s); stores optimized route, pickup/drop-off points, fare splits, status, and current-location snapshot. |
| `Booking` | Links a match, rider, offer, and driver; stores seat count, fare, payment state, booking reference, lifecycle timestamps, and status history. |
| `ChatRoom` | Ride chat participants and lock state. |
| `ChatMessage` | Ride-linked message content, sender, delivery/read state, timestamps, deletion/edit metadata, and reactions. |
| `Notification` | User-facing notification records. |
| `Review` (`Rating`) | User review and rating data. |
| `EmissionReport` | Ride emissions report data. |
| `Payment` | Payment-related record model. Its exact integration and lifecycle depend on the payment controller paths in use. |

The data model includes additional feature-specific fields and indexes. Consult
the model source before writing migrations or making assumptions about stored
documents.

## Main references

- A `RideOffer` references its driver (`User`) and can link to a `Match` and
  `Booking`.
- A `RideRequest` references its rider (`User`) and can link to a `Match` and
  `Booking`.
- A `Match` references an offer, a request, a driver, and one or more riders.
- A `Booking` references a match, rider (`userId`), offer, and driver.
- A `ChatMessage` references a ride/match and sender; a `ChatRoom` is associated
  with a ride and participant list.

## Lifecycle values

The schemas and status-transition helpers define these principal states:

- Offers and requests: `open`, `matched`, `booked`, `active`, `completed`, or
  `cancelled`.
- Matches: `pending`, `matched`, `booked`, `active`, `completed`, or
  `cancelled`.
- Bookings: `pending`, `confirmed`, `picked_up`, `live`, `completed`, or
  `cancelled`.
- Booking payment: `pending`, `processed`, `failed`, `refunded`, or
  `cancelled`.

These values are not interchangeable. Status transition helpers can reject
invalid transitions; individual controller workflows may update related
documents and emit events as part of a lifecycle action.

## Persistence and indexing notes

- GeoJSON coordinates are stored as `[longitude, latitude]` in ride offer and
  request points.
- Ride models and matches define geospatial indexes for location-based queries.
- Bookings define indexes for match/user uniqueness, user and driver history,
  status/payment lookup, and booking references.
- Mongoose timestamps are enabled on the core ride, match, booking, chat, and
  user records where declared.
- The API establishes its MongoDB connection at startup. Startup fails if the
  connection cannot be opened.

## Relevant source files

- `Server/models/User.js`
- `Server/models/RideOffer.js`
- `Server/models/RideRequest.js`
- `Server/models/MatchModels.js`
- `Server/models/Booking.js`
- `Server/models/ChatRoom.js`
- `Server/models/ChatMessage.js`
- `Server/config/db.js`
