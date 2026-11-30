# 01 - Docker Networking

**One-line idea:** containers are isolated by default. Networks decide who can talk to whom, and by what name.

## The 4 drivers worth knowing

| Driver | What it does | Use when |
|---|---|---|
| `bridge` (default) | Private virtual LAN on your machine. Containers get internal IPs. | Single host, most things |
| `host` | Container shares the host's network. No port mapping needed. | Max speed / debugging (Linux only) |
| `none` | No network at all. | Fully isolated jobs |
| `overlay` | Spans multiple hosts. | Swarm (see [05-swarm.md](05-swarm.md)) |

## Default bridge vs user-defined bridge (the important bit)

- **Default `bridge`:** containers reach each other by **IP only**. IPs change on restart. Painful.
- **User-defined bridge:** containers reach each other by **container/service name** (built-in DNS). This is what you want.

```bash
docker network create mynet
docker run -d --name api --network mynet some-api-image
docker run -it --network mynet alpine ping api      # works: name -> IP via Docker DNS
```

## Ports: `-p` vs `EXPOSE`

- `EXPOSE 80` in a Dockerfile = **documentation only**. Opens nothing.
- `-p 8080:80` = real rule: **host** port 8080 -> **container** port 80.
- Container-to-container on the same network does **not** need `-p`. Use the container port directly (`http://api:80`).

```text
Browser --> localhost:8080 --(-p 8080:80)--> [ nginx container :80 ]
```

## Commands I use

```bash
docker network ls                      # list networks
docker network inspect mynet           # see attached containers + IPs
docker network create mynet            # make a user-defined bridge
docker network connect mynet <ctr>     # attach a running container
docker network disconnect mynet <ctr>
docker network rm mynet
```

## Gotchas

- `localhost` **inside** a container means the container itself, not your laptop. Use the service name instead.
- Name-based DNS only works on **user-defined** networks, not the default bridge.
- Two containers on different networks cannot see each other until you attach both to a shared one.

---
[< How it fits together](00-how-it-fits-together.md)  |  [Index](README.md)  |  [Volumes >](02-volumes.md)
