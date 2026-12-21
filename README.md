# Nexgile FactoryIQ

FactoryIQ is a manufacturing portfolio portal. Phase A includes demo sign-in, a responsive application shell, and a dashboard backed by FastAPI and SQLite. Dashboard records are seeded locally at first start.

## Run on Windows

Open two PowerShell terminals.

### 1. Start the API

```powershell
cd C:\Users\HAI\Desktop\fullstack_workshop\backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:FACTORYIQ_SECRET_KEY = "local-development-key-change-before-deployment"
uvicorn app.main:app --reload
```

The API is at `http://127.0.0.1:8000`; interactive API docs are at `http://127.0.0.1:8000/docs`.

### 2. Start the web app

```powershell
cd C:\Users\HAI\Desktop\fullstack_workshop\frontend
npm install
npm run dev
```

Open the Vite URL printed in the terminal (normally `http://localhost:5173`).

### Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Customer | `customer@nexgile.com` | `Customer123!` |
| Internal team | `team@nexgile.com` | `Team123!` |
| Admin | `admin@nexgile.com` | `Admin123!` |

The customer demo is scoped to Aster Mobility. Internal and admin accounts see the seeded portfolio across both demo customers. These credentials and the default local secret are for local demonstration only.

## Phase A interview notes

- **React and routing:** Vite serves the React app; React Router separates sign-in from the authenticated portal.
- **Authentication:** The API hashes demo passwords, returns a signed expiring bearer token, and verifies that token for protected endpoints.
- **Data isolation:** The dashboard API filters programs, quality metrics, capacity, and customer KPIs by the authenticated customer's ID. Internal and admin roles receive the portfolio view.
- **Persistence:** SQLAlchemy creates the SQLite tables and seeds example customers, users, programs, monthly quality values, and site capacity on the first API start.
- **Dashboard:** Recharts visualizes quality trend data returned by the API; KPI cards and program health are derived from the same API response.

Phase B will add program and quality workflows; later phases will connect document-grounded AI and the remaining modules.
