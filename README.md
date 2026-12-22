# IntelliSlot — Smart Appointment Scheduling System

A full-stack appointment scheduling application for service providers and their clients. IntelliSlot calculates available appointment times dynamically using provider schedules, time zones, breaks, holidays, and existing bookings.

[Live Application](https://getsmartslots.vercel.app/) · [Source Repository](https://github.com/mdadnan2/IntelliSlot) · [Postman Collection](./postman_collection.json)

## Contents

- [Overview](#overview)
- [Problem and Approach](#problem-and-approach)
- [Implemented Features](#implemented-features)
  - [Patient-facing](#patient-facing)
  - [Provider-facing](#provider-facing)
  - [Backend](#backend)
- [Technology Stack](#technology-stack)
- [Application Screenshots](#application-screenshots)
- [Architecture](#architecture)
- [Repository Layout](#repository-layout)
- [Data Model](#data-model)
- [Authentication and Security Notes](#authentication-and-security-notes)
- [Core Workflows](#core-workflows)
- [HTTP API](#http-api)
- [Local Setup](#local-setup)
- [Environment Variables](#environment-variables)
- [Scripts and Verification](#scripts-and-verification)
- [Deployment](#deployment)
- [Operational Characteristics](#operational-characteristics)
- [Known Limitations and Possible Next Steps](#known-limitations-and-possible-next-steps)
- [Contributing and License](#contributing-and-license)

## Overview

IntelliSlot is an appointment scheduling system with separate provider and patient interfaces.

Providers can configure services, working shifts, breaks, and holidays. Patients can browse providers, request appointments at available times, and review their bookings.

The backend uses PostgreSQL through Prisma and calculates available appointment slots on request rather than maintaining a pre-generated slot inventory.

The implementation combines schedule rules, provider time zones, holidays, breaks, and existing appointments to calculate availability.

Appointment creation also performs an overlap check and database insert inside a Prisma transaction. However, the transaction does not use an explicit lock, so it should not be considered a complete concurrency guarantee.

## Problem and Approach

Fixed appointment inventories can become outdated when schedules or bookings change.

IntelliSlot instead calculates available intervals whenever a client requests a particular date.

The slot-generation workflow:

1. Loads the provider's active working hours, holiday records, breaks, and pending or confirmed appointments for the selected date.
2. Converts working hours into intervals using the provider's configured time zone.
3. Subtracts break and appointment intervals.
4. Divides the remaining intervals into consecutive slots using the requested service duration.
5. Excludes past start times for the current day and returns available slots as ISO date-time strings.

The frontend uses these slots to present the appointment booking flow.

When an appointment is submitted, the API performs a separate overlap check before creating a `PENDING` appointment.

## Implemented Features

### Patient-facing

- Register and sign in using email and password.
- Browse provider profiles and active services.
- Request available appointment times by provider, date, and duration.
- Create appointment requests.
- View appointment history.
- Access a patient dashboard with upcoming and recent appointments.

### Provider-facing

- Manage provider profiles and services.
- Configure working shifts and weekly availability.
- Manage breaks and holidays.
- View appointments and update their statuses.
- Access dashboard statistics.
- View daily and monthly appointment summaries.

### Backend

- Modular NestJS architecture.
- JWT bearer authentication.
- Bcrypt password hashing.
- DTO validation using NestJS ValidationPipe where applicable.
- PostgreSQL database integration through Prisma ORM.
- Database schema migrations.
- Sample development database seeding.
- Dynamic appointment slot generation.
- Appointment filtering by provider, user, and status.

The code includes holiday and break `isRecurring` fields, but the slot calculation currently queries date-specific records and does not expand recurring rules into future dates.

## Technology Stack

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

## Application Screenshots

Explore the IntelliSlot application through its provider and patient interfaces.

### 1. Provider Dashboard

The provider dashboard displays patient statistics, appointment summaries, and daily activity.

![IntelliSlot Provider Dashboard](./docs/screenshots/provider-dashboard.png)

### 2. Appointment Management

Providers can view appointment records, service details, booking dates, and appointment statuses.

![IntelliSlot Appointment Management](./docs/screenshots/appointment-management.png)

### 3. Patient Dashboard

The patient dashboard provides an overview of appointments, upcoming bookings, appointment history, and calendar navigation.

![IntelliSlot Patient Dashboard](./docs/screenshots/patient-dashboard.png)

## Architecture

IntelliSlot follows a frontend-backend architecture with separate Next.js and NestJS applications.

```mermaid
flowchart LR
    Browser[Next.js Browser Application]
    API[NestJS REST API]
    Auth[JWT Strategy and Guards]
    Modules[Feature Modules and Services]
    Slot[Slot Engine]
    Prisma[Prisma Client]
    DB[(PostgreSQL)]

    Browser -->|Axios JSON Requests| API
    API --> Auth
    Auth --> Modules
    Modules --> Slot
    Modules --> Prisma
    Slot --> Prisma
    Prisma --> DB
```

### Components and Request Flow

- **Next.js Frontend:** App Router pages provide login and registration, patient booking, appointment views, and provider dashboards.
- **Axios:** Configures API communication and adds bearer tokens from browser localStorage.
- **NestJS API:** Provides REST endpoints and organizes business logic into feature modules.
- **JWT Authentication:** Validates bearer tokens for protected API requests.
- **Prisma ORM:** Handles database queries and mutations.
- **PostgreSQL:** Stores users, providers, services, schedules, and appointments.
- **Slot Engine:** Calculates available appointment intervals using provider schedules and existing bookings.

For a protected API request, the JWT guard extracts the bearer token, the Passport strategy validates it, the controller calls a service, and the service accesses database records through Prisma.

## Repository Layout

```text
IntelliSlot/
│
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   │
│   ├── src/
│   │   ├── auth/
│   │   ├── appointments/
│   │   ├── slot-engine/
│   │   ├── providers/
│   │   ├── services/
│   │   ├── working-hours/
│   │   ├── breaks/
│   │   ├── holidays/
│   │   ├── analytics/
│   │   ├── users/
│   │   ├── common/
│   │   ├── app.module.ts
│   │   └── main.ts
│   │
│   ├── render.yaml
│   └── package.json
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   │   └── api.ts
│   └── package.json
│
├── docs/
│   └── screenshots/
│       ├── provider-dashboard.png
│       ├── appointment-management.png
│       └── patient-dashboard.png
│
├── .env.example
├── create-provider.sql
├── postman_collection.json
└── README.md
```

Both applications have their own npm lockfile.

## Data Model

The database schema is defined in `backend/prisma/schema.prisma`.

### Main Database Models

| Model | Purpose |
|---|---|
| User | User authentication and profile information |
| Provider | Service provider information |
| Service | Services offered by providers |
| WorkingHour | Weekly availability schedules |
| Break | Provider break intervals |
| Holiday | Provider holiday records |
| Appointment | Appointment booking information |

### Database Relationships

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

`User.email` and `Provider.userId` are unique. Relations use cascading deletes.

Database indexes support user email lookups, provider ownership, schedule queries, appointment conflict checks, user appointment history, and provider analytics.

There is currently no database exclusion constraint preventing overlapping appointments.

Appointment statuses include:

- `PENDING`
- `CONFIRMED`
- `COMPLETED`
- `CANCELLED`
- `NO_SHOW`

The slot engine treats pending and confirmed appointments as unavailable.

## Authentication and Security Notes

- Registration and login are public endpoints.
- Passwords are hashed using bcrypt.
- Successful authentication returns a signed JWT.
- The default token expiry is seven days unless `JWT_EXPIRES_IN` is configured.
- Protected API controllers use `JwtAuthGuard`.
- The frontend stores authentication tokens and user information in browser localStorage.
- A global ValidationPipe enables `whitelist` and `transform` for decorated DTOs.

**Authorization is incomplete in the current implementation.**

A roles decorator and RolesGuard exist, but the guard is not registered or applied to the controllers.

Most protected routes require a valid token but do not enforce provider/patient role or record ownership.

Public registration also accepts a client-supplied role, including `ADMIN`.

The implementation should not be used for sensitive production data without addressing these access-control gaps.

The JWT fallback secret in code is a development placeholder. Configure a strong `JWT_SECRET` for any deployment.

## Core Workflows

### Find Available Times and Book

```mermaid
sequenceDiagram
    actor Patient
    participant UI as Next.js Booking Page
    participant API as NestJS API
    participant Engine as Slot Engine
    participant DB as PostgreSQL via Prisma

    Patient->>UI: Choose provider, service and date
    UI->>API: GET /api/slots
    API->>Engine: Generate available slots
    Engine->>DB: Read schedules and existing bookings
    DB-->>Engine: Scheduling data
    Engine-->>UI: Available ISO time intervals
    Patient->>UI: Select a time
    UI->>API: POST /api/appointments
    API->>DB: Check overlapping appointments
    API->>DB: Insert PENDING appointment
    DB-->>UI: Appointment response or error
```

The appointment creation operation checks for overlapping pending and confirmed appointments, then inserts a pending appointment inside a Prisma transaction.

However, it does not call the slot engine during creation or fully validate the requested service, authenticated user ownership, and slot membership.

Concurrent booking attempts can also race between the overlap check and insert because there is no explicit locking or database overlap constraint.

### Configure Provider Availability

Providers can manage:

- Weekly working hours.
- Working shifts.
- Break records.
- Holiday records.
- Services.

Slot generation reads these records whenever a date is requested.

Recurring breaks and holidays are not currently expanded by the slot query.

## HTTP API

**Local Base URL:**

`http://localhost:3001/api`

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |

### Users

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/users/:id` | Read a user profile |
| PATCH | `/users/:id` | Update name and/or phone |

### Providers

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/providers` | List providers |
| POST | `/providers` | Create provider |
| GET | `/providers/:id` | Get provider details |
| PATCH | `/providers/:id` | Update provider |
| DELETE | `/providers/:id` | Delete provider |

### Services

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/services?providerId=…` | List active provider services |
| POST | `/services` | Create service |
| PATCH | `/services/:id` | Update service |
| DELETE | `/services/:id` | Deactivate service |

### Working Hours

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/working-hours?providerId=…` | List working hours |
| POST | `/working-hours` | Add working-hour shift |
| PATCH | `/working-hours/:id` | Update shift |
| DELETE | `/working-hours/:id` | Delete shift |

### Breaks and Holidays

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/breaks?providerId=…` | List breaks |
| POST | `/breaks` | Create break |
| DELETE | `/breaks/:id` | Delete break |
| GET | `/holidays?providerId=…` | List holidays |
| POST | `/holidays` | Create holiday |
| DELETE | `/holidays/:id` | Delete holiday |

### Appointments

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/slots?providerId=…&date=…&duration=…` | Calculate available slots |
| GET | `/appointments?providerId=…&userId=…&status=…` | List appointments with optional filters |
| POST | `/appointments` | Create pending appointment |
| GET | `/appointments/:id` | Read appointment |
| PATCH | `/appointments/:id/status` | Update appointment status |
| PATCH | `/appointments/:id/cancel` | Cancel appointment |

### Analytics

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/analytics/dashboard?providerId=…` | Dashboard statistics |
| GET | `/analytics/monthly-trend?providerId=…&year=…&month=…` | Monthly appointment trends |

For complete request examples, refer to the [Postman collection](./postman_collection.json).

Except for registration and login, the documented controllers use JWT authentication. Route-level role enforcement is not currently applied.

The health endpoint is available at:

`http://localhost:3001/health`

## Local Setup

### Prerequisites

- Node.js and npm compatible with the checked-in dependencies.
- PostgreSQL.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/mdadnan2/IntelliSlot.git

cd IntelliSlot
```

### 2. Backend Setup

```bash
cd backend

npm ci
```

Copy the root environment template into `backend/.env` from the repository root:

```bash
cp .env.example backend/.env
```

Configure your database connection and JWT secret.

Example configuration:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/appointment_db?schema=public"

JWT_SECRET="your-secure-secret"

JWT_EXPIRES_IN="7d"

PORT=3001

NODE_ENV="development"

FRONTEND_URL="http://localhost:3000"
```

Generate Prisma Client and apply migrations:

```bash
npm run prisma:generate

npm run prisma:migrate
```

Start the backend:

```bash
npm run start:dev
```

### 3. Frontend Setup

Open another terminal from the repository root:

```bash
cd frontend

npm ci
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

Start the frontend:

```bash
npm run dev
```

Open:

`http://localhost:3000`

Backend API:

`http://localhost:3001/api`

Health check:

`http://localhost:3001/health`

### 4. Database Seeding

To insert the included local development sample data:

```bash
cd backend

npm run prisma:seed
```

The seed script creates local sample provider and patient accounts, services, availability, and an example appointment.

Use only locally configured development accounts. Never reuse development credentials in production.

## Environment Variables

The root `.env.example` is intended for the backend.

| Variable | Purpose | Required |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | Yes |
| `JWT_SECRET` | JWT signing secret | Yes for non-local use |
| `JWT_EXPIRES_IN` | JWT token expiration | No |
| `PORT` | Backend server port | No |
| `NODE_ENV` | Application environment | No |
| `FRONTEND_URL` | Frontend origin allowed by CORS | No |
| `NEXT_PUBLIC_API_URL` | Frontend backend API URL | No, code fallback exists |

The application currently uses `3001` as the backend code default, while the checked-in environment template sets `PORT=3002`.

For local development, align the backend port and frontend API URL.

`NEXT_PUBLIC_API_URL` should be configured in `frontend/.env.local` or the frontend hosting environment.

Never commit production secrets or private environment files to GitHub.

## Scripts and Verification

### Backend (`cd backend`)

| Command | Description |
|---|---|
| `npm run start:dev` | Start development server in watch mode |
| `npm run build` | Build backend |
| `npm run start` | Start application |
| `npm run start:prod` | Run production build |
| `npm run prisma:generate` | Generate Prisma Client |
| `npm run prisma:migrate` | Run development migrations |
| `npm run prisma:migrate:deploy` | Apply production migrations |
| `npm run prisma:seed` | Seed development database |
| `npm run prisma:studio` | Open Prisma Studio |

### Frontend (`cd frontend`)

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build frontend |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

## Deployment

IntelliSlot uses separate frontend and backend deployment configurations.

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | PostgreSQL |

### Production Application

[https://getsmartslots.vercel.app/](https://getsmartslots.vercel.app/)

The backend deployment configuration is defined in:

`backend/render.yaml`

Configure the following environment variables in the hosting platforms:

- `DATABASE_URL`
- `JWT_SECRET`
- `JWT_EXPIRES_IN`
- `FRONTEND_URL`
- `NEXT_PUBLIC_API_URL`

Apply production database migrations before starting the backend.

## Operational Characteristics

- The slot engine fetches selected-date scheduling data and subtracts unavailable intervals in application memory.
- Prisma indexes support schedule, appointment, and analytics lookup patterns.
- Appointment listing currently defaults to a maximum of 100 records.
- Dashboard statistics issue three database queries concurrently using `Promise.all`.
- Monthly trend reads the month's appointments and groups them in application code.
- A `/health` endpoint returns a static status payload.
- No structured logging, metrics, tracing, caching, background jobs, or monitoring integration was found.
- Appointment creation uses a Prisma transaction but has no explicit locking or database-level overlap constraint.

## Known Limitations and Possible Next Steps

The following are observations about the current implementation, not claims that fixes have already been implemented.

### Authorization

- Implement complete role-based access control.
- Add resource ownership checks to protected endpoints.
- Derive the booking user from the authenticated principal.
- Prevent public registration from assigning privileged roles such as `ADMIN`.

### Booking Integrity

- Validate service and provider associations.
- Validate requested slot membership.
- Add database-level concurrency-safe booking protection.
- Validate date ordering and appointment duration.

### Scheduling

- Expand recurring breaks and holidays into requested dates.
- Improve timezone-related test coverage.
- Add more comprehensive scheduling edge-case handling.

### Validation and Error Handling

- Add DTO validation to endpoints currently accepting plain types.
- Validate slot query parameters.
- Standardize API error responses.

### Automated Testing

- Add unit tests for the slot engine.
- Add integration tests for authentication and authorization.
- Test timezone conversion and interval subtraction.
- Test concurrent appointment booking scenarios.

### Configuration

- Align backend port and CORS values in `.env.example`.
- Document and pin a supported Node.js version.
- Improve production environment validation.

## Contributing and License

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a pull request with a clear description.

The repository currently does not include a standalone `LICENSE` file. Add one if you intend to distribute the project under a specific open-source license.

---

## Author

**Mohammad Adnan**

Full-Stack Developer | Node.js | NestJS | TypeScript | React | Next.js

- **Portfolio:** https://www.mdadnan.site/
- **GitHub:** https://github.com/mdadnan2
- **LinkedIn:** https://www.linkedin.com/in/mohammadadnan01/

---

If you find this project useful, consider giving the repository a ⭐.

**Thank you for visiting IntelliSlot!**
