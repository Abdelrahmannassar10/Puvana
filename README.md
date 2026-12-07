# Puvana Backend

Puvana is a delivery-route management backend for a driver mobile app and an
administrative workflow. It provides role-based authentication, driver and
saved-location management, daily route planning, delivery-stop progress, and
driver location reporting through a REST API.

The API is built with **NestJS and TypeScript**, persists application data in
**MongoDB** through Mongoose, and uses **OpenRouteService (ORS)** for
travel-time estimates and driving directions.

## Project at a glance

| Area | Implementation |
| --- | --- |
| API framework | NestJS 10, TypeScript |
| Database | MongoDB with Mongoose schemas |
| Authentication | JWT bearer tokens, Passport, bcrypt password hashing |
| Request validation | `class-validator` and NestJS `ValidationPipe` |
| Routing | OpenRouteService matrix and directions APIs, with a local estimate fallback |
| Deployment configuration | Render service definition in `render.yaml` |

## Capabilities

### Driver and administrator access

- Separate driver and administrator login endpoints issue signed JWT access
  tokens.
- Driver passwords are stored as bcrypt hashes. Suspended drivers are denied
  access at login and when a token is used.
- JWT claims identify the subject and role. Guards and role metadata protect
  driver-only and administrator-only operations.
- Administrators can create driver accounts, list drivers, activate or suspend
  accounts, and delete driver records.

### Daily delivery routes

- Drivers can save named delivery locations with latitude and longitude.
- A route can be planned from the driver's current coordinates using all saved
  locations or a selected subset.
- Stops include their delivery order, status, distance estimate, ETA, and
  timestamps for when work starts and completes.
- Drivers can start a planned route, record a stop as delivered or not
  delivered, and revise the remaining route by adding or removing pending
  stops.
- Administrators can review routes, optionally filtered by driver.

### Location and directions

- Drivers can set their online status and submit coordinate updates.
- The latest submitted location is available to administrators.
- The backend uses ORS driving distances and durations when an API key is
  configured. Route ordering uses a **greedy nearest-next heuristic**: at each
  step, it selects the remaining stop with the shortest estimated travel
  duration from the current point. This is a practical heuristic, not a
  guaranteed globally optimal solution.
- Without ORS routing data, stop ordering falls back to straight-line distance
  and a nominal speed estimate. The directions endpoint returns a straight
  segment when directions cannot be fetched.

## Architecture

The code is organized around NestJS feature modules:

```text
src/
├── common/                 # JWT strategy, auth/role guards, decorators, ORS service
├── models/                 # Mongoose schemas for admins, drivers, routes, locations
├── modules/
│   ├── auth/               # Driver and admin login
│   ├── admin/              # Driver administration and route review
│   ├── driver/             # Driver profile, route, location, and status API
│   ├── daily-routes/       # Route planning and stop state transitions
│   ├── driver-locations/   # Location update and latest-location lookup
│   └── saved-locations/    # Driver-owned saved delivery locations
└── main.ts                 # App bootstrap, validation, CORS, and HTTP listener
```

`AppModule` loads environment configuration, connects to MongoDB, and imports
the feature modules. A global validation pipe transforms incoming values,
removes no unexpected fields silently, and rejects requests containing
non-whitelisted properties. The API does not currently configure a global
route prefix.

## Route lifecycle

1. A driver signs in and receives a JWT.
2. The driver saves delivery locations, then requests a route using their
   current coordinates. The API orders the selected stops and stores a daily
   route with `planned` status.
3. Starting a route changes the route and first stop to `in_progress`.
4. The driver reports each stop as `delivered` or `not_delivered`; the next
   pending stop becomes active.
5. Once no pending stops remain, the route is marked `completed`.
6. While a route is active, pending stops can be re-optimized from updated
   coordinates, with completed/in-progress stops retained as route history.

Route statuses are `planned`, `in_progress`, and `completed`. Stop statuses
are `pending`, `in_progress`, `delivered`, and `not_delivered`.

## Getting started

### Requirements

- Node.js 20 or newer
- pnpm
- MongoDB (local or hosted)
- An OpenRouteService API key for provider-backed routing; it is optional
  because the backend includes a basic fallback

### Configure environment

Create a `.env` file in the project root:

```dotenv
MONGO_URI=mongodb://localhost:27017/puvana
JWT_SECRET=replace-with-a-long-random-secret
ORS_API_KEY=your-openrouteservice-api-key
PORT=3000
```

`MONGO_URI` defaults to a local `driver-delivery` database when omitted.
`JWT_SECRET` must be set to a strong, private value for JWT signing and
verification. `ORS_API_KEY` may be omitted to use the local routing fallback.
Keep `.env` files and provider credentials out of version control.

### Install and run

```bash
pnpm install
pnpm run start:dev
```

The API listens on port `3000` by default, or on the port provided by the
`PORT` environment variable.

### Build for production

```bash
pnpm run build
pnpm run start:prod
```

The repository includes a Render web-service definition. Configure
`MONGO_URI`, `JWT_SECRET`, and (if using ORS) `ORS_API_KEY` as deployment
environment variables before starting the service.

## API reference

Protected endpoints require:

```http
Authorization: Bearer <access-token>
Content-Type: application/json
```

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/auth/driver/login` | Public | Sign in with `workerCode` and `password` |
| `POST` | `/auth/admin/login` | Public | Sign in with `email` and `password` |
| `GET` | `/drivers/me` | Driver | Read the authenticated driver's profile |
| `GET` | `/drivers/me/saved-locations` | Driver | List the driver's saved locations |
| `POST` | `/drivers/me/saved-locations` | Driver | Save a location using `name`, `lat`, and `lng` |
| `POST` | `/drivers/me/daily-route/plan` | Driver | Plan today's route from `currentLat`, `currentLng`, and optional `locationIds` |
| `GET` | `/drivers/me/daily-route` | Driver | Read today's active or most recent route |
| `POST` | `/drivers/me/daily-route/start` | Driver | Start a planned route |
| `PATCH` | `/drivers/me/daily-route/stops/:stopId` | Driver | Set a stop status to `delivered` or `not_delivered` |
| `PATCH` | `/drivers/me/daily-route/modify` | Driver | Re-optimize pending stops using current coordinates and optional add/remove IDs |
| `POST` | `/drivers/me/daily-route/directions` | Driver | Get driving directions between two coordinates |
| `PATCH` | `/drivers/me/online-status` | Driver | Update `isOnline` |
| `POST` | `/drivers/me/location` | Driver | Submit a `lat`/`lng` location update |
| `POST` | `/admin/seed` | Admin | Ensure an administrator account exists from `email` and `password` |
| `POST` | `/admin/drivers` | Admin | Create a driver account |
| `GET` | `/admin/drivers` | Admin | List drivers |
| `PATCH` | `/admin/drivers/:driverId/status` | Admin | Set `isActive` |
| `DELETE` | `/admin/drivers/:driverId` | Admin | Delete a driver account |
| `GET` | `/admin/drivers/:driverId/location` | Admin | Read the driver's latest reported location |
| `GET` | `/admin/routes` | Admin | List routes, optionally filtered by `driverId` |
| `GET` | `/admin/routes/:routeId` | Admin | Read one route |

Request bodies are validated using DTOs. For example, route-planning
coordinates must be numeric, and unknown body fields are rejected.

## Data model

- **Admin**: normalized email and bcrypt password hash.
- **Driver**: unique worker code, name, bcrypt password hash, active state, and
  online state.
- **SavedLocation**: driver-owned name and coordinates.
- **DailyRoute**: driver, date, lifecycle status, current stop index, and
  ordered embedded route stops.
- **DriverLocation**: driver, coordinates, and timestamp for each submitted
  location update.

Passwords are excluded from driver-list and profile queries where applicable.
Location updates are stored as timestamped records; the administrator endpoint
queries the latest one.

## Related project

The companion Flutter application is
[Puvana Driver](https://github.com/Abdelrahmannassar10/Puvana_driver). It
consumes this API for driver sign-in, daily route operations, and
administrator workflows.

## CV-ready project description

**Puvana Delivery Management Backend** — Built a role-secured REST API with
NestJS, TypeScript, MongoDB, and JWT for driver and administrator workflows.
Implemented bcrypt-backed authentication, driver account management,
driver-owned delivery locations, daily route planning with ORS travel-time
estimates, route and stop lifecycle tracking, and timestamped driver-location
reporting. Integrated request validation and a fallback routing strategy for
degraded provider availability.
