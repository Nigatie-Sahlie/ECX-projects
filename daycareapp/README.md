# DaycareApp

**Live demo:** [http://54.246.254.169/](http://54.246.254.169/)

DaycareApp is a full-stack, multi-tenant daycare management platform. It gives daycare administrators, staff, and parents a shared system for managing children, classrooms, attendance, daily reports, announcements, schedules, events, and communication.

The implementation is a working portfolio application with a containerized development environment, database migrations, role-based access control, integration tests, and a GitHub Actions deployment pipeline.

## Product capabilities

### Platform administration

- Create and manage multiple daycare centers
- Enable or disable centers
- Create and manage center administrators
- Keep center data isolated from other tenants

### Daycare administration

- Manage staff and job titles
- Assign staff to classrooms
- Manage classrooms, age groups, and capacity
- Register children and maintain guardian relationships
- Create parent accounts when appropriate
- Filter and paginate operational lists
- View daycare-level dashboard metrics

### Staff operations

- View children in assigned classrooms
- Check children in and out
- Record daily report entries
- Publish classroom announcements
- Manage schedules and events within authorized classrooms
- Communicate with administrators and relevant parents

### Parent access

- View only linked children
- Review attendance history
- Read published daily reports
- Receive announcements and notifications
- View relevant schedules and events
- Exchange messages with authorized daycare users

### Authentication and notifications

- JWT-based sign-in
- Role-based endpoint authorization
- Change-password flow
- Forgot-password and single-use reset-token flow
- SMTP email delivery with Mailpit support for local development
- Persistent in-app notifications
- Real-time notifications through SignalR

## Technology stack

| Area | Technology |
| --- | --- |
| Web client | React 18, React Router, Vite |
| API | ASP.NET Core 8 Minimal API |
| Data access | Entity Framework Core 8 |
| Database | PostgreSQL 16 |
| Authentication | JWT bearer tokens, BCrypt password hashing |
| Real-time communication | ASP.NET Core SignalR |
| Local infrastructure | Docker Compose, Mailpit |
| Testing | xUnit integration tests with PostgreSQL |
| CI/CD | GitHub Actions, Docker Buildx, Amazon ECR, AWS Systems Manager |

## Architecture

```text
React/Vite frontend
        │
        │ HTTP API + SignalR
        ▼
ASP.NET Core 8 Minimal API
        │
        ├── JWT authentication and role policies
        ├── Tenant-aware query filters
        ├── Feature endpoint mappings
        ├── Notification and email services
        └── EF Core migrations
                │
                ▼
          PostgreSQL 16
```

### Backend organization

- `backend/DaycareApi/Program.cs` — application composition, middleware, authentication, startup behavior
- `backend/DaycareApi/AuthEndpoints.cs` — login, password change, forgot-password, and reset-password endpoints
- `backend/DaycareApi/Endpoints.cs` — center, staff, classroom, child, attendance, report, announcement, schedule, event, messaging, and dashboard endpoints
- `backend/DaycareApi/AppDb.cs` — PostgreSQL context and tenant query filtering
- `backend/DaycareApi/Models.cs` — domain entities and relationships
- `backend/DaycareApi/Infrastructure.cs` — email, notifications, SignalR, exception handling, and reset-token services
- `backend/DaycareApi/Migrations/` — versioned database schema changes
- `backend/DaycareApi.Tests/` — permission and password-reset integration tests

### Frontend organization

- `frontend/src/App.jsx` — routing, authenticated layout, navigation, and role-aware page access
- `frontend/src/api.js` — API client and authenticated requests
- `frontend/src/pages/` — dashboard, centers, staff, classrooms, children, attendance, reports, announcements, schedules, events, messages, and authentication screens
- `frontend/src/ui.jsx` — shared form, modal, search, pagination, and action components
- `frontend/src/styles.css` — application styling

## Authorization model

The application uses four roles:

| Role | Scope |
| --- | --- |
| `super_admin` | Platform-wide center and administrator management |
| `admin` | Full management of one daycare center |
| `staff` | Assigned classrooms, children, attendance, reports, and permitted communication |
| `parent` | Linked children, attendance, reports, announcements, schedules, events, and permitted messages |

Every authenticated request carries the user's center and role claims. The database context applies a center filter to tenant-owned records, while endpoint policies and visibility helpers enforce role-specific access. Parent and staff responses are further limited to their assigned or linked children.

## Database model

The main entities are:

`Centers`, `Users`, `StaffProfiles`, `Classrooms`, `StaffClassrooms`, `Guardians`, `Children`, `ChildGuardians`, `Attendance`, `DailyReports`, `DailyReportEntries`, `Announcements`, `ScheduleItems`, `Events`, `Conversations`, `Messages`, and `Notifications`.

The schema is managed with EF Core migrations. Development startup applies pending migrations automatically; production requires an explicit migration step.

## Requirements

- .NET 8 SDK
- Node.js 20 or newer
- PostgreSQL 16, or Docker
- Docker Compose for the containerized setup
- Optional: `dotnet-ef` 8.x for migration management

Install the EF CLI if you need to create migrations:

```bash
dotnet tool install --global dotnet-ef --version 8.*
```

## Quick start with Docker Compose

From this directory:

```bash
cp .env.example .env
```

Set at least these values in `.env`:

```dotenv
POSTGRES_PASSWORD=use-a-local-password
JWT_KEY=use-a-random-secret-at-least-32-characters
```

Start the development stack:

```bash
docker compose up --build
```

Services:

- Web application: [http://localhost:5173](http://localhost:5173)
- API: [http://localhost:5000](http://localhost:5000)
- Mailpit inbox: [http://localhost:8025](http://localhost:8025)
- PostgreSQL: internal Compose service

Stop the stack with:

```bash
docker compose down
```

The development database is stored in the `daycareapp_docker_postgres_data` Docker volume.

## Local backend and frontend

For a host-installed PostgreSQL database, create `backend/DaycareApi/appsettings.json` from the example configuration and set the connection string and JWT values.

Start the API:

```bash
cd backend/DaycareApi
ASPNETCORE_ENVIRONMENT=Development dotnet run
```

In another terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

The API listens on port `5000` and Vite serves the frontend on port `5173`.

## Development demo accounts

Development startup seeds these accounts:

| Role | Email | Password |
| --- | --- | --- |
| Super admin | `super@admin.local` | `123456` |
| Admin | `admin@demo.local` | `123456` |
| Staff | `staff@demo.local` | `123456` |
| Parent | `parent@demo.local` | `123456` |

These accounts are created only in the Development environment. They are demonstration credentials and must never be used in a real deployment.

## Password reset and email testing

The development Compose stack includes Mailpit, which captures email locally without sending messages to real recipients.

1. Start the stack with `docker compose up --build`.
2. Open [http://localhost:8025](http://localhost:8025).
3. Use **Forgot password?** in the application.
4. Open the reset email in Mailpit and follow its link.

SMTP can be disabled with `SMTP_ENABLED=false` without disabling in-app notifications. Production SMTP credentials must be provided through environment-specific configuration or a secret manager.

## Testing

The backend integration suite uses a separate PostgreSQL database and verifies authentication and role permissions.

Create an empty disposable test database, then run:

```bash
cd backend
export DAYCARE_TEST_CONNECTION='Host=localhost;Port=5432;Database=daycareapp_test;Username=postgres;Password=...'
dotnet test DaycareApi.Tests/DaycareApi.Tests.csproj
```

The test host refuses to run against a database named `daycareapp`. Keep the test connection pointed at a disposable database.

Build the frontend with:

```bash
cd frontend
npm ci
npm run build
```

## Database migrations

From `backend/DaycareApi`:

```bash
# Create a migration after changing Models.cs or AppDb.cs
dotnet ef migrations add <MigrationName>

# Apply pending migrations
dotnet ef database update
```

Development startup runs migrations automatically. Production does not; apply migrations before starting the production API.

## Production deployment

Production uses `docker-compose.prod.yml` and a separate `.env.production` file. Do not copy development credentials into production configuration.

Apply migrations:

```bash
docker compose --env-file .env.production \
  -f docker-compose.prod.yml run --rm migrate
```

Start the services:

```bash
docker compose --env-file .env.production \
  -f docker-compose.prod.yml up -d
```

The production configuration supports immutable image tags through `IMAGE_TAG`, a configured frontend origin, SMTP, PostgreSQL, and an optional one-time super-admin bootstrap. Use a strong JWT key, HTTPS, secure SMTP credentials, and a secret manager in a real deployment.

## CI/CD

The workflow in [`.github/workflows/ci-cd.yml`](../.github/workflows/ci-cd.yml):

1. Runs backend integration tests against PostgreSQL.
2. Installs dependencies and builds the React frontend.
3. On pushes to `main`, builds API, migration, and frontend Docker images.
4. Publishes images to Amazon ECR using GitHub OIDC rather than a permanent AWS access key.
5. Deploys the selected image revision through AWS Systems Manager.

Required repository configuration includes an AWS region variable, ECR registry variable, and an IAM role ARN secret trusted for the repository's deployment workflow.

## Security and production notes

- Never commit `.env`, `.env.production`, `appsettings.json`, passwords, SMTP credentials, or JWT keys.
- Replace all development demo passwords before real use.
- Use a random JWT key of at least 32 characters and keep it outside source control.
- Serve production traffic over HTTPS.
- Restrict CORS to the real frontend origin.
- Apply migrations deliberately before production startup.
- Keep backups and verify database restoration procedures.
- Payments are not implemented; they are outside the current product scope.

## Current scope

Implemented: multi-center management, role-based access, child and guardian records, staff/classroom assignment, attendance, daily reports, announcements, schedules, events, messaging, notifications, password reset, migrations, integration tests, Docker Compose, and CI/CD deployment.

Not implemented: payments, billing, mobile applications, and a public API contract or generated OpenAPI client.

## License and third-party services

No repository license is currently declared. Before distributing or commercializing the project, add an explicit license for original source code and review the licenses and terms of PostgreSQL, .NET, React, Docker images, dependencies, and any hosted services used by the deployment.

## Author

**Nigatie Sahlie** — [GitHub](https://github.com/Nigatie-Sahlie)
