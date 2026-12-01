# PI4Hockey

Phan's Hockey Portal

Unified source code supporting independent Friday,
Sunday and Test hockey portals.

## Hosting Architecture

- GitHub: application source code
- Render: Docker web services
- Neon.tech: PostgreSQL databases
- Render environment variables: passwords and secrets

## Portal Deployments

| Portal | Render URL |
|---|---|
| Test | https://hockeytest.onrender.com |
| Friday | https://fridayhockey.onrender.com |
| Sunday | https://sundayhockey.onrender.com |

All three services use the same GitHub repository.
Each service must have independent environment variables
and a separate Neon PostgreSQL database.

## Deployment Order

1. Test
2. Friday
3. Sunday

Validate the Test portal before deploying production portals.

## GitHub Setup

Extract the ZIP archive.
Upload the contents of the PI4Hockey directory
to the root of your GitHub repository.

Include hidden configuration files.

Do not upload production database backups,
passwords, credentials or runtime state.

## Render Configuration

For each existing Render web service:

- Runtime: Docker
- Dockerfile: ./Dockerfile
- Root directory: repository root
- Health check path: /health
- Branch: your selected deployment branch

Render supplies the application port.

## Neon PostgreSQL

Use your existing Neon databases if compatible.

Each portal must connect only to its intended database.

Use the Neon connection string in DATABASE_URL.
Pooled Neon connection strings are supported by the driver.

Configure sslmode=verify-full for TLS certificate
and hostname verification.

Never commit actual connection strings to GitHub.

Back up existing Neon databases before deploying
against them. Application startup initializes database
tables and may perform schema or settings updates.

No Render-managed PostgreSQL database is required.

## Required Environment Variables

Configure privately in each Render web service.

ADMIN_PASSWORD
GOALIE_PASSWORD
PAYMENT_PASSWORD
ADMIN_TOKEN_SECRET
DATABASE_URL
DEFAULT_SIGNUP_CODE
DEFAULT_GAME_TIME
DEFAULT_GAME_LOCATION
PAYMENT_EMAIL

ADMIN_TOKEN_SECRET must contain at least 32 characters.
Use a unique cryptographically random secret per portal.

DEFAULT_SIGNUP_CODE must contain exactly four digits.

## Recommended Environment Variables

NODE_ENV=production
PORTAL_TIMEZONE=America/Toronto
DEFAULT_SKATER_CAPACITY=20
DEFAULT_MAX_GOALIES=2
DEFAULT_CANCELLATION_CUTOFF_HOURS=5
STRICT_DATABASE_MODE=true
RL_ADMIN_LOGIN_MAX=20
PGPOOL_MAX=5

Set LEAGUE_NAME appropriately for each portal.

Set APP_BASE_URL, PUBLIC_BASE_URL and
CORS_ALLOWED_ORIGINS to the corresponding HTTPS
Render hostname.

See .env.example for the complete configuration template.

## Authentication

Administrator, goalie and payment passwords
are managed through Render environment variables.

MFA enrollment, MFA device trust, persistent IP lockouts
and in-portal password rotation are removed from this export.

Application password authentication remains enabled.

JWT authentication, role isolation, session expiration,
CSRF protection and basic login request throttling remain.

Changing a password requires updating the corresponding
Render environment variable and restarting the service.

## Runtime Storage

PostgreSQL is the primary database.

The container runs as a non-root user, UID 20001.

Local runtime files are stored under /app/state.

Without a persistent disk, local session state and local
backup files may be lost during Render redeployment.

If using a Render persistent disk, verify that UID 20001
has write access to the mounted directory.

Use independent Neon backups for database recovery.

## Initial Portal Configuration

After deployment, verify through Admin:

- Game day, time and location
- Roster release schedule
- Weekly reset schedule
- Registration lock and reopening schedule
- Cancellation cutoff
- Registration code
- Regular skaters and goalies
- Payment email
- Holiday game presets
- Player capacity
- Payment page controls

Existing database settings may override environment defaults.

For a new database, add regular players through Admin.

No production player records or database contents
are included in this repository.

## Validation

Before deploying Friday and Sunday, verify on Test:

- Health endpoint
- Administrator login
- Goalie login
- Payment login
- Player registration and cancellation
- Waitlist promotion
- Player capacity enforcement
- Roster release
- Payment announcement
- Team balancing
- Weekly reset
- Database persistence after restart

## Local PI4Hockey Server

This repository is a separate Render deployment export.

It does not replace or modify the Raspberry Pi production
portals, local Caddy configuration, backup schedules,
or local production databases.

