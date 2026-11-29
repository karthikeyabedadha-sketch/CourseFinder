# CourseFinder

CourseFinder is a course discovery web application built as a CS50x final project. It helps learners explore, filter, and compare external online courses in one place. CourseFinder links to providers; it does not host lessons or issue certificates.

## CourseFinder - Project Demonstration

[![Watch the CourseFinder project demonstration](https://img.youtube.com/vi/rBjtqtashD0/maxresdefault.jpg)](https://youtu.be/rBjtqtashD0)

[Watch the demonstration on YouTube](https://youtu.be/rBjtqtashD0)

## Project Overview

Online learning options are spread across many provider websites, making it difficult to compare topics, level, language, format, pricing, and other details. CourseFinder provides a searchable catalogue with course information and editorial context, helping learners narrow down options before visiting the original provider.

The catalogue is moderated: new and imported course records move through review states, and only published courses appear in public discovery pages and the public API. Course details link to the provider's official page so learners can verify current information there.

## Key Features

- Browse published courses by category and provider, with course detail pages and links to the official course site.
- Search and filter by keyword, category, provider, free or paid pricing, difficulty, language, minimum user rating, featured status, and underrated status.
- Sort course results and navigate paginated listings.
- View course metadata, skills, learning outcomes, verified information indicators, approved editorial notes, and approved user reviews.
- Register and sign in, manage a profile and password, save courses to a personal library, and submit course suggestions for review.
- Write, edit, and delete a course review; report a course or review for moderation.
- Use the Owner Studio to manage courses and their draft, pending review, approved, published, and archived states; manage categories, providers, users, reviews, reports, suggestions, and contact messages; and view moderation activity.
- Import courses from CSV with validation and a preview before creating draft records; export course data to CSV.
- Generate editable, rule-based course content suggestions in Owner Studio. This assistant runs within the application, uses no external AI service, and does not approve or publish content.
- Query read-only catalogue data through a versioned JSON API, including a health endpoint at `/api/v1/health`.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Application | Python 3.12, Flask 3 |
| Forms and security | Flask-WTF, WTForms, Werkzeug, Flask-Limiter |
| Configuration | python-dotenv |
| Data storage | SQLite local store or Supabase (PostgreSQL, Supabase Auth, and PostgREST client) |
| User interface | Jinja templates, HTML, CSS, and JavaScript |
| Production serving | Gunicorn; Docker image based on `python:3.12-slim` |
| Automated tests | pytest |

Dependencies and pinned versions are listed in [`requirements.txt`](requirements.txt).

## Application Architecture

The Flask application factory in `app/__init__.py` loads configuration, initializes CSRF protection and rate limiting, creates the selected data store, and registers route blueprints. `wsgi.py` exposes the application as `wsgi:app` for Gunicorn and supports local development startup.

Route blueprints divide the web application into public catalogue pages, authentication, signed-in account features, the Owner Studio, and the JSON API. Jinja templates render pages; static CSS and JavaScript provide the client-side presentation and interactions. Forms are defined in `app/forms.py`.

The store factory in `app/store/factory.py` selects either `LocalStore` (SQLite) or `SupabaseStore` based on `DATA_BACKEND`. Both stores implement the data operations used by the routes, keeping application workflows separate from backend-specific persistence. The rule-based content assistant is implemented in `app/ai_assistant.py` and does not call a hosted model.

## Database Design

For local development, the application can use SQLite at `instance/coursefinder.db`. For a hosted database, it can use Supabase. Before selecting the Supabase backend, apply [`supabase/schema.sql`](supabase/schema.sql) in the Supabase SQL editor.

The schema includes:

- `courses`, `categories`, and `providers` for the public catalogue and editorial workflow.
- `profiles` linked to Supabase Auth users, plus `saved_courses` for a learner's library.
- `reviews` with pending, approved, and rejected moderation states.
- `course_submissions`, `reports`, and `contact_messages` for user feedback and moderation queues.
- `course_admin_notes`, `moderation_actions`, `import_batches`, and `owner_sessions` for administration and audit workflows.

Row Level Security is enabled in the supplied schema. Public read policies expose active categories, providers, published courses, and approved reviews. The Flask server uses the configured Supabase keys for its data operations; keep the service-role key server-side and never commit it. Database triggers enforce that new courses start as drafts and that a course must be approved before publication. The store factory requires `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY` when `DATA_BACKEND=supabase`.

## Project Structure

```text
CourseFinder/
|-- app/
|   |-- blueprints/          # Public, auth, account, admin, and API routes
|   |-- static/              # CSS, JavaScript, and upload location
|   |-- store/               # SQLite and Supabase persistence implementations
|   |-- templates/           # Jinja pages and shared partials
|   |-- __init__.py          # Flask application factory and extensions
|   |-- ai_assistant.py      # In-app rule-based content suggestions
|   |-- config.py            # Environment-backed application settings
|   `-- forms.py             # WTForms definitions
|-- scripts/                 # Owner provisioning, admin promotion, and migration tools
|-- supabase/schema.sql      # Supabase tables, policies, and workflow trigger
|-- tests/                   # pytest suite
|-- .env.example             # Configuration template (no live credentials)
|-- Dockerfile               # Production container configuration
|-- PROGRESS.md              # Development and verification notes
|-- requirements.txt         # Python dependencies
`-- wsgi.py                  # Flask/Gunicorn entry point
```

## Installation and Setup

### Prerequisites

- Windows with Python 3.12 available as `python` (or `py`) and Git installed.
- Git Bash, used below for shell commands.
- For Supabase mode, a Supabase project with the schema applied. Alternatively, use the local SQLite backend.

### Clone and install

Run these commands in Git Bash from the directory where you want the project:

```bash
git clone https://github.com/karthikeyabedadha-sketch/CourseFinder.git
cd CourseFinder
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
```

Open `.env` in an editor and set strong, private values for the secrets described below. `.env` is ignored by Git. Never paste live credentials into source files or commit them.

### Choose a database backend

**Supabase:** Keep `DATA_BACKEND=supabase` and fill in the three Supabase settings in `.env`. Apply `supabase/schema.sql` to the Supabase project first. The application fails to start in Supabase mode if any required Supabase setting is missing.

**Local SQLite:** Set `DATA_BACKEND=local` in `.env`. SQLite is stored at `instance/coursefinder.db` by default. Set `SEED_SAMPLE_COURSES=true` if you want the included sample records loaded as drafts for Owner Studio review; they are not automatically published.

## Environment Variables

Use `.env.example` as the configuration reference. Its values are placeholders, not usable credentials.

| Variable | Purpose |
| --- | --- |
| `FLASK_ENV` | Selects development or production behavior. Production enables secure session cookies and requires a strong `SECRET_KEY`. |
| `SECRET_KEY` | Flask session signing key; use a private random value of at least 32 characters in production. |
| `OWNER_ACCESS_SECRET` | Secret used to unlock Owner Studio; use a separate private value of at least 16 characters. |
| `ADMIN_SETUP_TOKEN` | Separate token used by the admin promotion utility. |
| `DATA_BACKEND` | `local` for SQLite or `supabase` for Supabase. |
| `DATABASE_PATH` | SQLite database path when using the local backend; defaults to `instance/coursefinder.db`. |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Supabase project settings required by the Supabase backend. The service-role key must remain private and server-side. |
| `SEED_SAMPLE_COURSES` | When enabled for local storage, loads sample records as drafts. Defaults to false in configuration. |
| `PUBLIC_BASE_URL` | Canonical public application URL used for links and auth flows. |
| `TRUSTED_PROXY_COUNT` | Number of trusted reverse proxies in front of the app; leave at `0` when directly accessed. |
| `RATELIMIT_STORAGE_URI` | Flask-Limiter storage URI; defaults to in-memory storage. Use shared storage when deploying multiple workers. |
| `SUPPORT_EMAIL` | Optional support contact value. |
| `HOST`, `PORT` | Optional host and port for `python wsgi.py`; defaults are `127.0.0.1` and `5000`. |

Do not commit `.env`, database files, or credentials. The repository's `.gitignore` excludes these local files while allowing `.env.example`.

## Running the Application

With the virtual environment activated and `.env` configured, start the development server from the project directory:

```bash
python wsgi.py
```

By default, open <http://127.0.0.1:5000>. The development server only enables Flask debug mode when `FLASK_ENV=development`.

To serve the application with Gunicorn in a Unix-like environment or container:

```bash
gunicorn --workers 2 --threads 4 --timeout 120 --bind 0.0.0.0:${PORT:-8080} wsgi:app
```

The Dockerfile uses this Gunicorn command, defaults the container port to `8080`, and runs the process as a non-root user.

## Testing

From the project directory with dependencies installed, run the existing pytest suite:

```bash
pytest -q
```

The tests use temporary SQLite databases and Flask's test client. `PROGRESS.md` records a latest reported full-suite result of 63 passing tests (dated 2026-11-10); test results may change as the repository changes.

## Deployment

The repository includes a Dockerfile for production container builds. It installs `requirements.txt`, copies the Flask application and WSGI entry point, runs Gunicorn on `0.0.0.0` using the platform-provided `PORT` (default `8080`), and uses a non-root runtime account.

Set production environment variables through the hosting platform's secret/configuration manager. Production requires a strong `SECRET_KEY`; Supabase deployment also requires the URL, anon key, and service-role key, with the database schema installed. Configure `PUBLIC_BASE_URL`, `TRUSTED_PROXY_COUNT`, and shared `RATELIMIT_STORAGE_URI` for the actual host and proxy topology. No production hosting provider or public domain is configured in this repository, so deployment to a live service is not documented as complete.

## Future Improvements

Potential follow-up work, separate from the features currently implemented:

- Add richer course comparison and personalized recommendation tools.
- Expand catalogue coverage and provide more frequent verification of provider details.
- Improve mobile usability and accessibility through additional user testing.
- Add administrative analytics and moderation reporting.
- Configure and document a live hosting environment with shared rate-limit storage where needed.

## Author and Credits

**Karthikeya Bedadha** - CourseFinder was developed as a final project for Harvard University's CS50x: Introduction to Computer Science.

- [GitHub repository](https://github.com/karthikeyabedadha-sketch/CourseFinder)
- [CS50x](https://cs50.harvard.edu/x/)
- [Flask](https://flask.palletsprojects.com/)
- [Supabase](https://supabase.com/docs)
