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


