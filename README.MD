<div align="center">

# 📊 Telegram-API-Parser

**Queue a public Telegram channel, name a window in days, get ER, CPV and CPM back.**

![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2%2B-092E20?style=for-the-badge&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-REST%20API-A30000?style=for-the-badge&logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-Redis-37814A?style=for-the-badge&logo=celery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge&logo=gnu&logoColor=white)

[Features](#-features) · [Architecture](#-architecture) · [Project Structure](#-project-structure) · [Quick Start](#-quick-start) · [API](#-api-reference) · [Formulas](#-metric-formulas) · [Configuration](#-configuration) · [License](#-license)

</div>

---

## 📑 Table of Contents

- [⚡ Features](#-features)
- [🗺 Architecture](#-architecture)
- [📂 Project Structure](#-project-structure)
- [🚀 Quick Start](#-quick-start)
- [🔌 API Reference](#-api-reference)
- [🧮 Metric Formulas](#-metric-formulas)
- [⚙ Configuration](#-configuration)
- [🐳 Image Build & CI](#-image-build--ci)
- [📄 License](#-license)

---

## ⚡ Features

- **Asynchronous by contract.** `POST` creates an `AnalysisTask` row, hands it to Celery over Redis and answers `202 Accepted` with the Celery task id. The HTTP request never waits for Telegram.
- **Real post data, not estimates.** Telethon iterates the channel's own message history for the requested window; views come from each message and reactions are summed over every reaction type the post received.
- **Window in days, 1 to 90.** `days_to_analyze` defaults to 30 and is validated by the serializer; the worker stops iterating at the first message older than the cutoff.
- **Three ad metrics out of one run.** `ER`, `CPV` and `CPM` are computed from the collected posts, the channel's subscriber count and the post `price` you pass in.
- **Persistent, pollable results.** Every task is stored in PostgreSQL with a `PENDING → PROGRESS → SUCCESS / FAILURE` lifecycle, a JSON result payload and an `error_message` for failures.
- **Django admin included.** `AnalysisTask` is registered with status filters, search over `channel_username`/`task_id` and read-only result fields.
- **Docker-first runtime.** `daphne` serves ASGI for the API, a separate Celery worker runs the analysis, and PostgreSQL plus Redis come from the same compose file.

---

## 🗺 Architecture

```mermaid
flowchart LR
    C[Client] -->|POST /api/analyzer/analyze/| V[DRF CreateAnalysisView]
    V --> S[CreateChannelAnalysisSerializer]
    V -->|row: PENDING| DB[(PostgreSQL)]
    V -->|delay task_db_id| Q[(Redis broker)]
    V -->|202 task_id| C

    Q --> W[Celery worker]
    W -->|status: PROGRESS| DB
    W --> T[TelegramService / Telethon]
    T -->|GetFullChannelRequest| TG[Telegram API]
    T -->|iter_messages in window| TG
    TG -->|views, reactions| T
    T --> F[calculate_channel_metrics]
    F -->|status: SUCCESS + result JSON| DB

    C -->|GET /api/analyzer/tasks/{task_id}/| R[DRF TaskStatusView]
    R --> DB
    R -->|task_id, status, result| C
```

**Request flow, in order:**

1. `POST /api/analyzer/analyze/` with `channel_username`, `days_to_analyze` and `price`.
2. The serializer validates the payload: `days_to_analyze` must be between 1 and 90, `price` defaults to `1000.0`.
3. A row is written with status `PENDING`; `analyze_channel_task.delay(task_db_id=...)` pushes the job to Redis.
4. The view stores the Celery id in `task_id` and returns `202 {"task_id": "..."}`.
5. The worker flips the row to `PROGRESS` and publishes Celery progress metadata.
6. `TelegramService` opens the Telethon session, resolves the channel, reads `participants_count` via `GetFullChannelRequest`, then iterates messages back to `now - days`.
7. Posts without views are skipped; reactions are summed; the window ends at the first older message.
8. `calculate_channel_metrics` produces the aggregate block and the row becomes `SUCCESS` with the JSON result, or `FAILURE` with `error_message`.
9. `GET /api/analyzer/tasks/<task_id>/` returns the stored row, so polling is a plain database read.

---

## 📂 Project Structure

```text
Telegram-API-Parser/
├── manage.py                        # Django entrypoint
├── project/
│   ├── settings.py                  # env-driven settings: DB, Redis, Telegram, static
│   ├── urls.py                      # /admin/ and /api/
│   ├── celery_app.py                # Celery app, autodiscovers apps/*/tasks.py
│   ├── asgi.py                      # served by daphne in the app container
│   └── wsgi.py
├── apps/
│   └── analyzer/
│       ├── models.py                # AnalysisTask + status choices
│       ├── serializers.py           # create/response contracts, 1–90 day validation
│       ├── views.py                 # CreateAPIView and RetrieveAPIView
│       ├── urls.py                  # /analyzer/analyze/ and /analyzer/tasks/<task_id>/
│       ├── tasks.py                 # Celery task, status transitions, retries
│       ├── services.py              # Telethon client, channel lookup, post iteration
│       ├── formulas.py              # ER / CPV / CPM math and rounding
│       ├── admin.py                 # AnalysisTask admin registration
│       ├── management/commands/createsession.py   # interactive Telethon login
│       └── migrations/0001_initial.py
├── Dockerfile                       # python:3.9-slim, dependencies, source copy
├── docker-compose.yml               # db + redis + app + worker
├── requirements.txt
├── .github/workflows/docker-image.yml   # build and push the image to Docker Hub
└── LICENSE                          # GNU GPL v3.0
```

---

## 🚀 Quick Start

**Prerequisites:** Docker with the Compose plugin, and Telegram API credentials from [my.telegram.org](https://my.telegram.org) (*API development tools* → `api_id`, `api_hash`).

### 1. Clone the repository

```bash
git clone https://github.com/4q4r/Telegram-API-Parser.git
cd Telegram-API-Parser
```

### 2. Create `.env`

The repository ships no `.env` file; create one next to `docker-compose.yml`. Values below are placeholders — replace every one of them.

```ini
SECRET_KEY=YOUR_DJANGO_SECRET_KEY
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1

POSTGRES_DB=telegram_parser_db
POSTGRES_USER=YOUR_DB_USER
POSTGRES_PASSWORD=YOUR_DB_PASSWORD
DATABASE_URL=postgres://YOUR_DB_USER:YOUR_DB_PASSWORD@db:5432/telegram_parser_db

REDIS_URL=redis://redis:6379/0

TELEGRAM_API_ID=YOUR_API_ID
TELEGRAM_API_HASH=YOUR_API_HASH
TELEGRAM_SESSION_FILE=/app/session/telegram_session
TELEGRAM_SYSTEM_VERSION=4.16.30-vxCUSTOM
```

`TELEGRAM_SESSION_FILE` must live inside the `telegram_session` volume, which both `app` and `worker` mount at `/app/session/`.

### 3. Authorize the Telegram session (once)

```bash
docker compose run --rm -it app python manage.py createsession
```

The command prints the session path, asks for the phone number, the login code and — when 2FA is enabled — the cloud password. Re-running it on an authorized session exits without touching anything. The interactive prompt requires a TTY; without one the command fails with an explicit message telling you to use `-it`.

### 4. Start the stack

```bash
docker compose up --build -d
```

This starts four services: `db` (PostgreSQL 13), `redis` (Redis 6.2), `app` (`daphne` on port 8000) and `worker` (`celery -A project.celery_app worker`).

### 5. Apply migrations

```bash
docker compose exec app python manage.py migrate
```

### 6. Collect static files for the admin UI

```bash
docker compose exec app python manage.py collectstatic --no-input
docker compose restart app
```

Settings use WhiteNoise's compressed manifest storage: the stored manifest must exist at runtime, so the admin UI has no static assets until `collectstatic` has run.

The API is then reachable at `http://localhost:8000/api/` and the admin at `http://localhost:8000/admin/`.

---

## 🔌 API Reference

### `POST /api/analyzer/analyze/`

Creates the task and enqueues the job.

| Field | Type | Required | Default | Notes |
| :-- | :-- | :-- | :-- | :-- |
| `channel_username` | string | yes | — | Public channel username, max 100 characters (e.g. `durov`) |
| `days_to_analyze` | integer | no | `30` | Window in days, validated range 1–90 |
| `price` | float | no | `1000.0` | Post price used for CPV and CPM |

```bash
curl -X POST http://localhost:8000/api/analyzer/analyze/ \
  -H "Content-Type: application/json" \
  -d '{"channel_username": "durov", "days_to_analyze": 30, "price": 50000.0}'
```

```json
{
  "task_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef"
}
```

The response is `202 Accepted` and carries the Celery task id. Persist it — it is the key for the next endpoint.

### `GET /api/analyzer/tasks/<task_id>/`

Returns the stored task row: status, input parameters and, once finished, the result.

```bash
curl http://localhost:8000/api/analyzer/tasks/a1b2c3d4-e5f6-7890-1234-567890abcdef/
```

```json
{
  "task_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "status": "SUCCESS",
  "channel_username": "durov",
  "days_to_analyze": 30,
  "price": 50000.0,
  "result": {
    "channel_info": {
      "username": "durov",
      "subscribers": 1784967,
      "posts_analyzed": 15,
      "period_days": 30,
      "price_used": 50000.0
    },
    "calculated_metrics": {
      "avg_views": 685331,
      "avg_reactions": 39501.7,
      "total_views": 10279965,
      "total_reactions": 592525,
      "er_percent": 2.21,
      "cpv": 0.07,
      "cpm": 72.96
    }
  },
  "error_message": null,
  "created_at": "2023-10-27T10:00:00Z",
  "updated_at": "2023-10-27T10:02:15Z"
}
```

`result` is `null` until the worker finishes. An unknown `task_id` returns `404`.

| Status | Meaning |
| :-- | :-- |
| `PENDING` | Row created, job queued |
| `PROGRESS` | Worker is collecting posts or computing metrics |
| `SUCCESS` | `result` is populated |
| `FAILURE` | `error_message` holds the exception text; a private or unknown channel lands here |

Two worker behaviours worth knowing:

- If the task row is not visible yet when the worker picks the job up, the task retries itself up to **5 times**, **3 seconds** apart.
- A channel that cannot be resolved (`ChannelPrivateError`, `UsernameNotOccupiedError`) fails with an explicit `"Channel '<name>' not found or is private"` message; a failure to read `participants_count` does not fail the run — subscribers fall back to `0`, which zeroes `ER`.

---

## 🧮 Metric Formulas

All formulas operate on the posts collected inside the requested window (`posts_data`), the channel's subscriber count and the `price` you supplied.

| Metric | Formula | Rounding |
| :-- | :-- | :-- |
| `avg_views` | `total_views / posts_count` | integer |
| `avg_reactions` | `total_reactions / posts_count` | 1 decimal |
| `er_percent` | `avg_reactions / subscribers × 100` | 2 decimals |
| `cpv` | `price / avg_views` | 4 decimals |
| `cpm` | `cpv × 1000` | 2 decimals |

Guard rails baked into `calculate_channel_metrics`:

- **No posts in the window** → every field is `0` / `0.0`; the task still succeeds.
- **`subscribers == 0`** → `er_percent` is `0.0` instead of a division error.
- **`avg_views == 0`** → `cpv` and `cpm` are `0.0`.
- A post counts as collected only if it reports `views`; a post with no reactions contributes `0` reactions.

---

## ⚙ Configuration

Settings are read from `.env` through `django-environ`; nothing is hardcoded in `settings.py`.

| Variable | Required | Default | Purpose |
| :-- | :-- | :-- | :-- |
| `SECRET_KEY` | yes | — | Django secret key |
| `DEBUG` | no | `False` | Parsed as a boolean by `django-environ` |
| `ALLOWED_HOSTS` | no | `localhost,127.0.0.1` | Comma-separated host list |
| `DATABASE_URL` | yes | — | PostgreSQL DSN, consumed by `env.db()` |
| `REDIS_URL` | yes | — | Celery broker **and** result backend |
| `TELEGRAM_API_ID` | yes | — | Telegram application id |
| `TELEGRAM_API_HASH` | yes | — | Telegram application hash |
| `TELEGRAM_SESSION_FILE` | yes | — | Telethon session path; keep it on the `telegram_session` volume |
| `TELEGRAM_SYSTEM_VERSION` | yes | — | Client `system_version` reported to Telegram |
| `POSTGRES_DB` | compose | — | Database name for the `db` service |
| `POSTGRES_USER` | compose | — | Database user for the `db` service |
| `POSTGRES_PASSWORD` | compose | — | Database password for the `db` service |

Runtime facts that follow from the settings:

- `TIME_ZONE` is `UTC` with `USE_TZ` enabled, so stored timestamps are timezone-aware.
- Database writes run inside atomic requests (`ATOMIC_REQUESTS = True`).
- Static files use WhiteNoise's `CompressedManifestStaticFilesStorage` with `STATIC_ROOT = staticfiles/`.

---

## 🐳 Image Build & CI

- The `Dockerfile` is a single-stage `python:3.9-slim` build: install `requirements.txt`, copy the source, expose port `8000`. It defines no `CMD` — `docker-compose.yml` supplies both commands (`daphne` for `app`, `celery` for `worker`).
- `.github/workflows/docker-image.yml` runs on every push to `main` and on manual dispatch. It logs in to Docker Hub with the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets and pushes two tags: `latest` and the commit SHA.

---

## 📄 License

Released under the **GNU General Public License v3.0**. The full text is in [LICENSE](LICENSE).
