# Copilot / AI Agent Instructions for KhanaKhajana

This file contains focused, actionable knowledge for AI coding agents to be immediately productive in this Django codebase.

Summary
- Project type: Django 5.1 web app with three primary apps: `home`, `adminapp`, `driver`.
- Async tasks: Celery is configured in [KhanaKhajana/celery.py](KhanaKhajana/celery.py#L1-L200) and uses autodiscovery for app tasks.
- Payments & comms: Razorpay (keys in settings), Twilio (credentials via env), and SMTP email (via `python-decouple` env keys).

Important files & places to inspect
- Settings & configuration: [KhanaKhajana/settings.py](KhanaKhajana/settings.py#L1-L300) — environment-driven secrets (EMAIL_USER, EMAIL_PASS, TWILIO, etc.), SQLite default DB, `STATIC_ROOT`, `MEDIA_ROOT`.
- URL routing: [KhanaKhajana/urls.py](KhanaKhajana/urls.py#L1-L100) — app entry points: `home`, `adminapp`, `driver`.
- Celery tasks: [KhanaKhajana/celery.py](KhanaKhajana/celery.py#L1-L200) — example tasks (`send_driver_email`, `send_otp_sms_async`).
- App layouts: `home/`, `adminapp/`, `driver/` — templates live under `templates/` and each app has its own templates directory (`templates/home`, `templates/adminapp`, `templates/driver`).
- Containerization: `Dockerfile` config for building and running the site (Python 3.11 base). See `Dockerfile`.
- Dependencies: `requirements.txt` (Python 3.11-compatible packages).

How to run locally (developer quick commands)
- Activate venv (Windows):
  - `env\Scripts\Activate.ps1` (or `env\Scripts\activate.bat` in cmd)
- Install deps: `pip install -r requirements.txt`
- DB migrations & admin:
  - `python manage.py migrate`
  - `python manage.py createsuperuser`
- Run dev server: `python manage.py runserver` (default port 8000)
- Collect static for production-like checks: `python manage.py collectstatic --noinput`
- Run tests: `python manage.py test`

Celery / background workers
- Celery is initialized by [KhanaKhajana/celery.py](KhanaKhajana/celery.py#L1-L200). The project does not set a broker URL in settings; set a broker via env, e.g.:
  - `export CELERY_BROKER_URL=redis://redis:6379/0` (or windows equivalent)
- Start a worker:
  - `celery -A KhanaKhajana worker --loglevel=info`
- Tasks are discovered automatically by app `tasks.py` modules; search each app for `@shared_task` or `@app.task`.

Secrets & environment variables
- `KhanaKhajana/settings.py` uses `python-decouple` for these keys: `EMAIL_USER`, `EMAIL_PASS`, `ACCOUNT_SID`, `AUTH_TOKEN`, `PHONE_NUMBER`.
- Razorpay keys are present in `settings.py` as `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` (rotate for production).
- Do not hardcode secrets; prefer `.env` or CI secrets and ensure `.env` is excluded from VCS.

Docker / container notes
- `Dockerfile` uses Python 3.11 slim and exposes `8000`; the container command runs `python manage.py runserver 0.0.0.0:8000`.
- Build & run example:
  - `docker build -t khanakhajana .`
  - `docker run -p 8000:8000 -e EMAIL_USER=... -e EMAIL_PASS=... khanakhajana`

Project-specific conventions & patterns
- Authentication: uses `django-allauth` (see `INSTALLED_APPS` in settings). Login/redirect flow is configured (`LOGIN_REDIRECT_URL`, `ACCOUNT_*` settings).
- Templates: global templates directory is `templates/` (set in `TEMPLATES[0]['DIRS']`), app templates live under `templates/<app>/`.
- Static/media: `STATIC_ROOT` => `staticfiles`, `MEDIA_ROOT` => `media` (user-uploaded images under `media/images/` subfolders).
- Third-party integrations: Razorpay (payments), Twilio (SMS), SMTP mail — check `home.utils` for helper functions (e.g., `send_otp_via_sms`).

Code search tips (useful queries)
- Find views: `grep -R "def .*view" -n home adminapp driver` or search for `def .*dashboard`.
- Find Celery tasks: `grep -R "@app.task\|@shared_task" -n .`
- Find payment and SMS hooks: `grep -R "razorpay\|send_otp\|twilio" -n .`

When editing code be cautious about
- Replacing or exposing keys in `KhanaKhajana/settings.py` — many secrets read from env variables.
- DB changes: project uses SQLite by default; migrations are kept in each app's `migrations/`.
- Celery broker/backing store is environment-specific — tests and CI may expect a broker.

If you need more context
- Ask to inspect specific app modules (`home/views.py`, `adminapp/views.py`, `driver/views.py`) and template flows for sample endpoints to modify.

---
If any section is unclear or you want extra examples (e.g., sample `.env`, CI commands, or how to run Celery + Django together in Docker Compose), tell me which area to expand.
