## Getting Started (Local)

### VS Code (One Click, Separate Terminals)

1. Open **Run and Debug** in VS Code.
2. Select **Run App (Frontend + Backend)**.
3. Click the green play button.

This starts frontend and backend in separate terminal panels.

### One Command (Frontend + Backend)

```bash
npm install
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm start
````

Runs at: `http://localhost:4200`
LAN access (same Wi-Fi): `http://<your-mac-ip>:4200`


### Backend

```bash
cd backend
mvn spring-boot:run
```

Runs at: `http://localhost:8080`

Note: `http://localhost:8080/` returns a Spring 404 page because root (`/`) is not mapped. Use API routes like `http://localhost:8080/api/board/default`.

## API Endpoints (Planned)

* `GET /api/board/{handle}`
* `PUT /api/board/{handle}`
* `POST /api/click/{cardId}`
* `GET /api/analytics/{handle}`

## Live Deployment

- Frontend (Vercel): `https://b26-frontend.vercel.app`
- Backend (Render): `https://b26-backend.onrender.com`
- Backend health: `https://b26-backend.onrender.com/actuator/health`

### Deployment Workflow

1. Push changes to `main`.
2. Vercel auto-deploys frontend from `frontend/`.
3. Render auto-deploys backend from `backend/`.

### Provider Config (Current)

- Vercel:
  - Root Directory: `frontend`
  - Build Command: `npm run build`
  - Output Directory: `dist/b26/browser`
  - Rewrites: `frontend/vercel.json` forwards `/api/*` and `/actuator/*` to Render backend
- Render:
  - Service type: Docker web service
  - Root/Context: `backend`
  - Dockerfile: `backend/Dockerfile`
  - Health check: `/actuator/health`
  - Required env vars:
    - `SPRING_PROFILES_ACTIVE=prod`
    - `APP_CORS_ALLOWED_ORIGINS=https://b26-frontend.vercel.app`
