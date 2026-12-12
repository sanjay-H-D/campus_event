# Campus Event Ticketing Engine

A secure multi-college event management and ticket booking platform built with vanilla HTML/CSS/JavaScript, FastAPI, SQLAlchemy and SQLite.

## Windows installation

1. Install Python 3.11 or newer and open this folder in VS Code.
2. Create and activate a virtual environment in PowerShell:

   ```powershell
   py -m venv .venv
   Set-ExecutionPolicy -Scope Process Bypass
   .\.venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```powershell
   py -m pip install -r requirements.txt
   ```

4. Configure a secret. Copy `.env.example` to `.env` and replace `SECRET_KEY` with a long random value. The database defaults to `campus_event_engine.db`.
5. Start the application:

   ```powershell
   py -m uvicorn backend.main:app --reload
   ```

6. Open `http://127.0.0.1:8000`. The frontend is served by FastAPI, so no separate frontend server is required.

## User flows

The initial page shows only the four authentication options. Admin registration creates or reuses a college; the authenticated admin can then manage only that college's events. Participant registration stores the participant's college name separately and never creates an organizing college.

Participants can browse registered colleges, search/filter actual upcoming events, book once, receive a booking reference, and view booking history. Deleted events are soft-deleted so existing booking history remains available.

Bearer JWT tokens are stored in browser localStorage by the demo frontend. This is convenient for a mini-project but has XSS exposure; production deployments should use secure HttpOnly SameSite cookies with CSRF protection and HTTPS.

## API

- `POST /api/admin/register`, `POST /api/admin/login`
- `POST /api/participant/register`, `POST /api/participant/login`
- `GET /api/admin/profile`
- `POST`, `GET`, `GET/{id}`, `PUT/{id}`, `DELETE/{id}` under `/api/admin/events`
- `GET /api/admin/events/{id}/participants`
- `GET /api/colleges`, `GET /api/events`, `GET /api/colleges/{id}/events`, `GET /api/events/{id}`
- `POST /api/events/{id}/book`
- `GET /api/participant/profile`, `GET /api/participant/bookings`

Private routes require `Authorization: Bearer <token>`. Admin event ownership is taken from the verified JWT and checked on every operation.

## Tests

Tests use a separate SQLite database and do not touch the development database:

```powershell
py -m pytest -q
```

The test suite covers registration, duplicate accounts, authentication, role protection, college ownership, soft deletion, booking references, duplicate bookings and capacity limits.

## Four-layer architecture

The existing application is organized into four collaborating layers:

- **Presentation:** `frontend/` and FastAPI routes in `backend/main.py`.
- **Business logic:** `backend/services/` contains authentication, event-management, and booking rules.
- **Data access:** `backend/repositories/` contains SQLAlchemy queries and persistence operations.
- **Database:** `backend/database/` contains engine/session setup, models, relationships, and schema initialization.

The request flow is `Frontend -> FastAPI routes -> services -> repositories -> SQLite`. The compatibility modules `backend/auth.py` and `backend/models.py` preserve existing imports while new code uses the layer packages directly.

## Simulated demo payments and PDF exports

Payments are simulated locally for academic demonstration only. No external gateway, card details, bank details, UPI PINs, or real money are used. Participants select an event, the backend calculates the fee from SQLite, and a temporary seat reservation is created. The participant then chooses **Simulate Successful Payment** or **Simulate Failed Payment**. Only the successful option confirms the booking and records the transaction time.

Payment endpoints:

- `POST /api/payments/create-demo-payment`
- `POST /api/payments/simulate`
- `GET /api/payments/my-payments`
- `GET /api/payments/{payment_id}/receipt`
- `GET /api/participant/receipts/{payment_id}/download`
- `GET /api/admin/events/{event_id}/participants/pdf`

Failed and expired attempts release their reserved seat and can be retried. Successful participant payments have ReportLab receipts. College admins can export participant/payment lists only for events owned by their college. The additive database migration creates or adapts `payments` and adds `reservation_expires_at` to `bookings`; existing rows are retained.

## Jenkins

`Jenkinsfile` defines a Windows Jenkins pipeline that runs the tests, builds a Docker image, and deploys the app at `http://127.0.0.1:8001`. The deployment keeps its SQLite database in a Docker volume. Jenkins checks the GitHub `main` branch every two minutes; push code changes to GitHub for Jenkins to build and deploy them.

1. Make sure Jenkins can run `docker` and `curl.exe`. The Jenkins service account must have permission to use Docker; Python tests run inside the Docker build.
2. In Jenkins, add a **Secret text** credential with ID `campus-event-secret-key` and set its value to a long random secret. Do not store the secret in the repository.
3. Create a **Pipeline** item. Under **Pipeline**, select **Pipeline script from SCM**, choose **Git**, set the repository URL to `https://github.com/sanjay-H-D/campus_event.git`, branch to `*/main`, and script path to `Jenkinsfile`.
4. Save the item and run **Build Now**. Once the build succeeds, open `http://127.0.0.1:8001`.

The local Jenkins dashboard is at `http://127.0.0.1:8080`; the application and Jenkins use different ports. If the Jenkins item is missing from the dashboard, sign in and check the dashboard's folders or views.

## Docker

```powershell
docker build -t campus-events .
docker run --env-file .env -p 8000:8000 campus-events
```
