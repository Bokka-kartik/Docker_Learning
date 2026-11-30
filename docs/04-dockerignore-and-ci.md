# 06 - .dockerignore and CI

## .dockerignore

**One-line idea:** like `.gitignore`, but for `docker build`. Lists files that must **not** be sent to Docker.

When you run `docker build .`, the whole folder (the "build context") is sent to the Docker engine first. Without an ignore file that includes `node_modules`, `.git`, `dist`...

- build is slower (huge context)
- host `node_modules` can leak into the image and clash with the one `npm ci` makes
- secrets like `.env` could be copied in by a careless `COPY . .`

See [`.dockerignore`](../.dockerignore) in this repo.

Note: this repo's Dockerfile only copies specific files, so it was already fairly safe. The ignore file mainly speeds up the build and protects future `COPY . .` lines.

## CI: build the image on every push

File: [`.github/workflows/docker.yml`](../.github/workflows/docker.yml)

What it does: on push/PR to `main`, build the Docker image on GitHub's runners. If the Dockerfile breaks, the check goes red.

What it does **not** do: push the image anywhere. Pushing needs a registry (Docker Hub / GHCR) plus credentials stored as repo secrets. That is the next step.

```text
git push --> GitHub Actions --> docker build --> pass/fail
```

### Next step (later): publish to GHCR

Add `docker/login-action` (using `GITHUB_TOKEN`) and set `push: true` in `docker/build-push-action`, with tags like `ghcr.io/<user>/docker-learning:latest`.

---
[< Compose](03-compose.md)  |  [Index](README.md)  |  [Swarm >](05-swarm.md)
