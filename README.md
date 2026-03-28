<div align="center">

# Placement Portal V1

A full-stack campus recruitment platform that connects students, companies, and administrators in one streamlined workflow.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Tested-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

</div>

## Overview
Placement Portal V1 is a role-based web application built to digitize the placement process in educational institutions. It enables students to discover and apply to opportunities, allows companies to publish and manage drives, and gives administrators full moderation control over users, drives, and application outcomes.

The app uses Flask blueprints, SQLAlchemy models, and server-rendered templates for fast development, clean routing, and reliable CRUD workflows.

## Core Highlights
- Role-based authentication for `admin`, `company`, and `student`
- Company approval workflow before recruiter access is granted
- Placement drive lifecycle with moderation (`pending`, `approved`, `rejected`, `closed`)
- Student eligibility checks (CGPA + department) before applying
- Resume upload support with file type and size controls
- Admin dashboard with platform-wide metrics
- Read-only role-aware JSON API endpoints under `/api/*`
- Comprehensive test suite with isolated in-memory SQLite database

## Role Features
| Role | What they can do |
|---|---|
| Admin | Approve/reject companies and drives, manage students/companies, view applications, monitor stats |
| Company | Manage company profile, create/edit/close drives, review and update applicant status |
| Student | Build profile, upload resume, browse eligible drives, apply, and track application history |

## Tech Stack
- Backend: `Flask`, `Flask-Login`, `Flask-WTF`, `Flask-SQLAlchemy`
- Database: `SQLite` (default local database)
- Frontend: `Jinja2` templates + static CSS
- Testing: `pytest` + Flask test client

## Architecture Snapshot
```mermaid
flowchart LR
    U[User] --> A[Auth Routes]
    A --> R{Role}
    R --> AD[Admin Blueprint]
    R --> CO[Company Blueprint]
    R --> ST[Student Blueprint]
    AD --> DB[(SQLite)]
    CO --> DB
    ST --> DB
    AD --> API[API Blueprint]
    API --> DB
```

## Project Structure
```text
Placement_Portal_V1/
|-- app.py
|-- config.py
|-- models.py
|-- routes/
|   |-- auth.py
|   |-- admin.py
|   |-- company.py
|   |-- student.py
|   `-- api.py
|-- templates/
|   |-- admin/
|   |-- company/
|   `-- student/
|-- static/
|   |-- css/
|   `-- uploads/resumes/
`-- tests/
```

## Quick Start
### 1) Clone and enter the project
```bash
git clone <your-repo-url>
cd Placement_Portal_V1
```

### 2) Create and activate a virtual environment
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3) Install dependencies
```bash
pip install flask flask-login flask-wtf flask-sqlalchemy werkzeug pytest
```

### 4) Run the app
```bash
python app.py
```

The app will start on `http://127.0.0.1:5000`.

## Default Admin Account
The application auto-seeds an admin user on first run:

- Username: `admin`
- Password: `admin123`

Change this in production environments.

## Testing
Run all tests with:
```bash
pytest -q
```

The tests use an in-memory SQLite database and include coverage for:
- Authentication and access guards
- Admin operations
- Company workflows
- Student workflows
- API responses
- Model behavior

## API Preview
Role-aware GET endpoints are exposed at:
- `/api/students`
- `/api/companies`
- `/api/drives`
- `/api/applications`
- `/api/stats`

Access is restricted based on the logged-in user role.

## Configuration
Key settings are defined in `config.py`:
- `SECRET_KEY`
- `SQLALCHEMY_DATABASE_URI`
- `UPLOAD_FOLDER`
- `MAX_CONTENT_LENGTH`
- `ALLOWED_EXTENSIONS`

## Security Notes
- CSRF protection is enabled for forms via `Flask-WTF`
- API blueprint is explicitly exempted from CSRF for read-only GET operations
- Login restrictions enforce active/non-blacklisted accounts
- Input validation is implemented for email, phone, and URL fields

## Roadmap Ideas
- Add pagination and sorting across list views
- Add email notifications for status updates
- Add export reports for admins
- Add Docker and CI workflow
- Introduce Alembic migrations

## License
Add your preferred license (`MIT`, `Apache-2.0`, etc.) before publishing.
