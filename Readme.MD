# CareerLoop — Multi-Container Django + React Job Portal

This repository contains a Job Portal application with a Django REST API backend and a React frontend. The backend exposes endpoints for authentication, company management, job postings, applications, and seeker profiles; the frontend connects to these APIs using an axios instance in `frontend/src/services/_axiosInstance.js`.

**Contents**
- `backend/` — Django REST API, models, views, and admin.
- `frontend/` — React + Vite app, components, and services.
- `docker/` — Dockerfiles for the two services and multi-container setup (`docker-compose.yml` at repo root).

**Quick Start**

- Backend (Windows PowerShell):

```powershell
cd backend
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
setx DJANGO_SETTINGS_MODULE config.settings
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 0.0.0.0:8000
```

- Frontend (from repository root):

```powershell
cd frontend
npm install
npm run dev
```

Or use `docker-compose up --build` to start both services (ensure ports don't conflict and Docker is installed).

**API Reference (summary)**

Base URL: `http://<HOST>:<PORT>/api/`

- Auth (`api/auth/`)
	- `POST api/auth/register/` — Register a new user. Body: `username`, `email`, `password`, `role` (`job_seeker|company|admin`), `first_name`, `last_name`.
	- `POST api/auth/login/` — Custom login; returns `{ access, refresh, user }`.
	- `POST api/auth/token/` and `POST api/auth/token/refresh/` — Simple JWT token obtain/refresh.
	- `POST api/auth/logout/` — Blacklist refresh token. Body: `{ "refresh": "..." }`.
	- `GET api/auth/user/` — Get current authenticated user.
	- `PATCH api/auth/user/update/` — Partial update for the authenticated user.

- Company (`api/company/`)
	- `GET/POST api/company/companies/` — List or create companies.
	- `GET/PATCH/DELETE api/company/companies/<id>/` — Manage specific company.
	- `GET api/company/user-company/` — Get company for authenticated company user.
	- `PATCH api/company/user-company/` — Update authenticated user's company profile.
	- `GET api/company/company-jobs/` — Jobs posted by the authenticated company.
	- `PATCH api/company/company-jobs/<job_id>/` — Update job owned by company.
	- `GET/POST api/company/jobs/` and `GET/PATCH/DELETE api/company/jobs/<id>/` — List/create/manage jobs. Supports query params: `min_salary`, `max_salary`, search, filters, ordering.
	- `GET/POST api/company/applications/` — List or create applications. `POST` body: `{ job, resume, cover_letter }`.
	- `GET api/company/applications/list_by_job/?jobID=<id>` — Company-only list by job.
	- `GET api/company/applications/filter_applications/?jobID=<id>&status=<status|all>` — Company-only filtered list.

- Seeker (`api/seeker/`)
	- `GET/POST api/seeker/profile/` and `GET/PATCH/DELETE api/seeker/profile/<id>/` — Manage seeker profiles.
	- `GET/PATCH api/seeker/profile/my_profile/` — Custom action: get/patch authenticated user's profile (supports multipart for `profile_photo`).
	- `GET/POST api/seeker/resume/` and `GET/PATCH/DELETE api/seeker/resume/<id>/` — Manage resumes (file uploads use `multipart/form-data`).
	- `GET/POST api/seeker/experience/` and `GET/PATCH/DELETE api/seeker/experience/<id>/` — Manage experience entries (dates in `YYYY-MM` format).

- Admin (`api/admin/`)
	- `GET api/admin/dashboard/` — Aggregated counts for job_seekers, companies, jobs, applications.
	- `GET api/admin/job-seekers/` — Paginated job seeker list.
	- `GET api/admin/companies/` — Companies list.
	- `PATCH api/admin/company-approval/` — Approve/deactivate company. Body: `{ company_id, is_active }`.
	- `GET api/admin/jobs/` and `GET api/admin/applications/` — Admin lists for jobs and applications.

Authentication: use header `Authorization: Bearer <access_token>` for protected endpoints.

File uploads: set `Content-Type: multipart/form-data` for endpoints that accept files (`resume`, `profile_photo`, application resume upload).

Examples (curl)

Login:

```bash
curl -X POST "http://localhost:8000/api/auth/login/" -H "Content-Type: application/json" \
	-d '{"username":"alice","password":"password123"}'
```

Get current user:

```bash
curl -H "Authorization: Bearer <access_token>" "http://localhost:8000/api/auth/user/"
```

Apply for a job (example):

```bash
curl -X POST "http://localhost:8000/api/company/applications/" \
	-H "Authorization: Bearer <access_token>" \
	-H "Content-Type: application/json" \
	-d '{"job": 12, "resume": 5, "cover_letter":"I am interested."}'
```

Notes
- Custom user model: `account.models.CustomUser` extends `AbstractUser` and adds a `role` field.
- Company must be approved (`is_active`) by an admin before posting jobs.
- Application uniqueness is enforced: one application per job per applicant.
- Frontend uses `frontend/src/services/_axiosInstance.js` with base `http://192.168.56.14/api/` in the current code — update when running locally if needed.

Want next?
- I can generate a more detailed `backend/ReadMe.md` documenting request/response JSON for each endpoint, or
- create a repository root `README.md` badge + docker-compose usage and env examples, or
- run the dev servers and test a couple endpoints (I can run commands if you allow).

