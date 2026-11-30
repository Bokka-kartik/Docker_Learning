# 02 - Docker Compose

**One-line idea:** describe your whole multi-container app in one YAML file, then start/stop it with a single command.

## Why it exists

Without Compose, running an app + database means typing this by hand every time:

```bash
docker network create appnet
docker volume create dbdata
docker run -d --name db --network appnet -v dbdata:/var/lib/postgresql/data -e POSTGRES_PASSWORD=pw postgres
docker run -d --name web --network appnet -p 8080:80 docker-learning
```

With Compose that becomes `docker compose up`. The file is also living documentation of how the app is wired.

## This repo's file: [`compose.yaml`](../compose.yaml)

```yaml
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.vercel
    image: docker-learning
    ports:
      - "8080:80"
    restart: unless-stopped
```

Maps 1:1 to what I did manually:
`docker build -f Dockerfile.vercel -t docker-learning .` + `docker run -p 8080:80 docker-learning`.

## Anatomy of a compose file

| Key | Meaning |
|---|---|
| `services` | Each entry = one container definition |
| `build` / `image` | Build from a Dockerfile, or pull a ready image |
| `ports` | `host:container` mapping |
| `environment` / `env_file` | Env vars |
| `volumes` | Persist data or mount code |
| `networks` | Which networks the service joins |
| `depends_on` | Start order (not "ready" order, unless paired with `healthcheck`) |

## Networking in Compose (ties to [01-networking](01-networking.md))

Compose automatically creates **one user-defined bridge network per project**. Every service joins it and is reachable **by service name**.

```yaml
services:
  web:
    build: .
    ports: ["8080:80"]
    environment:
      API_URL: http://api:3000     # "api" = the service name below
  api:
    image: my-api
    # no ports: needed, only web talks to it
```

## Commands

```bash
docker compose up                # start (foreground)
docker compose up -d --build     # start in background, rebuild images
docker compose ps                # what's running
docker compose logs -f web       # follow logs of one service
docker compose exec web sh       # shell into a running service
docker compose down              # stop + remove containers and network
docker compose down -v           # ...and delete named volumes too (data loss!)
```

## Gotchas

- `depends_on` only waits for the container to *start*, not for the app inside to be *ready*.
- `down -v` deletes volumes. Don't run it on a database you care about.
- Old syntax was `docker-compose` (hyphen, v1). Current is `docker compose` (space, v2).
- Compose = **single host**. For many hosts, see [05-swarm.md](05-swarm.md).

---
[< Volumes](02-volumes.md)  |  [Index](README.md)  |  [.dockerignore and CI >](04-dockerignore-and-ci.md)
