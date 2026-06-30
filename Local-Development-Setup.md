# Local Development Setup

This guide gets the full Djehuti stack running on a developer machine. It covers the F# API backend, React frontend, and local PostgreSQL database.

---

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| .NET SDK | 9.0+ | [dotnet.microsoft.com](https://dotnet.microsoft.com/download) |
| Node.js | 22+ | LTS recommended |
| PostgreSQL | 15+ | Local install or Docker (see below) |
| Git | any | |

Optional but useful:
- **pgAdmin** or **DBeaver** for inspecting the database
- **Docker Desktop** if you prefer a containerised PostgreSQL

---

## 1 — Clone the repository

```bash
git clone https://github.com/wwestlake/djehuti.git
cd djehuti
git checkout develop
```

---

## 2 — PostgreSQL

### Option A — Local install

Create a database and user:

```sql
CREATE DATABASE djehuti;
CREATE USER djehuti_dev WITH PASSWORD 'devpassword';
GRANT ALL PRIVILEGES ON DATABASE djehuti TO djehuti_dev;
```

### Option B — Docker

```bash
docker run -d \
  --name djehuti-pg \
  -e POSTGRES_DB=djehuti \
  -e POSTGRES_USER=djehuti_dev \
  -e POSTGRES_PASSWORD=devpassword \
  -p 5432:5432 \
  postgres:16
```

---

## 3 — Environment variables

The API reads configuration from environment variables (no `.env` file is committed). Set these in your shell profile, system environment, or a local `.env` file that you source manually.

| Variable | Required | Description |
|----------|----------|-------------|
| `CONNECTION_STRING` | ✅ | Full Npgsql connection string |
| `JWT_SECRET` | ✅ | At least 32-character random string |
| `ANTHROPIC_API_KEY` | optional | Enables AI persona + moderation phases in the heartbeat |
| `BASE_URL` | optional | Base URL for email links (default: `https://lagdaemon.com`) |
| `MAIL_FROM_ADDRESS` | optional | From address for outbound email (default: `noreply@lagdaemon.com`) |
| `AWS_ACCESS_KEY_ID` | optional | S3 media uploads |
| `AWS_SECRET_ACCESS_KEY` | optional | S3 media uploads |
| `AWS_REGION` | optional | S3 region (e.g. `us-east-1`) |
| `S3_BUCKET` | optional | S3 bucket name |

Example for a local session:

```bash
export CONNECTION_STRING="Host=localhost;Port=5432;Database=djehuti;Username=djehuti_dev;Password=devpassword"
export JWT_SECRET="change-me-to-something-random-32chars"
```

On Windows (PowerShell):

```powershell
$env:CONNECTION_STRING = "Host=localhost;Port=5432;Database=djehuti;Username=djehuti_dev;Password=devpassword"
$env:JWT_SECRET        = "change-me-to-something-random-32chars"
```

---

## 4 — Start the API

```bash
cd src/Djehuti.Api
dotnet run
```

On first run the API applies all database migrations automatically, seeds the achievement dictionary, and starts listening on **http://localhost:5000** (or the port shown in the output).

You should see output similar to:

```
[DB] Applied migration 1
...
[DB] Applied migration 28
[DB] Schema up to date (28 migrations)
info: HeartbeatWorker[0] HeartbeatWorker starting
```

---

## 5 — Start the frontend

In a separate terminal:

```bash
cd src/Lagdaemon.Web
npm install
npm run dev
```

Vite starts on **http://localhost:5173** by default. The dev server proxies `/djehuti/api` to the API on port 5000 (configured in `vite.config.ts`).

---

## 6 — Create your first admin user

Register through the normal sign-up flow, then promote the account directly in the database:

```sql
UPDATE users SET role = 'admin' WHERE email = 'your@email.com';
```

The Admin panel in the UI becomes visible immediately after next login.

---

## 7 — Verify the stack

| Check | Expected |
|-------|----------|
| `GET http://localhost:5000/health` | `200 OK` |
| Open `http://localhost:5173` | Home page loads |
| Sign up and sign in | JWT cookie set, user menu appears |
| Forum → New Thread | Thread saved and visible |
| User menu → Achievements | Achievements page loads (empty until heartbeat runs) |
| User menu → Settings | Settings drawer slides in |

---

## 8 — Trigger the achievement engine manually

The heartbeat worker runs on a timer (default 5 minutes). To force an immediate achievement recompute while developing:

```bash
curl -X POST http://localhost:5000/djehuti/api/admin/achievements/recompute \
  -H "Cookie: <your-session-cookie>"
```

Or use the Admin panel in the UI once you have an admin account.

---

## Useful development notes

- **Hot reload**: the Vite dev server supports HMR — React changes appear instantly without a page reload.
- **API restart**: `dotnet run` does not hot-reload F# code. Restart the process after backend changes. `dotnet watch run` provides file-watching but can be slower.
- **Migrations are idempotent**: stopping and restarting the API is safe — migrations that have already been applied are skipped.
- **Heartbeat phases**: if `ANTHROPIC_API_KEY` is not set, the AI persona and content moderation phases are skipped with a log warning. All other features (achievements, notifications, job queue) work without it.
- **OAuth (Google / GitHub)**: not required for local development. Email/password auth works out of the box.

---

## Branching reminder

All work targets `develop`. Feature branches merge directly into `develop`. Only `develop → main` goes through a PR with review. See [[Branching Strategy]] for details.
