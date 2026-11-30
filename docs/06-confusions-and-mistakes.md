# 07 - Confusions and mistakes (read this when stuck)

Honest list of what tripped me up while learning, with the answer that finally made it click. Add new ones at the bottom.

## 1. "Why is `localhost` different inside Docker?"

`localhost` always means **"this machine"**, and every container is its own machine.

```text
My laptop:        localhost = my laptop
Container A:      localhost = container A itself
Container B:      localhost = container B itself
```

So:
- Browser on my laptop -> `localhost:8080` works, because `-p 8080:80` publishes the container's port to my laptop.
- Container A calling `localhost:3000` looks for something **inside A**, not in B. It fails.
- Fix: put both on a user-defined network (or use Compose) and call by name: `http://api:3000`.
- To reach something on the host from a container, use `host.docker.internal` (Docker Desktop).

Details: [01-networking](01-networking.md).

## 2. "Dockerfile, then image, then container. Why three steps? Where does my app actually live?"

Dockerfile = recipe, image = frozen result, container = running copy. Paths like `/app` exist **inside** the image, not on my laptop.

Details: [00-how-it-fits-together](00-how-it-fits-together.md).

## 3. "I mapped a port but can't connect"

Checklist:
- Order is `-p HOST:CONTAINER`. I swapped them once.
- The app inside must listen on `0.0.0.0`, not `127.0.0.1`, or the mapping can't reach it. (Nginx already does this.)
- `EXPOSE` alone opens nothing.
- Host port already used by something else.

## 4. "My data vanished"

Removing a container deletes its filesystem. Use a volume: [02-volumes](02-volumes.md).

## 5. "`docker compose` vs `docker-compose`"

Hyphen = old v1. Space = current v2. Same idea.

## 6. "Containers on the default network can't find each other by name"

Name resolution only works on **user-defined** networks. Compose makes one for you automatically.

## 7. "My code change didn't show up"

The image is a snapshot. After editing code: rebuild (`docker compose up --build`) or use a bind mount in development.

## 8. Windows shell quirk (not Docker)

My bash profile runs `fnm` on every `cd`, which prints an error and makes `cd x && command` stop early. Run commands from the repo folder directly instead of chaining after `cd`.

---

### Template for new entries

```text
## N. "<what confused me>"
Cause:
Fix:
Link to the related note:
```

---
[< Swarm](05-swarm.md)  |  [Index](README.md)  |  [Cheatsheet >](07-cheatsheet.md)
