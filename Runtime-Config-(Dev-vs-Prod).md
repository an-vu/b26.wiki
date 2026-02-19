## 

### Backend Runtime Profiles

- Default profile: `dev` (H2 file DB at `${user.home}/.b26/b26-dev`, persists across restarts)
- Docker Compose profile: `prod` (H2 file DB at `/data`, persists via Docker volume)
- PostgreSQL profile: `postgres` (external Postgres via `SPRING_DATASOURCE_*`)

### Flyway Migrations

- Flyway is enabled for app profiles by default.
- Initial schema migration: `backend/src/main/resources/db/migration/V1__init_schema.sql`
- Existing local DBs are handled with `spring.flyway.baseline-on-migrate=true`
- Test profile keeps Flyway disabled to avoid test lifecycle conflicts.

### Run Backend with PostgreSQL

Set env vars and run with `postgres` profile:

```bash
cd backend
SPRING_PROFILES_ACTIVE=postgres \
SPRING_DATASOURCE_URL='jdbc:postgresql://<host>:5432/<db>' \
SPRING_DATASOURCE_USERNAME='<user>' \
SPRING_DATASOURCE_PASSWORD='<password>' \
mvn spring-boot:run
```

Notes:
- PostgreSQL driver defaults to `org.postgresql.Driver`.
- In `postgres` profile, Hibernate is set to `validate` (schema must come from Flyway).

### Backend Environment Variables

- `SPRING_PROFILES_ACTIVE` (example: `prod`)
- `APP_CORS_ALLOWED_ORIGINS` (comma-separated origins)
- `APP_ADMIN_TOKEN` (optional: protects `POST/PUT/PATCH/DELETE /api/board/**` via `X-Admin-Token`)
- `SPRING_DATASOURCE_URL` / `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD`
- `SPRING_DATASOURCE_DRIVER_CLASS_NAME` (optional, defaults to H2 driver)
- `SPRING_JPA_HIBERNATE_DDL_AUTO` (optional, default in `prod` is `update`)

You can switch from file-based H2 to PostgreSQL by setting `SPRING_DATASOURCE_*` values in deploy.

### Optional Admin Token Protection

If backend sets `APP_ADMIN_TOKEN`, mutating board/widget APIs require:

- Header: `X-Admin-Token: <same token value>`

Frontend support:

- `frontend/src/environments/environment*.ts` includes `adminToken` (empty by default), OR
- set token in browser storage:

```js
localStorage.setItem('b26_admin_token', '<your-token>')
```

Clear token:

```js
localStorage.removeItem('b26_admin_token')
```

### Frontend API Base URL

- Frontend uses relative API paths (`/api/...`) in both dev and production.
- Dev server proxy (`frontend/proxy.conf.json`) forwards `/api` and `/actuator` to `http://localhost:8080`.
- Production Nginx proxy forwards `/api` and `/actuator` to backend in Docker/deploy.

### Smoke Checklist

1. Open `http://localhost:4200/b/default` and confirm page renders.
2. Open `http://localhost:8080/api/board/default` and confirm JSON response.
3. Open `http://localhost:8080/actuator/health` and confirm health JSON response.
4. Open `http://localhost:8080/api/board/default/widgets` and confirm widget JSON array.
5. From UI, add/edit/delete one widget and refresh to confirm persistence.