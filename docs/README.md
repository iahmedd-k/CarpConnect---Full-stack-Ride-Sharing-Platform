# CarpConnect documentation

This documentation is based on the implementation in this repository. Confirm
environment-dependent integrations and deployment settings against the
environment where the application will run.

## Guides

- [System architecture](./architecture.md) — runtime components, request paths,
  realtime features, and the [interactive architecture diagram](./diagrams/system-architecture.html).
- [HTTP and realtime API](./api.md) — route catalog, authentication, and
  Socket.IO event overview.
- [Data model](./data-model.md) — MongoDB collections, associations, and
  lifecycle states.
- [Local development](./development.md) — prerequisites, environment variables,
  commands, and test status.
- [Deployment and operations](./deployment.md) — frontend/API deployment,
  health check, and operational notes.
- [Security and production checklist](./security.md) — current implementation
  boundaries and deployment checks.

## Documentation conventions

- `Server/` is the API directory; `client/` is the web application.
- Protected HTTP endpoints use a bearer token issued by the API.
- Optional integrations are identified as optional rather than assumed to be
  configured.
- Route payload schemas are not centrally specified in the source, so the API
  guide documents methods, paths, access requirements, and intent without
  inventing request/response fields.
