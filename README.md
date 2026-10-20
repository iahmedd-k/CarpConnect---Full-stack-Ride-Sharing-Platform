# CarpConnect

CarpConnect is a ride-sharing application with a React/TypeScript web client and
a Node.js/Express API. The API uses MongoDB and provides ride offers and
requests, matching, bookings, chat, notifications, and ride-history features.

## Repository layout

- [`client/`](./client/) — Vite, React, and TypeScript web application.
- [`Server/`](./Server/) — Express API, Socket.IO events, and Mongoose models.
- [`docs/`](./docs/) — project architecture, API, data model, development, and
  deployment documentation.

## Quick start

Use Node.js 20 or newer. Start MongoDB and configure the API environment before
launching the applications.

```powershell
# Terminal 1: API
Set-Location Server
npm ci
# Create .env with at least MONGODB_URI and JWT_SECRET
npm run dev

# Terminal 2: web client
Set-Location client
npm ci
# Copy .env.example to .env.local and set VITE_API_URL if needed
npm run dev
```

The client Vite server listens on port 8080; the API defaults to port 5000.
Consult the [local development guide](./docs/development.md) for configuration,
tests, and troubleshooting.

## Documentation

Start at the [documentation index](./docs/README.md).

## Project status

This repository includes both the client and API. The documentation describes
the implemented routes and integrations; it does not imply that every optional
provider is configured in a given deployment. The server package currently has
no automated test suite configured.
