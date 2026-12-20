# Videoflix – Backend

Django REST API for **Videoflix**, a Netflix-like video streaming platform.
Users register with email confirmation, log in via JWT stored in HTTP-only cookies
and stream videos via **HLS** in 480p, 720p and 1080p.
Uploaded videos are converted with **FFmpeg** in the background (**Django RQ**),
**Redis** is used as cache and job queue, **PostgreSQL** as database.
The whole backend runs in **Docker** containers.

The frontend is provided by the Developer Akademie and is **not** part of this repository.

## Tech stack

- Python 3.12, Django 5.2, Django REST Framework
- JWT authentication with HTTP-only cookies (`djangorestframework-simplejwt`, token blacklist)
- PostgreSQL 17
- Redis 7 (cache via `django-redis`, job queue via `django-rq`)
- FFmpeg (HLS conversion and thumbnails)
- Gunicorn + WhiteNoise
- Docker / Docker Compose

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose)
- The Videoflix frontend from the Developer Akademie, served e.g. with VS Code Live Server

FFmpeg, PostgreSQL and Redis do not need to be installed locally – they run inside the containers.

## Quick start

```bash
git clone https://github.com/ChrisNo86/videoflix.git
cd videoflix

cp .env.template .env        # Windows: copy .env.template .env
# edit .env: at least SECRET_KEY, DB_PASSWORD, DJANGO_SUPERUSER_PASSWORD (and email settings)

docker compose up --build
```

Starting the containers automatically:

1. waits for PostgreSQL,
2. runs `collectstatic` and `migrate`,
3. creates the superuser from `DJANGO_SUPERUSER_*` (if it does not exist yet),
4. starts Gunicorn on `http://127.0.0.1:8000` and a separate RQ worker container.

| URL | Description |
| --- | --- |
| `http://127.0.0.1:8000/api/` | REST API |
| `http://127.0.0.1:8000/admin/` | Django admin (upload videos here) |
| `http://127.0.0.1:8000/django-rq/` | RQ dashboard (queue and jobs, staff only) |

Stop with `Ctrl+C` or `docker compose down`. Add `-v` to also delete database and media volumes.

### Containers

| Service | Description |
| --- | --- |
| `db` | PostgreSQL |
| `redis` | Redis (cache + RQ queue) |
| `web` | Django / Gunicorn, runs `backend.entrypoint.sh` |
| `worker` | `python manage.py rqworker default` – HLS conversion and email sending |

## Frontend

Serve the frontend on **`http://127.0.0.1:5500`** (VS Code Live Server: open `index.html`).
Use `127.0.0.1`, not `localhost`, so frontend and backend share the same host and the
auth cookies are sent. The allowed origins are configured with `FRONTEND_ORIGINS`;
links in emails point to `FRONTEND_URL`.

## Environment variables

All variables are documented in `.env.template`.

| Variable | Description |
| --- | --- |
| `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS` | Django basics |
| `DJANGO_SUPERUSER_USERNAME/EMAIL/PASSWORD` | Superuser created on start |
| `FRONTEND_URL`, `FRONTEND_ORIGINS` | Frontend address for email links and CORS |
| `AUTH_COOKIE_SECURE`, `AUTH_COOKIE_SAMESITE` | Cookie flags (`Secure` only behind HTTPS) |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | PostgreSQL |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_DB` | Redis |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `EMAIL_USE_TLS`, `EMAIL_USE_SSL`, `DEFAULT_FROM_EMAIL` | SMTP |

### Email

Activation and password reset emails are sent by the RQ worker via SMTP.
If `EMAIL_HOST` is empty, Django's console backend is used and the complete email
(including the activation / reset link) is printed to the worker log:

```bash
docker compose logs -f worker
```

For real emails enter the SMTP data of your mail provider in `.env`.
With Gmail you need an app password (`EMAIL_HOST=smtp.gmail.com`, `EMAIL_PORT=587`, `EMAIL_USE_TLS=True`).

## Uploading videos

1. Log in to `http://127.0.0.1:8000/admin/` with the superuser.
2. **Videos → Add**: title, description, category (genre) and the video file.
   A thumbnail is optional – if empty, a frame of the video is used.
3. After saving, the worker converts the video to HLS (480p, 720p, 1080p) and
   creates the thumbnail. When finished, `is_converted` is set and the video
   appears in the frontend. Progress: `docker compose logs -f worker`.

Deleting a video removes the original file, the thumbnail and all HLS files.

## API endpoints

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/register/` | Register (`email`, `password`, `confirmed_password`); account stays inactive, activation email is sent |
| GET | `/api/activate/<uidb64>/<token>/` | Activate the account (link from the email, opened via the frontend) |
| POST | `/api/login/` | Login (`email`, `password`); sets `access_token` and `refresh_token` HTTP-only cookies |
| POST | `/api/logout/` | Blacklists the refresh token and deletes both cookies |
| POST | `/api/token/refresh/` | New `access_token` cookie from the `refresh_token` cookie |
| POST | `/api/password_reset/` | Sends a reset email (same response whether the account exists or not) |
| POST | `/api/password_confirm/<uidb64>/<token>/` | Sets the new password (`new_password`, `confirm_password`) |

Error messages for registration and login are intentionally generic
("Please check your input and try again.").

### Videos (JWT cookie required)

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/video/` | All converted videos, newest first (cached in Redis) |
| GET | `/api/video/<movie_id>/<resolution>/index.m3u8` | HLS playlist (`480p`, `720p`, `1080p`) |
| GET | `/api/video/<movie_id>/<resolution>/<segment>/` | HLS segment (`000.ts`, …) |

## Project structure

```
core/                Settings, root URLs
auth_app/
  api/               Serializers, views, URLs (auth endpoints)
  authentication.py  Cookie based JWT authentication
  tokens.py          Single-use activation token
  tasks.py           RQ jobs: activation and password reset emails
  utils.py           Cookie, token and link helpers
  templates/emails/  HTML + text email templates
  assets/logo.png    Logo embedded in the emails
video_app/
  api/               Serializers, views, URLs (video list, HLS files)
  models.py          Video model
  signals.py         Starts the conversion, deletes files, clears the cache
  tasks.py           RQ job: HLS conversion and thumbnail
  utils.py           FFmpeg commands, file paths, cache helpers
backend.Dockerfile, backend.entrypoint.sh, docker-compose.yml, .env.template
```

## Tests

```bash
docker compose exec web python manage.py test
```

The tests use the real PostgreSQL, Redis and FFmpeg inside the container and
run the RQ jobs synchronously (including a real HLS conversion of a generated test video).

## Notes

- The frontend used with this backend was provided by the Developer Akademie.
- Line endings: `backend.entrypoint.sh` must use LF; `.gitattributes` enforces this on checkout.
