# 05 - Volumes (persisting data)

**One-line idea:** a container's own filesystem disappears when the container is **removed**. A volume lives outside the container, so the data survives.

## The problem

```bash
docker run -d --name db postgres      # write some data in it
docker rm -f db                       # container removed -> its data is GONE
```

- `docker stop` keeps the container (and data) around; it can be started again.
- `docker rm` (or `--rm` on exit, or `compose down`) deletes the container **and** its writable layer.
- Images are read-only, so they never hold your runtime data.

## The fix: 3 storage options

| Type | Syntax | Who manages it | Use for |
|---|---|---|---|
| **Named volume** | `-v mydata:/var/lib/app` | Docker | Databases, anything to persist |
| **Bind mount** | `-v "$PWD":/app` | You (a real folder) | Live-editing code in dev |
| **tmpfs** | `--tmpfs /tmp` | RAM, not disk | Temporary secrets/scratch |

## Try it (proves persistence)

```bash
docker volume create mydata
docker run --rm -v mydata:/data alpine sh -c "echo hello > /data/note.txt"   # container is deleted after
docker run --rm -v mydata:/data alpine cat /data/note.txt                    # new container, still prints: hello
```

## In Compose ([03-compose](03-compose.md))

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    volumes:
      - dbdata:/var/lib/postgresql/data   # named volume -> container path

volumes:
  dbdata:        # declared here so Compose creates and tracks it
```

`docker compose down` keeps `dbdata`. `docker compose down -v` deletes it.

## Commands

```bash
docker volume ls
docker volume inspect mydata    # where it lives on the host
docker volume rm mydata
docker volume prune             # remove unused volumes (deletes data!)
```

## Gotchas

- A volume stays after the container is gone until **you** remove it. Unused ones pile up.
- Bind mounts on Windows can be slow and have path/permission quirks.
- A bind mount hides whatever the image had at that path.
- This repo's app is static files, so it needs no volume. Volumes matter once there's a database or uploads.

---
[< Networking](01-networking.md)  |  [Index](README.md)  |  [Compose >](03-compose.md)
