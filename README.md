# eSIM & SIM Swap Self-Service Portal

## 1. Project Overview
The **eSIM & SIM Swap Self-Service Portal** is a full-stack web application that lets mobile subscribers submit and manage SIM swap or eSIM migration requests while giving Support Administrators a review queue to approve or reject requests before line activation. Because unauthorized SIM swaps allow attackers to intercept SMS-based one-time passcodes, the portal was built around defense-in-depth security controls across the database, API middleware, and frontend layers.

---

## 2. Features & Security Objectives
### Functional Features (Full CRUD & Role Separation)
* **Role-Based Views:** Separates access between **Standard Subscribers** (`subscriber`) and **Support Administrators** (`admin`).
* **Subscriber Workflows:** Log in, submit a new SIM swap request (`physical_to_esim`, `esim_replacement`, or `device_change`), view personal swap history, inspect individual request details, and cancel `pending` requests.
* **Support Admin Workflows:** View the global queue of subscriber requests and transition pending requests to `approved` or `rejected`.

### Core Security Objectives
* **Credential Protection:** Passwords are hashed with Argon2id (`m=65536`, `t=3`, `p=4`) and never stored or logged in plaintext.
* **Stateless Authentication & Authorization:** Uses HS256-signed JSON Web Tokens (JWT) with server-side RBAC dependencies (`require_admin`) and Broken Object Level Authorization (BOLA/IDOR) ownership checks.
* **Cross-Site Request Forgery (CSRF) Defense:** Enforces a Double-Submit Cookie check (`X-CSRF-Token` header matching `csrf_token` cookie) on all state-changing HTTP methods (`POST`, `PUT`, `DELETE`, `PATCH`).
* **SQL Injection & XSS Mitigation:** Uses parameterized SQLAlchemy ORM queries exclusively, Pydantic schema validation, strict regex input rules, React JSX automatic escaping, and a strict Content Security Policy (CSP).
* **Browser & Transport Hardening:** Attaches `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy` headers on every HTTP response.

---

## 3. Project Structure
```text
secure_web_application/
├── .github/
│   └── workflows/
│       └── sast-ci.yml                 # Automated Full-Stack SAST & DAST CI/CD Pipeline
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── deps.py                 # JWT authentication & RBAC dependencies (get_current_user, require_admin)
│   │   │   └── v1/
│   │   │       └── endpoints.py        # Login, subscriber CRUD, BOLA checks & admin queue routes
│   │   ├── core/
│   │   │   └── security.py             # Argon2id password verification & HS256 JWT creation
│   │   ├── db/
│   │   │   └── session.py              # SQLAlchemy engine & PostgreSQL session setup
│   │   ├── middleware/
│   │   │   └── security_middleware.py  # SecurityHeadersMiddleware & CSRFProtectionMiddleware
│   │   ├── models/
│   │   │   └── entities.py             # SQLAlchemy ORM models (User, SimSwapRequest) & Enums
│   │   └── main.py                     # FastAPI app initialization, CORS & middleware registration
│   ├── tests/
│   │   └── test_dast_security.py       # Automated backend DAST suite (pytest + httpx)
│   ├── pyproject.toml                  # Ruff SAST configuration (flake8-bandit 'S' rules)
│   ├── requirements.txt                # Backend Python dependencies
│   └── seed_passwords.py               # Utility script to seed Argon2id test account hashes
├── frontend/
│   ├── public/
│   │   └── index.html                  # HTML5 root template
│   ├── src/
│   │   ├── services/
│   │   │   └── api.js                  # Axios client with Bearer JWT & X-CSRF-Token interceptors
│   │   ├── App.jsx                     # Role-based UI views, PrimeReact tables & input validation
│   │   └── index.js                    # React 18 entry point
│   ├── tests/
│   │   └── dast_frontend.test.mjs      # Automated frontend DAST suite (node:test)
│   ├── .eslintrc.js                    # ESLint + eslint-plugin-security configuration
│   └── package.json                    # Frontend Node dependencies
└── docs/                               # SSDLC phase documentation & architecture diagrams
```

---

## 4. Setup & Installation Instructions

### Prerequisites
* **Python 3.13+**
* **Node.js 20+** and `npm`
* **PostgreSQL 15+** running locally on `127.0.0.1:5432`

### Step 1: Initialize PostgreSQL Database
Create the `telecom_db` database and schema using the DDL statements in `docs/06_development_01_db_creation.md` (`users`, `sim_swap_requests`, and `audit_logs` tables along with `user_role`, `request_status`, and `swap_type` enum types).

### Step 2: Configure & Start the Backend (FastAPI)
```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Set environment variables (adjust DB_PASSWORD to match your local PostgreSQL instance)
$env:DB_PASSWORD="YourPostgresPassword"
$env:JWT_SECRET_KEY="replace-with-a-strong-random-secret"

# Seed valid Argon2id hashes for the test accounts
python seed_passwords.py

# Start the FastAPI server
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Step 3: Configure & Start the Frontend (React)
Open a second terminal in the repository root:
```powershell
cd frontend
npm install
npm start
```
The frontend runs at `http://localhost:3000` and communicates with the backend API at `http://127.0.0.1:8000/api/v1`.

---

## 5. Usage Guidelines
### Default Test Accounts
| Role | Email | Password |
| :--- | :--- | :--- |
| **Standard Subscriber** | `subscriber@telecom.com` | `UserPassword123!` |
| **Support Administrator** | `admin@telecom.com` | `AdminPassword123!` |

### Walkthrough
1. **Subscriber Flow:** Open `http://localhost:3000` and sign in with `subscriber@telecom.com`. Submit a SIM swap request using an Irish E.164 phone number (e.g., `+353871234567`), a 19-digit ICCID (e.g., `8935300000000000001`), a swap type, and a reason. Your request appears in **My SIM Swap History** with status `pending`, where you can inspect or cancel it.
2. **Administrator Flow:** Log out and sign in with `admin@telecom.com`. The UI switches to the **Global SIM Swap Request Queue**, allowing you to review subscriber submissions across the system and click **Approve** or **Reject**.

---

## 6. Security Improvements Summary
* **Password Hashing (`backend/app/core/security.py`):** Uses `argon2-cffi` (`m=65536`, `t=3`, `p=4`) instead of fast cryptographic hashes to protect stored credentials against offline brute-force attacks.
* **Double-Submit Anti-CSRF (`backend/app/middleware/security_middleware.py` & `frontend/src/services/api.js`):** Issues a `csrf_token` cookie on login and blocks any state-changing request (`POST`, `PUT`, `DELETE`, `PATCH`) that lacks a matching `X-CSRF-Token` header.
* **RBAC & BOLA/IDOR Checks (`backend/app/api/deps.py` & `endpoints.py`):** Enforces `require_admin` on administrative routes and verifies `req.user_id == current_user.id` before returning or modifying individual swap requests.
* **Parameterized ORM Queries (`backend/app/api/v1/endpoints.py`):** Uses SQLAlchemy ORM filters across all database operations, preventing SQL injection.
* **Security Headers & Strict CORS (`backend/app/main.py` & `security_middleware.py`):** Restricts cross-origin requests to `http://localhost:3000` and appends `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`, `Referrer-Policy`, and `Content-Security-Policy` headers.
* **Input Validation & XSS Prevention (`frontend/src/App.jsx` & Pydantic schemas):** Validates phone numbers (`^\+353[0-9]{8,9}$`) and ICCIDs on both client and server while relying on React JSX auto-escaping to prevent DOM-based XSS.

---

## 7. Testing Process
### Static Application Security Testing (SAST)
* **Backend (Ruff):** Configured in `backend/pyproject.toml` with `flake8-bandit` (`S`) rules to check for hardcoded secrets (`S105`), weak hashes (`S303`), and SQL injection patterns (`S608`).
  ```powershell
  cd backend
  ruff check --select S app/
  ```
* **Frontend (ESLint):** Configured in `frontend/.eslintrc.js` with `eslint-plugin-security` and `eslint-plugin-react` (`react/no-danger`, `react/jsx-no-target-blank`, `security/detect-object-injection`). Intentionally insecure test snippets were introduced, caught by ESLint, and remediated before achieving zero errors and zero warnings.
  ```powershell
  cd frontend
  npx eslint src/ --ext .js,.jsx
  ```

### Dynamic Application Security Testing (DAST)
With PostgreSQL, FastAPI (`127.0.0.1:8000`), and React (`localhost:3000`) running locally:
* **Backend DAST (`pytest` + `httpx`):** Verifies SQLi login bypass rejection (`DAST-01`), missing CSRF header blocking (`DAST-02`), subscriber RBAC blocking on admin endpoints (`DAST-03`), BOLA/IDOR unauthorized record protection (`DAST-04`), and mandatory HTTP security headers (`DAST-05`).
  ```powershell
  cd backend
  pytest -v tests/test_dast_security.py
  ```
* **Frontend DAST (`node:test`):** Probes live SPA rendering without stack trace leaks (`FE-DAST-01`), protection of `/.env` and `/.git/config` (`FE-DAST-02`), reflected XSS immunity (`FE-DAST-03`), and CORS preflight origin enforcement (`FE-DAST-04`).
  ```powershell
  cd frontend
  node --test tests/dast_frontend.test.mjs
  ```

### Continuous Integration (GitHub Actions)
Every push and pull request triggers `.github/workflows/sast-ci.yml` (**Full-Stack SAST & DAST Security Audit**), which runs Ruff SAST, ESLint SAST, provisions an isolated `postgres:15` container, seeds test accounts, boots both servers, and executes both DAST suites automatically.

---

## 8. Contributions & References
* **Author:** Mohammad Ahad Khan — National College of Ireland (MSc in Cybersecurity, Secure Web Development).
* **Frameworks & Security Libraries:** FastAPI, SQLAlchemy, Pydantic, `argon2-cffi`, `python-jose`, PostgreSQL 15, React 18, PrimeReact, Axios, Ruff, and ESLint (`eslint-plugin-security`).
* **Security Standards Referenced:** OWASP Top 10, OWASP API Security Top 10, OWASP Application Security Verification Standard (ASVS), OWASP Cheat Sheet Series, and NIST SP 800-218 (SSDF).