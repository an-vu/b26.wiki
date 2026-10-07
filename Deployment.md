# Deployment notes

The repository contains configuration for an Angular frontend on Vercel and a Docker backend on Render, connected to PostgreSQL. The original wiki recorded Neon as the database provider.

**These are repository configuration notes, not a live infrastructure audit.** Provider dashboards, environment variables, auto-deploy settings, and current public domains were not verified during this wiki refresh.

## Frontend: Vercel

- Project root: `frontend`.
- Build command: `npm run build`.
- Output directory: **`dist/b26`**. `angular.json` sets the browser output subdirectory to an empty string; the old wiki's `dist/b26/browser` is outdated.
- `frontend/vercel.json` rewrites `/api/*` and `/actuator/*` to `https://b26-backend.onrender.com` and other paths to `index.html`.
- Confirm the backend rewrite destination matches the service you actually deploy.

The previous wiki listed `https://b26-frontend.vercel.app` as the frontend URL. Verify the current domain in Vercel before using it for CORS, sharing, or smoke tests.

## Backend: Render or another Docker host

Build using `backend/` as the Docker build context and its `Dockerfile`. The image exposes port 8080. The health endpoint is `/actuator/health`.

Required configuration:

```dotenv
SPRING_PROFILES_ACTIVE=prod
SPRING_DATASOURCE_URL=jdbc:postgresql://<database-host>:5432/<database>?sslmode=require
SPRING_DATASOURCE_USERNAME=<database-user>
SPRING_DATASOURCE_PASSWORD=<database-password>
APP_AUTH_REQUIRE_PASSWORD=true
APP_CORS_ALLOWED_ORIGINS=https://<your-frontend-domain>
```

Use the TLS requirements supplied by the database provider. Keep Hibernate's default `validate` setting and let Flyway manage migrations. Do not deploy the local password bypass or the sample local database credentials.

## 1.2.0 URL rollout

- Deploy the backend before the frontend; new pages need the owner lookup endpoint.
- No schema migration or new index is required. Existing global slug uniqueness stays in place.
- Check existing usernames against the reserved list in [Page URLs](Pages-and-Editing); old profile edits could have bypassed it. Resolve conflicts with the account owner.
- Confirm direct nested URLs and refreshes reach the Angular app through the existing SPA fallback.
- Check canonical, legacy, main-board, signup, save, rename, and delete flows. Review API 404/5xx responses and browser errors.
- Roll back frontend before backend if needed. No data rollback is required; shared canonical URLs require the new routing code.

## Release checklist

1. Check CI, including PostgreSQL tests and the frontend production build.
2. Back up the database before a schema upgrade.
3. Confirm host environment variables and frontend API rewrites.
4. Deploy through the provider's configured branch or manual workflow. The old wiki assumed automatic deployment from `main`; check that setting in the dashboards.
5. Verify API health, sign-in, public board loading, and an owned-board save.

Repository sources: [frontend deployment config](https://github.com/an-vu/b26/blob/main/frontend/vercel.json), [Angular build config](https://github.com/an-vu/b26/blob/main/frontend/angular.json), [backend image](https://github.com/an-vu/b26/blob/main/backend/Dockerfile).
