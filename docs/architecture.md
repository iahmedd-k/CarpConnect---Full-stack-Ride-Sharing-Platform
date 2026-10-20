# System architecture

## Overview

CarpConnect is a web application with two deployable code areas:

1. A React 18 and TypeScript single-page application built with Vite.
2. An Express 5 API process that also hosts Socket.IO for realtime events.

The API connects to MongoDB through Mongoose. The browser can also connect
directly to Firebase Realtime Database for live driver-location updates when
the complete Firebase client configuration is present. Google Maps is used for
map display and route-related functionality when configured.

The [interactive system architecture diagram](./diagrams/system-architecture.html)
shows these runtime relationships.

## Components

| Component | Responsibility |
|---|---|
| Browser client | Public pages, account flows, driver/rider dashboards, map views, and API calls. The routes are registered in `client/src/App.tsx`. |
| Express API | Authentication, ride offers and requests, matching, bookings, chat history, emissions, notifications, and other REST resources. Routes are mounted in `Server/server.js`. |
| Socket.IO server | Realtime chat and ride/booking/notification events hosted by the same Node HTTP server as Express. |
| MongoDB | Persistent application data accessed by Mongoose. The connection is opened during API startup using `MONGODB_URI`. |
| Firebase Realtime Database | Optional direct browser path for live driver-location writes and reads. Live tracking is disabled in the client unless all Firebase client settings are supplied. |
| Google Maps services | Optional map and directions features; configured with a browser API key and, for server-side route optimization, a server API key. |

## Main request flow

1. A rider or driver uses the React application.
2. The client sends JSON requests to the API base URL (`VITE_API_URL`, default
   `http://localhost:5000/api`). Authenticated requests include a bearer JWT
   stored by the client.
3. Express dispatches requests to the mounted route modules. Controllers and
   Mongoose models implement the operation and access MongoDB.
4. The API returns JSON responses. Some operations also emit Socket.IO events
   so connected clients can refresh or display state changes.

The domain path is represented by ride offers and ride requests, matching,
bookings, and follow-on ride lifecycle operations. It is not one atomic request:
the caller must use the relevant API operations and state transitions.

## Realtime and location paths

- The API creates one Socket.IO server on the HTTP server. The client uses
  Socket.IO for chat, booking updates, ride updates, and notifications.
- The browser's driver-tracking hook writes location values to
  `rides/{rideId}/location` in Firebase Realtime Database. The live map
  subscribes to that location path.
- Firebase location tracking is optional. Missing client Firebase settings
  disable the feature; it is separate from the REST API and MongoDB path.
- The API also processes Socket.IO location events for ride updates and route
  deviation notifications. See the [realtime API section](./api.md#socketio-events).

## Runtime and deployment boundaries

- The Vite client and API are separate applications with separate environment
  configuration.
- `client/vercel.json` configures the Vite build output and SPA rewrite for
  Vercel.
- The API must run as a persistent Node.js process with access to MongoDB.
  Socket.IO requires WebSocket-compatible hosting. Recurring ride
  materialization is started by the API process.
- The repository does not include an API container definition, infrastructure
  manifest, or API-specific deployment configuration.

## Architecture references

- Client routes and providers: `client/src/App.tsx`
- Client API base URL and bearer-token interceptor: `client/src/lib/api.ts`
- API middleware, route mounting, health endpoint, and startup:
  `Server/server.js`
- MongoDB connection: `Server/config/db.js`
- Client Firebase setup and tracking: `client/src/lib/firebase.ts`,
  `client/src/hooks/useDriverTracking.ts`, and
  `client/src/components/LiveTrackingMap.tsx`
