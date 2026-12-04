# IntelliSlot

Full-stack appointment scheduling application for service providers and their clients. The API calculates available appointment times from provider schedules and existing bookings, then stores booking requests as `PENDING` appointment records.

[Source repository](https://github.com/mdadnan2/IntelliSlot) · [Postman collection](./postman_collection.json)

> **Project status:** Repository code and configuration were reviewed for this README. No automated test files, live demo verification, or API documentation site were found. This README describes the checked-in implementation; it does not imply a verified production deployment.

## Contents

- [IntelliSlot](#intellislot)
  - [Contents](#contents)
  - [Overview](#overview)
  - [Problem and approach](#problem-and-approach)
  - [Implemented features](#implemented-features)
    - [Patient-facing](#patient-facing)
    - [Provider-facing](#provider-facing)
    - [Backend](#backend)
  - [Technology stack](#technology-stack)
  - [Architecture](#architecture)
    - [Components and request flow](#components-and-request-flow)
  - [Repository layout](#repository-layout)
  - [Data model](#data-model)
  - [Authentication and security notes](#authentication-and-security-notes)
  - [Core workflows](#core-workflows)
    - [Find available times and book](#find-available-times-and-book)
    - [Configure provider availability](#configure-provider-availability)
  - [HTTP API](#http-api)
  - [Screenshots](#screenshots)
  - [Local setup](#local-setup)
    - [Prerequisites](#prerequisites)
    - [Install and configure the backend](#install-and-configure-the-backend)
    - [Install and start the frontend](#install-and-start-the-frontend)
  - [Environment variables](#environment-variables)
  - [Scripts and verification](#scripts-and-verification)
    - [Backend (`cd backend`)](#backend-cd-backend)
    - [Frontend (`cd frontend`)](#frontend-cd-frontend)
  - [Deployment](#deployment)
  - [Operational characteristics](#operational-characteristics)
  - [Known limitations and possible next steps](#known-limitations-and-possible-next-steps)
  - [Contributing and license](#contributing-and-license)

## Overview

IntelliSlot is a scheduling system with separate provider and patient interfaces. Providers configure services, working shifts, breaks, and holidays. Patients can browse providers, request a service at an available time, and review appointments. The backend uses PostgreSQL through Prisma and calculates slots on request rather than storing a pre-generated slot inventory.

The implementation is technically interesting because slot generation combines schedule rules, provider time zones, holidays, breaks, and active appointments. Appointment creation also runs its overlap check and insert inside a Prisma transaction. The transaction does not use an explicit lock, so it should not be treated as a complete concurrency guarantee (see [limitations](#known-limitations-and-possible-next-steps)).

## Problem and approach

Fixed appointment inventories can become stale when schedules or bookings change. This project instead computes available intervals when a client requests a date:

1. Load the provider's active working hours, holiday entry, breaks, and pending or confirmed appointments for that date.
2. Convert the working hours into intervals in the provider's configured time zone.
3. Subtract break and appointment intervals.
4. Divide remaining intervals into consecutive slots using the requested service duration.
5. Exclude past start times for the current day and return the slots as ISO date-time strings.

The frontend uses those slots to present a booking flow. On submission, the API performs a separate overlap check before creating a `PENDING` appointment.

## Implemented features

### Patient-facing

- Register and sign in with email and password.
- Browse provider profiles and active services.
- Request available times by provider, date, and duration.
- Create an appointment request and view appointment history.
- View a patient dashboard with upcoming and recent appointments.

### Provider-facing

- Manage provider profile, services, working shifts, breaks, and holidays.
- View appointments and update their status.
- View dashboard statistics and daily/monthly appointment summaries.

### Backend

- NestJS modules for authentication, users, providers, services, schedules, appointments, slots, and analytics.
- JWT bearer authentication and bcrypt password hashing.
- DTO validation where request DTOs are used, through a global NestJS validation pipe.
- PostgreSQL persistence via Prisma, schema migrations, and a sample seed script.
- Appointment list filtering by provider, user, and status, with a default maximum page size of 100 in the service.

The code includes holiday and break `isRecurring` fields, but the slot calculation currently queries date-specific records and does not expand recurring rules into future dates. The UI and API expose different levels of behavior in some areas; see [known limitations](#known-limitations-and-possible-next-steps).

## Technology stack

| Area | Technologies present in the repository |
|---|---|
| Frontend | Next.js 14 App Router, React 18, Tailwind CSS |
| Frontend language and HTTP | TypeScript, Axios |
| UI and date utilities | Recharts, Lucide React, date-fns, clsx, tailwind-merge |
| Backend | Node.js, NestJS 10, TypeScript |
| Database and ORM | PostgreSQL, Prisma 5 |
| Authentication | Passport JWT, `@nestjs/jwt`, bcrypt |
| Request validation | class-validator, class-transformer, NestJS `ValidationPipe` |
| Date and time zones | date-fns, date-fns-tz |
| API examples | `postman_collection.json` |
| Deployment configuration | Render backend manifest (`backend/render.yaml`) |

`next-auth`, Zod, and other packages also appear in manifests, but no active NextAuth or Zod integration was found in the inspected application flow. They are not described here as implemented features.

## Architecture

```mermaid
flowchart LR
    Browser[Next.js browser application]
    API[NestJS REST API<br/>/api]
    Auth[JWT strategy and guards]
    Modules[Feature modules and services]
    Slot[Slot engine]
    Prisma[Prisma client]
    DB[(PostgreSQL)]

    Browser -->|Axios JSON requests<br/>Bearer token from localStorage| API
    API --> Auth
    Auth --> Modules
    Modules --> Slot
    Modules --> Prisma
    Slot --> Prisma
    Prisma --> DB
```

### Components and request flow

- **Next.js frontend:** App Router pages provide login/registration, patient booking and appointment views, and provider dashboards. `frontend/lib/api.ts` configures Axios and adds the bearer token from browser `localStorage`.
- **NestJS API:** `backend/src/main.ts` configures CORS, a global validation pipe, the `/api` prefix, and a small `/health` handler. Feature modules keep controllers and services grouped by domain.
- **Prisma and PostgreSQL:** `PrismaService` owns the client connection. Services issue queries and mutations through Prisma models.
- **Slot engine:** Reads provider configuration and booking records, performs interval subtraction in application code, and returns candidate times.

For a protected API request, the JWT guard extracts the bearer token, the Passport strategy validates it, the controller calls a service, and the service reads or changes database records via Prisma. There is no Swagger/OpenAPI setup in the repository; the Postman collection is the available request reference.

## Repository layout

```text
.
├── backend/
│   ├── prisma/
│   │   ├── migrations/          # Database migration history
│   │   ├── schema.prisma        # PostgreSQL models, relations, enums, indexes
│   │   └── seed.ts              # Local sample data
│   ├── src/
│   │   ├── auth/                # Registration, login, JWT strategy and guards
│   │   ├── appointments/        # Appointment API and booking operations
│   │   ├── slot-engine/         # On-demand slot calculation
│   │   ├── providers/           # Provider profiles
│   │   ├── services/            # Provider service catalog
│   │   ├── working-hours/       # Weekly shift configuration
│   │   ├── breaks/              # Provider break records
│   │   ├── holidays/            # Provider holiday records
│   │   ├── analytics/           # Dashboard and monthly summaries
│   │   ├── users/               # User profile reads and updates
│   │   ├── common/              # Prisma service
│   │   ├── app.module.ts        # Feature module registration
│   │   └── main.ts              # API bootstrap and HTTP configuration
│   ├── render.yaml              # Render web service build/start commands
│   └── package.json             # Backend scripts and dependencies
├── frontend/
│   ├── app/                     # App Router pages and dashboard route group
│   ├── components/              # Shared layout, feedback, and dashboard UI
│   ├── lib/api.ts               # Axios client and bearer-token interceptor
│   └── package.json             # Frontend scripts and dependencies
├── .env.example                 # Backend environment template
├── create-provider.sql          # Standalone provider SQL helper
└── postman_collection.json     # Example API requests
```

Both applications have their own npm lockfile. No Docker configuration, CI workflow, frontend deployment manifest, screenshots, or automated test/spec files were found in the repository.

## Data model

The schema is defined in `backend/prisma/schema.prisma`.

```mermaid
erDiagram
    USER ||--o| PROVIDER : has
    USER ||--o{ APPOINTMENT : books
    PROVIDER ||--o{ WORKING_HOUR : configures
    PROVIDER ||--o{ BREAK : blocks
    PROVIDER ||--o{ HOLIDAY : closes
    PROVIDER ||--o{ SERVICE : offers
    PROVIDER ||--o{ APPOINTMENT : receives
    SERVICE ||--o{ APPOINTMENT : identifies

    USER {
      string id PK
      string email UK
      string name
      enum role
    }
    PROVIDER {
      string id PK
      string userId FK,UK
      string specialty
      string timezone
    }
    WORKING_HOUR {
      string id PK
      string providerId FK
      enum dayOfWeek
      string startTime
      string endTime
      boolean isActive
    }
    SERVICE {
      string id PK
      string providerId FK
      string name
      int duration
      float price
      boolean isActive
    }
    BREAK {
      string id PK
      string providerId FK
      datetime startTime
      datetime endTime
      boolean isRecurring
    }
    HOLIDAY {
      string id PK
      string providerId FK
      date date
      boolean isRecurring
    }
    APPOINTMENT {
      string id PK
      string providerId FK
      string userId FK
      string serviceId FK
      datetime startTime
      datetime endTime
      enum status
    }
```

`User.email` and `Provider.userId` are unique. Relations use cascading deletes. Indexes cover user email; provider/user ownership; provider schedule lookups; provider break and holiday dates; active services; appointment provider/time/status conflict lookups; user appointment history; and provider status/time analytics. There is no database exclusion constraint preventing overlapping appointments.

Appointment statuses are `PENDING`, `CONFIRMED`, `COMPLETED`, `CANCELLED`, and `NO_SHOW`. The slot engine treats pending and confirmed appointments as unavailable.

## Authentication and security notes

- Registration and login are public endpoints. Passwords are hashed with bcrypt using a cost argument of 10.
- Successful authentication returns a signed JWT. The default expiry is seven days unless `JWT_EXPIRES_IN` is set.
- Other API controllers apply `JwtAuthGuard`; the frontend sends the token as `Authorization: Bearer …`.
- The frontend stores the token and user information in `localStorage`.
- A global `ValidationPipe` enables `whitelist` and `transform` for decorated DTOs. The degree of validation varies because some endpoints use plain TypeScript types or DTOs without validation decorators.

**Authorization is incomplete in the current implementation.** A roles decorator and `RolesGuard` exist, but the guard is not registered or applied to the controllers. Most protected routes require a valid token but do not enforce provider/patient role or record ownership. Registration accepts a client-supplied `role`, including `ADMIN`. Do not expose this implementation to untrusted users or use it for sensitive data without addressing those access-control gaps. The JWT fallback secret in code is also a development placeholder; configure a strong `JWT_SECRET` for any deployment.

## Core workflows

### Find available times and book

```mermaid
sequenceDiagram
    actor Patient
    participant UI as Next.js booking page
    participant API as NestJS API
    participant Engine as Slot engine
    participant DB as PostgreSQL via Prisma
    Patient->>UI: Choose provider, service, and date
    UI->>API: GET /api/slots with duration
    API->>Engine: Generate slots
    Engine->>DB: Read schedule, holiday, breaks, appointments
    DB-->>Engine: Provider scheduling data
    Engine-->>UI: Candidate ISO time intervals
    Patient->>UI: Select a time and submit
    UI->>API: POST /api/appointments
    API->>DB: Transaction: check overlapping active appointment
    API->>DB: Insert PENDING appointment if no overlap found
    DB-->>UI: Appointment or conflict/error
```

The API's create operation checks for time overlap against pending and confirmed appointments, then inserts a pending appointment in a Prisma transaction. It does not call the slot engine during creation and does not validate that the requested service belongs to the provider, that the user matches the authenticated principal, or that the requested interval is one of the generated slots. A concurrent booking can also race between the overlap check and insert because the transaction does not take an explicit lock or rely on a database overlap constraint.

### Configure provider availability

An authenticated client can create or edit weekly working-hour records, create/remove break records, and create/remove holidays through the corresponding resource APIs. Slot generation reads those records when a date is requested. The schema stores recurrence flags, but recurring breaks and holidays are not expanded by the current slot query.

## HTTP API

**Local base URL:** `http://localhost:3001/api` when started with the setup below. The backend listens on `PORT`, whose code default is `3001` (the checked-in `.env.example` sets it to `3002`).

**Request examples:** [Postman collection](./postman_collection.json). No Swagger UI or published API reference is configured. Except for registration and login, the controllers listed below use JWT authentication. Route-level role enforcement is not currently applied.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Register a user and return user plus token |
| `POST` | `/auth/login` | Authenticate and return user plus token |
| `GET` | `/users/:id` | Read a user profile |
| `PATCH` | `/users/:id` | Update name and/or phone |
| `GET` | `/providers` | List providers |
| `POST` | `/providers` | Create a provider profile |
| `GET` | `/providers/:id` | Read a provider with working hours and services |
| `PATCH` | `/providers/:id` | Update a provider profile |
| `DELETE` | `/providers/:id` | Delete a provider profile |
| `GET` | `/services?providerId=…` | List active services for a provider |
| `POST` | `/services` | Create a service |
| `PATCH` | `/services/:id` | Update a service |
| `DELETE` | `/services/:id` | Deactivate a service |
| `GET` | `/working-hours?providerId=…` | List working hours |
| `POST` | `/working-hours` | Add a working-hour shift |
| `PATCH` | `/working-hours/:id` | Update a shift |
| `DELETE` | `/working-hours/:id` | Delete a shift |
| `GET` | `/breaks?providerId=…` | List break records |
| `POST` | `/breaks` | Create a break |
| `DELETE` | `/breaks/:id` | Delete a break |
| `GET` | `/holidays?providerId=…` | List holidays |
| `POST` | `/holidays` | Create a holiday |
| `DELETE` | `/holidays/:id` | Delete a holiday |
| `GET` | `/slots?providerId=…&date=…&duration=…` | Calculate available slots |
| `GET` | `/appointments?providerId=…&userId=…&status=…` | List appointments with optional filters |
| `POST` | `/appointments` | Create a pending appointment |
| `GET` | `/appointments/:id` | Read an appointment |
| `PATCH` | `/appointments/:id/status` | Change appointment status |
| `PATCH` | `/appointments/:id/cancel` | Set status to `CANCELLED` |
| `GET` | `/analytics/dashboard?providerId=…` | Return patient, daily, and monthly summary data |
| `GET` | `/analytics/monthly-trend?providerId=…&year=…&month=…` | Return per-day appointment counts for a month |

The health handler is mounted at `/health` (without the `/api` prefix) and returns `{ "status": "ok" }`.

Example login request and response shape:

```http
POST /api/auth/login
Content-Type: application/json

{"email":"person@example.com","password":"your-password"}
```

```json
{
  "user": {
    "id": "<user-id>",
    "email": "person@example.com",
    "name": "Example Person",
    "role": "USER",
    "phone": "<phone>"
  },
  "token": "<jwt>"
}
```

Errors are generally returned through NestJS exceptions (for example, 401 for invalid credentials and 409 for an existing email or booking overlap). Some handlers throw generic errors or allow Prisma exceptions to propagate, so a single normalized error body is not guaranteed across all failure paths.

## Screenshots

No genuine screenshots or running-application captures are checked into this repository. Add screenshots from the actual application here when available; generated mockups should not be presented as product screenshots.

## Local setup

### Prerequisites

- Node.js and npm compatible with the checked-in Next.js 14 and NestJS 10 dependencies. The repository does not pin a Node.js version.
- PostgreSQL database accessible from the backend.
- Git.

### Install and configure the backend

From the repository root:

```bash
git clone https://github.com/mdadnan2/IntelliSlot.git
cd IntelliSlot
cd backend
npm ci
```

Copy the root environment template into `backend/.env` and edit it for your local database. For example, from the repository root:

```bash
cp .env.example backend/.env
```

Set `DATABASE_URL` and `JWT_SECRET`. Set `PORT=3001` if using the frontend's default API URL. Apply migrations, generate the client, and start the API:

```bash
npm run prisma:generate
npm run prisma:migrate
npm run start:dev
```

`prisma:migrate` is the development migration command and may prompt for a migration name if a schema change is pending. For an empty database, it applies the repository migration history. To insert the included sample data, in another backend terminal run:

```bash
npm run prisma:seed
```

The seed script creates local sample provider and patient accounts, services, weekday availability, and a sample appointment. Its source includes the development login `admin@test.com` / `password123` and `patient@test.com` / `password123`; do not reuse those credentials outside a local development database.

### Install and start the frontend

In another terminal from the repository root:

```bash
cd frontend
npm ci
```

Create `frontend/.env.local` with:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

Start the frontend:

```bash
npm run dev
```

The frontend script uses port `3000`. Open `http://localhost:3000`; the API is at `http://localhost:3001/api` and its health check is `http://localhost:3001/health`. Set backend `FRONTEND_URL=http://localhost:3000` so CORS matches the frontend origin. Note that the checked-in `.env.example` currently sets `PORT=3002` and `FRONTEND_URL=http://localhost:3001`, so adjust those values for this local configuration.

## Environment variables

The only checked-in environment template is the root `.env.example`, intended for the backend. Values below describe the template and code fallbacks; use private local values in `.env` files and do not commit secrets.

| Variable | Purpose | Required | Example / default |
|---|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string consumed by Prisma | Yes | `postgresql://USER:PASSWORD@localhost:5432/appointment_db?schema=public` |
| `JWT_SECRET` | Secret used to sign and validate JWTs | Yes for non-local use | `replace-with-a-long-random-secret` |
| `JWT_EXPIRES_IN` | JWT lifetime | No | `7d` |
| `PORT` | Backend listen port | No | Code default `3001`; template `3002` |
| `NODE_ENV` | Runtime environment label | No | `development` |
| `FRONTEND_URL` | Single allowed CORS origin | No | Template `http://localhost:3001`; frontend dev server `http://localhost:3000` |
| `NEXT_PUBLIC_API_URL` | Frontend API base URL | No, code fallback exists | `http://localhost:3001/api` |

`NEXT_PUBLIC_API_URL` is not listed in `.env.example`; configure it in `frontend/.env.local` or the frontend hosting environment. The application code currently falls back to `http://localhost:3001/api`.

## Scripts and verification

### Backend (`cd backend`)

| Command | Description |
|---|---|
| `npm run start:dev` | Start NestJS in watch mode |
| `npm run build` | Compile backend with Nest CLI |
| `npm run start` | Start via Nest CLI |
| `npm run start:prod` | Run `dist/main` |
| `npm run prisma:generate` | Generate Prisma client |
| `npm run prisma:migrate` | Run `prisma migrate dev` |
| `npm run prisma:migrate:deploy` | Apply migrations for deployment |
| `npm run prisma:seed` | Run the sample data seed |
| `npm run prisma:studio` | Launch Prisma Studio |

### Frontend (`cd frontend`)

| Command | Description |
|---|---|
| `npm run dev` | Run Next.js on port 3000 |
| `npm run build` | Build the Next.js application |
| `npm run start` | Serve a production Next.js build |
| `npm run lint` | Run `next lint` |

No test script or test/spec files were found in either application. No tests, lint commands, or production builds were run as part of this documentation update.

## Deployment

`backend/render.yaml` defines a Render Node web service named `appointment-backend`; it runs `npm install`, Prisma client generation, and the Nest build, then deploys migrations before starting `dist/main`. The manifest sets `NODE_ENV=production` but does not define `DATABASE_URL`, `JWT_SECRET`, or frontend CORS origin; these must be provided in the Render service environment for a usable deployment.

No frontend hosting configuration, database-host configuration, CI/CD workflow, or verified public deployment URL was found. The previous README referenced a Vercel demo, but it could not be verified during this review and is intentionally omitted.

For a production frontend, configure `NEXT_PUBLIC_API_URL` to the deployed API's `/api` base URL. Configure backend `FRONTEND_URL` to the actual frontend origin and provide a strong `JWT_SECRET` and PostgreSQL `DATABASE_URL` through the hosting provider's secret/environment settings.

## Operational characteristics

- The slot engine fetches the provider's selected-date scheduling data in one Prisma relation query and subtracts intervals in memory.
- Prisma indexes support schedule, appointment, and analytics lookup patterns; these are query-supporting indexes, not measured performance results.
- Appointment listing currently defaults to 100 rows and applies `take`/`skip` pagination in the service. The controller does not expose the limit or offset query parameters.
- Dashboard statistics issue three database queries concurrently with `Promise.all`; monthly trend reads the month's appointments and groups them in process.
- A `/health` endpoint returns a static status payload. No structured logging, metrics, tracing, caching, background jobs, or monitoring integration was found.
- The booking write uses a Prisma transaction, but has no explicit lock or database-level non-overlap constraint.

## Known limitations and possible next steps

The following are observations about the current code, not claims that fixes are already implemented:

- **Authorization:** Apply role and ownership checks to protected endpoints, and derive the booking user from the authenticated principal instead of trusting a submitted `userId`. Prevent public registration from assigning `ADMIN`.
- **Booking integrity:** Validate service/provider association, slot membership, valid date order and duration, and use a database-level concurrency-safe strategy to prevent overlapping bookings.
- **Recurring availability:** Expand recurring breaks and holidays into the requested date, or remove/clarify recurrence fields until supported.
- **Validation and errors:** Add DTO validation for endpoints currently accepting plain types, validate slot query parameters, and normalize error responses.
- **Registration consistency:** The frontend marks phone number optional, while the backend registration DTO and database schema require it.
- **API docs and tests:** Add generated API documentation and automated unit/integration tests for auth, permissions, time zones, interval subtraction, and concurrent booking attempts.
- **Configuration:** Align the backend port and CORS values in `.env.example` with the frontend development defaults; document/pin a supported Node.js version.
- **Product documentation:** Add genuine screenshots and verify any hosted demo before publishing it as available.

## Contributing and license

There is no contribution guide, `CONTRIBUTING.md`, or standalone `LICENSE` file in the inspected repository. The previous README included an MIT License declaration and this copyright line, which are retained here pending a dedicated license file:

```text
MIT License

Copyright (c) 2026 Mohammad Adnan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Before contributing, open an issue or pull request in the [source repository](https://github.com/mdadnan2/IntelliSlot) with the proposed change and its validation details.
