# FoodShare

**A food donation platform that connects verified donors with approved NGOs and food banks, from the first post to a one-time QR handover.**

Hotels, restaurants, canteens, hostels, event organisers and individuals post surplus food with a live photo. Approved NGOs find it nearby, request it, agree on a pickup place and time through in-app chat, and complete the handover by scanning a QR code that works exactly once.

---

## Why FoodShare

Surplus food is wasted every day while organisations that could use it have no trusted way to reach the donors. FoodShare builds trust into every step: verified accounts, approved NGOs, fresh live photos, strict expiry times and a one-time handover code.

---

## Key Features

- **Verified signup** with both phone OTP and email OTP before first login
- **NGO approval by an admin**, who reviews the organisation photo and registration number
- **Donor verification** through an FSSAI or registration number (hotels, restaurants, hostels, canteens) or event details
- **Live photo capture** for every food post, with cooking time and expiry time
- **Nearby food search** using the NGO's current location
- **Request and accept flow** between NGO and donor
- **In-app chat** between the two matched parties
- **Pickup agreement**: place and time are proposed and must be approved by both sides
- **One-time QR handover**: generated only after both sides approve, scanned by the matching NGO only
- **Privacy by design**: phone number and email of the other party are shown only after a request is accepted
- **Maps support** with the Google Maps JavaScript API and Geocoding API, plus a built-in fallback (current-location button, manual coordinates and Directions links)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, built and served with Vite |
| Backend | FastAPI (Python 3.12), run with Uvicorn |
| Database (production) | MySQL hosted on Aiven, connected over SSL with a CA certificate |
| Database (local development) | SQLite |
| Maps and location | Google Maps JavaScript API, Google Geocoding API |
| SMS OTP | MSG91 |
| Email OTP | Brevo |
| Backend hosting | Render |
| Frontend hosting | Vercel |
| Source control | Git and GitHub |
| Tooling | Node.js with npm, Python virtual environment (venv) |

---

## How a Donation Works

1. The donor signs up, verifies phone and email, and posts surplus food with a live photo, cooking time and expiry time.
2. An admin-approved NGO searches for food nearby and sends a request.
3. The donor accepts. Contact details of both sides are now visible to each other.
4. Both parties chat, propose a pickup place and time, and each approves it.
5. The donor's app shows a one-time QR code.
6. The NGO scans it to complete the handover. Scanning the same code again returns "already used".

---

## Security Design

- Phone OTP and email OTP are both required before login. OTPs expire in 10 minutes and allow a maximum of 5 wrong attempts.
- NGO accounts stay inactive until an admin approves them.
- Expired food cannot be requested or scanned.
- The QR code is created only after both sides approve, uses a random one-time token, and can be scanned only by the matching NGO.
- The database marks the QR token as used in a single atomic step, so it can never work twice. Cancelling the handover invalidates the code.
- Photos are stored in the database, so nothing is lost when Render redeploys, and each photo has a random unguessable URL.
- Secrets live in environment variables. The CA certificate file is excluded from Git.

---

## Project Structure

```text
food-donation-app
  backend      FastAPI application
  frontend     React application (Vite)
  README.md
```

---

## Run Locally

No external accounts are needed for local use. The default backend configuration uses SQLite.

### Prerequisites

- Python 3.12
- Node.js and npm

### 1. Start the backend

Open Command Prompt and run:

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload
```

The API documentation opens at http://127.0.0.1:8000/docs

With `DEV_MODE=true`, OTPs are printed in the backend window and shown on the verify page, so SMS and email providers are not required for testing.

### 2. Start the frontend

Open a second Command Prompt and run:

```bash
cd frontend
copy .env.example .env
npm install
npm run dev
```

The app opens at http://localhost:5173

### 3. Try the full flow

1. Sign up as a Donor and verify with the test-mode OTPs.
2. Sign up as an NGO in an incognito window.
3. Log in as the admin (credentials are set in `backend\.env`) and approve the NGO.
4. As the donor, choose **Post surplus food**. As the NGO, choose **Find food** and then **Request this food**.
5. The donor accepts, both sides chat and approve a pickup place and time.
6. The donor shows the QR code and the NGO scans it.

Camera and location work on http://localhost. On a phone, use the deployed HTTPS site.

---

## Deployment

### Database: Aiven MySQL

1. Create a free MySQL service on console.aiven.io.
2. Note the host, port, user, password and database name.
3. Download the CA certificate as `ca.pem` and place it in the `backend` folder. If you deploy from GitHub, add it to Render as a Secret File named `ca.pem`.

### Backend: Render

Create a new Web Service from the GitHub repository with these settings:

| Setting | Value |
|---|---|
| Root Directory | backend |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |

Tables are created automatically on first start. Render free services sleep after inactivity, so the first request can take about 50 seconds.

### Frontend: Vercel

Import the same repository with Root Directory set to `frontend` and the Vite framework preset. After deploying, copy the Vercel URL into `FRONTEND_URL` on Render.

### Google Maps

Create an API key in Google Cloud Console and enable the Maps JavaScript API and the Geocoding API. Restrict the key to your Vercel domain and localhost. Without a key the app still works through the current-location button, manual coordinates and Directions links.

### OTP providers

- **MSG91** sends SMS OTPs. Create an OTP template and note its Template ID. In India, SMS templates need DLT approval.
- **Brevo** sends email OTPs. Create an API key and verify a sender email address.

Keep `DEV_MODE=true` for testing only. Never use it in production.

---

## Environment Variables

### Backend (Render)

| Variable | Purpose |
|---|---|
| PYTHON_VERSION | Python version for Render (3.12.3) |
| DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME | Aiven MySQL connection |
| DB_SSL_CA | Path to the CA certificate (`ca.pem`, or the Secret File path on Render) |
| SECRET_KEY | Long random text used for signing |
| FRONTEND_URL | Deployed Vercel URL |
| DEV_MODE | `false` in production |
| ADMIN_EMAIL, ADMIN_PASSWORD | Admin login |
| MSG91_AUTH_KEY, MSG91_TEMPLATE_ID | SMS OTP |
| BREVO_API_KEY, BREVO_SENDER_EMAIL | Email OTP |

Leave `DATABASE_URL` unset in production.

### Frontend (Vercel)

| Variable | Purpose |
|---|---|
| VITE_API_URL | Deployed backend URL |
| VITE_GOOGLE_MAPS_KEY | Google Maps API key |

---

## API Documentation

Interactive API documentation is generated automatically. Open `/docs` on the backend URL to explore and test every endpoint.
