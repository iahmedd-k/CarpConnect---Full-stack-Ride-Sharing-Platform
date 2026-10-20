# Local development

## Prerequisites

- Node.js 20 or later. The backend lockfile includes packages requiring Node
  20 or later.
- npm (the client and server each have their own `package-lock.json`).
- A MongoDB instance and a connection URI.
- Optional provider credentials for maps, email, Stripe subscriptions, and
  Firebase live tracking.

## Install dependencies

Run each application from its own directory:

```powershell
Set-Location Server
npm ci

Set-Location ..\client
npm ci
```

## Configure the API

Create `Server/.env` (do not commit it). At minimum, configure:

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/carpconnect
JWT_SECRET=replace-with-a-long-random-secret
PORT=5000
NODE_ENV=development
```

The server loads environment variables with `dotenv` and starts listening after
MongoDB connects. `PORT` defaults to `5000`.

### Optional API settings

| Variable | Used for |
|---|---|
| `GOOGLE_MAPS_API_KEY` or `GOOGLE_MAPS_SERVER_API_KEY` | Server-side route optimization. |
| `STRIPE_SECRET_KEY` | Stripe subscription checkout/synchronization. |
| `STRIPE_PRICE_PLUS`, `STRIPE_PRICE_PRO` | Stripe price identifiers for paid plans. |
| `ALLOW_DEV_STRIPE_BYPASS` | Enables the development-only subscription bypass. Keep disabled in production. |
| `FRONTEND_URL` | Subscription redirect base URL fallback. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | Email verification delivery. |
| `CLIENT_URL`, `CLIENT_URLS` | Client-origin configuration read by the server. Review the current CORS implementation before treating this as an access-control boundary. |

Only configure providers that are actually enabled for the environment. Keep
private keys on the server; never place them in a `VITE_` variable.

`Server/config/firebase.js` reads server-side Firebase settings, but the current
API runtime does not import that module. Configuring those server variables
alone does not enable a server-side Firebase integration.

## Configure the client

Copy `client/.env.example` to `client/.env.local` and set values as needed:

```dotenv
VITE_API_URL=http://localhost:5000/api
VITE_GOOGLE_MAPS_API_KEY=
VITE_PUBLIC_APP_URL=http://localhost:8080
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_DATABASE_URL=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_DEV_PLAN_BYPASS=false
```

The `VITE_` values are included in the browser bundle. A browser Maps key must
be restricted to the intended web origins and APIs. Firebase live tracking is
disabled unless every client Firebase setting is present. Do not enable the
development subscription bypass in a production build.

## Start development servers

```powershell
# API (from Server)
npm run dev

# Client (from client)
npm run dev
```

The API defaults to `http://localhost:5000`; Vite is configured for
`http://localhost:8080`. The Vite dev server can proxy neither API calls nor
Socket.IO by itself; the client must point to the API through `VITE_API_URL`.

## Build, lint, and tests

```powershell
# From client
npm run build
npm run lint
npm test

# From Server
npm start
```

The client has Vite build, ESLint, and Vitest scripts. The checked-in client
test is currently a minimal example test. The server's `test` script is a
placeholder that exits with an error; no backend automated test suite is
configured.

## Common setup checks

- `GET http://localhost:5000/api/health` should return a successful JSON health
  response after the API starts.
- If the API exits before listening, verify `MONGODB_URI` and MongoDB network
  access.
- If authenticated requests return `401`, sign in again and verify the client
  and server use the same token configuration (`JWT_SECRET`).
- If live maps or location are unavailable, check browser Maps key settings
  and ensure all Firebase client variables are present.
- If email verification does not send, configure SMTP; the email flow reports
  that delivery is unavailable when `SMTP_HOST` is unset.
