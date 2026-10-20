# Security and production checklist

This page records configuration and implementation boundaries visible in the
repository. It is not a security audit or a certification of the deployed
system.

## Before deployment

- Store `MONGODB_URI`, `JWT_SECRET`, Stripe secret keys, SMTP credentials, and
  other server credentials in the hosting provider's secret store. Never commit
  real credentials.
- Use a unique, high-entropy `JWT_SECRET` and HTTPS for both client and API.
- Keep `ALLOW_DEV_STRIPE_BYPASS` and `VITE_DEV_PLAN_BYPASS` disabled in
  production.
- Restrict browser Maps API keys to expected origins and APIs. Browser
  `VITE_` settings are public by design.
- Configure Firebase Realtime Database authentication and database rules for
  the application; client-side configuration alone is not an authorization
  control.
- Review HTTP CORS and Socket.IO connection/room authorization for the
  production threat model. Do not treat the `CLIENT_URL`/`CLIENT_URLS` values
  as an allow-list without verifying the active middleware path.
- Verify authorization for public ride tracking, location updates, and all
  operations that change ride or booking state.
- Do not assume webhook-driven payment updates are implemented. Verify Stripe
  event handling and secret validation before relying on asynchronous payment
  state changes; the exposed subscription flow includes checkout and sync
  endpoints.
- Avoid exposing development error stacks; the API suppresses the stack in
  production mode, so set `NODE_ENV=production`.

## Authentication and data handling

- Protected HTTP routes use bearer JWT authentication through the `protect`
  middleware.
- Signup validates required name, email, password length, city, and role in the
  route definition. Continue validating ownership and roles in controllers for
  resource-specific actions.
- User passwords are hashed with bcrypt before persistence.
- Treat location data, trip history, profile contact data, chat, and payment
  identifiers as sensitive. Define access, retention, and deletion practices
  for the deployed service.

## Known operational boundaries

- The Socket.IO connection middleware permits a connection without a token;
  specific event handlers apply their own checks. Review authorization per
  event and room before production.
- Some features depend on optional third-party configuration and are not
  enabled merely because the code or environment template exists.
- The development bypasses and local fallback URLs are for development only.
- This checklist intentionally does not report exploitability or replace a
  dedicated security review.
