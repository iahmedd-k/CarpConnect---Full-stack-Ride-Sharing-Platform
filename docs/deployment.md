# Deployment and operations

## Deployment topology

Deploy the client and API separately:

- The Vite client is configured for Vercel in `client/vercel.json`; it builds
  with `npm run build` and serves `dist/` with an SPA rewrite.
- The API is a Node.js process started with `npm start` from `Server/`. The
  repository does not provide a backend container or platform-specific API
  deployment manifest.
- MongoDB is an external runtime dependency configured by `MONGODB_URI`.
- Firebase Realtime Database, Google Maps, Stripe, and SMTP are optional
  integrations and need their own project credentials and service settings.

## Client deployment

1. Configure the Vercel project root as `client/`.
2. Set `VITE_API_URL` to the public API URL plus `/api`.
3. Set `VITE_PUBLIC_APP_URL` to the public client URL if it should be used for
   ride tracking links.
4. Add only the optional browser-facing Maps and Firebase settings required by
   the deployed features.
5. Build using `npm run build`; the output directory is `dist/`.

Because Vite variables are compiled into static assets, changing them requires
a new client build/deployment.

## API deployment

1. Use Node.js 20 or newer and install the locked dependencies with `npm ci`
   from `Server/`.
2. Configure `MONGODB_URI` and a strong `JWT_SECRET`.
3. Add optional provider credentials only for enabled features.
4. Start the service with `npm start` and expose the configured `PORT` (default
   `5000`).
5. Ensure the hosting platform supports long-lived HTTP and Socket.IO
   connections; verify WebSocket upgrade behavior from the client network.
6. Monitor process logs and MongoDB connectivity.

The recurring ride materialization job is initialized during API startup and
runs in that process. If deploying multiple API instances, plan explicitly how
to avoid duplicate scheduled work.

## Health and operations

- Liveness endpoint: `GET /api/health`.
- Database connectivity is a startup prerequisite; the server exits if
  `MONGODB_URI` cannot be connected.
- The API starts recurring materialization after the database connection has
  succeeded.
- Client and API CORS, HTTPS, WebSocket support, and provider restrictions must
  be configured for the actual deployment origins.
- Back up MongoDB and define retention, monitoring, and recovery practices
  outside this repository.

## Not supplied by this repository

The repository does not define infrastructure-as-code, a container image,
database migration tooling, a CI release pipeline, a production API host, or a
centralized log/metrics/alerting stack. Select and validate these as part of
the deployment environment rather than assuming defaults.
