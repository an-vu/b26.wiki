# Run everything with Docker

Use this path to view and use the app without installing Java, Maven, Node, npm, or PostgreSQL on your computer. Docker supplies those inside containers. You need Docker Desktop running and a local copy of the repo.

Commands below are for a macOS/Linux terminal opened in the **repo root**. If needed, clone the repo first:

```bash
git clone https://github.com/an-vu/b26.git
cd b26
```

## 1. Create the local settings

```bash
cp -n backend/.env.example backend/.env.dev
```

`cp -n` leaves an existing file alone. Open `backend/.env.dev` and check these values for the local Docker database:

```dotenv
SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/b26
SPRING_DATASOURCE_USERNAME=b26
SPRING_DATASOURCE_PASSWORD=b26-local-only
APP_AUTH_REQUIRE_PASSWORD=true
APP_ADMIN_TOKEN=
```

**Use `postgres`, not `localhost`, in this JDBC URL.** The backend runs inside a container; `postgres` is the database service name. The example file defaults to `localhost` for the host-development workflow, so this is the one connection value to change for Docker.

For the seeded local admin account, follow [Dev login and accounts](Dev-Login-and-Accounts), which explains the optional password-bypass setting. These database credentials are for the local development container only.

## 2. Start PostgreSQL and wait for it

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml up -d --wait postgres
```

The current application Compose file does not declare a backend-to-database readiness dependency. Starting the database first avoids that startup race.

## 3. Build and start the app

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml up --build -d backend frontend
```

The first build downloads dependencies and takes longer. The frontend waits for backend health before starting.

Open **http://localhost:4200/signin**. Use “Don't Have an Account?” for a normal account, or follow the dev-login guide for the seeded admin.

| Address | Purpose |
|---|---|
| `http://localhost:4200` | Website |
| `http://localhost:8080/actuator/health` | Backend health |
| `http://localhost:8080/api/board/default` | Example API response |

## Everyday commands

Check services:

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml ps
```

Read startup errors:

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml logs --tail=100 backend frontend postgres
```

After changing application code, rerun the build/start command in step 3. These Dockerfiles build application images; they do **not** mount source code for live reload. Use [local development](Getting-Started-%28Local%29) for that workflow.

After changing `backend/.env.dev`, recreate the backend:

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml up -d --force-recreate backend
```

Stop containers while retaining the database volume:

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml down
```

Do not add `-v` unless you intentionally want to delete the local database volume. See [database and backups](Dev-Data-Safety).

## What these files do

- `docker-compose.yml`: backend and frontend; expects `backend/.env.dev`.
- `docker-compose.db.yml`: optional local PostgreSQL 16 with a persistent named volume.
- `backend/Dockerfile`: Maven/Java 21 build, Java 21 runtime.
- `frontend/Dockerfile`: Node build, Nginx runtime.

The application Compose file currently sets the backend profile to `prod` by default. That controls configuration; it does not mean these containers are a deployed production service.

These instructions describe the checked-in configuration. End-to-end Docker startup has not yet been verified during this wiki refresh.

References: [Docker Compose multiple files](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/) and [Compose up / wait options](https://docs.docker.com/reference/cli/docker/compose/up/).
