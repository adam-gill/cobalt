# Self-Hosting Cobalt

This guide covers running the cobalt web frontend (Caddy) and API together using Docker Compose.

## Requirements

- [Docker](https://docs.docker.com/engine/install/)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2+)
- Git (the API reads `.git` for version info)

---

## Setup

### 1. Create your `.env` file

```bash
touch .env
```

Then open `.env` and set your values:

```env
# URL your browser uses to reach the API
API_URL=http://localhost:9000
WEB_DEFAULT_API=http://localhost:9000

# CORS — open by default, restrict for production (see below)
CORS_WILDCARD=1
```

> `WEB_DEFAULT_API` is baked into the web frontend at build time. It must be the URL your **browser** uses to reach the API — not an internal Docker hostname.

### 2. Build and start

```bash
docker compose up --build -d
```

- Web frontend: http://localhost
- API: http://localhost:9000

---

## Production / Custom Domain

Update `.env` with your real URLs before building:

```env
API_URL=https://api.example.com
WEB_DEFAULT_API=https://api.example.com

CORS_WILDCARD=0
CORS_URL=https://cobalt.example.com
```

Then build and start:

```bash
docker compose up --build -d
```

> Because `WEB_DEFAULT_API` is compiled into the static site, you must rebuild the `web` image any time this value changes.

---

## Common Commands

**View logs:**
```bash
docker compose logs -f
# single service:
docker compose logs -f api
docker compose logs -f web
```

**Stop:**
```bash
docker compose down
```

**Rebuild after a config or code change:**
```bash
docker compose up --build -d
# or rebuild a single service:
docker compose up --build web -d
docker compose up --build api -d
```

**Full reset (removes volumes):**
```bash
docker compose down -v
```

---

## Optional: Cookie Authentication

Some services (e.g. YouTube) work better with authenticated cookies.

1. Create `cookies.json` in the project root — see [`docs/examples/cookies.example.json`](docs/examples/cookies.example.json) for the format.
2. Add to `.env`:
    ```env
    COOKIE_PATH=/cookies.json
    ```
3. Uncomment the `volumes` block under the `api` service in `docker-compose.yml`:
    ```yaml
    volumes:
        - ./cookies.json:/cookies.json
    ```

---

## Optional: YouTube poToken / visitor_data

To improve YouTube reliability, uncomment the `yt-session-generator` service in `docker-compose.yml` and add to `.env`:

```env
YOUTUBE_SESSION_SERVER=http://yt-session-generator:8080/
```

---

## All `.env` Variables

| Variable | Default | Description |
|---|---|---|
| `API_URL` | *(required)* | Public URL of the API. Required for tunnels to work. |
| `WEB_DEFAULT_API` | *(required)* | API URL baked into the web build. |
| `CORS_WILDCARD` | `1` | `1` = allow all origins, `0` = restrict to `CORS_URL`. |
| `CORS_URL` | — | Web frontend origin. Required when `CORS_WILDCARD=0`. |
| `COOKIE_PATH` | — | Path to `cookies.json` inside the container. |

For a full list of API-level variables see [`docs/api-env-variables.md`](docs/api-env-variables.md).
