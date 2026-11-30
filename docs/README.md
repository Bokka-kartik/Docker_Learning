# Docker Learning Docs

Notes from learning Docker, written so I can re-read them in the future without opening any code.
Read in order the first time. Afterwards, jump straight to what you need.

## Reading order

| # | Page | Answers |
|---|---|---|
| 00 | [How it fits together](00-how-it-fits-together.md) | Dockerfile vs image vs container. Where does my app live? |
| 01 | [Networking](01-networking.md) | How containers talk. Why `localhost` is different. Port mapping. |
| 02 | [Volumes](02-volumes.md) | How data survives when a container is removed. |
| 03 | [Compose](03-compose.md) | Run many containers from one YAML file. |
| 04 | [.dockerignore and CI](04-dockerignore-and-ci.md) | Faster, safer builds. Auto-build on GitHub. |
| 05 | [Swarm](05-swarm.md) | Running across many machines. **In progress.** |
| 06 | [Confusions and mistakes](06-confusions-and-mistakes.md) | Where I got stuck and what fixed it. |
| 07 | [Cheatsheet](07-cheatsheet.md) | Commands I reach for most. |

## Which page do I need?

- "Something doesn't connect" -> [01](01-networking.md), then [06](06-confusions-and-mistakes.md)
- "My data disappeared" -> [02](02-volumes.md)
- "What was that command?" -> [07](07-cheatsheet.md)
- "Why is the Dockerfile written like this?" -> [00](00-how-it-fits-together.md)

## Glossary

| Term | Plain meaning |
|---|---|
| **Dockerfile** | Text recipe describing how to build an image |
| **Image** | Read-only packaged snapshot (app + dependencies). Made by `docker build` |
| **Container** | A running instance of an image. Made by `docker run` |
| **Layer** | One cached step of an image build (one Dockerfile instruction) |
| **Multi-stage build** | Build in one image, copy only the result into a small final image |
| **Registry** | Server that stores images (Docker Hub, GHCR) |
| **Build context** | The folder sent to Docker on `docker build .` |
| **Port mapping** | `-p HOST:CONTAINER`, publishes a container port on the host |
| **Bridge network** | Private virtual network on one host |
| **Volume** | Storage managed by Docker that outlives containers |
| **Bind mount** | A host folder mounted into a container |
| **Compose** | Tool to define and run multi-container apps on one host |
| **Service** | One container definition in Compose (or Swarm) |
| **Swarm** | Docker's built-in clustering across several hosts |
| **Overlay network** | Network spanning several hosts (Swarm) |

## Page template (for new notes)

1. One-line idea
2. Why it exists
3. Minimal example to try
4. Commands
5. Gotchas
6. Prev / Index / Next links at the bottom
