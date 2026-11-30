# Docker Learning Lab

A hands-on Docker learning project demonstrating how to containerize a React + Vite application using a multi-stage build and Nginx.

## Overview

This project is a practical learning repo focused on Docker fundamentals. It takes a small React frontend, builds it for production, and then serves the generated static files through Nginx inside a container.

The goal is to understand the full container workflow:

- package the app
- build a production artifact
- run it in a lightweight container
- expose the app on a mapped port

## Features & Concepts

- React 19 + Vite frontend
- Multi-stage Docker build
- Production build optimization
- Nginx serving the built app
- Container port mapping
- Local Docker workflow
- Vercel deployment configuration

## Docker Workflow

```text
React + Vite source
        ↓
Node build stage
        ↓
npm install + npm run build
        ↓
Production dist output
        ↓
Nginx runtime stage
        ↓
Container running on port 80
        ↓
Host port mapped to localhost:8080
```

This repository demonstrates the key Docker idea that the build and runtime environments can be separated:

- Stage 1: a Node image installs dependencies and creates the production bundle
- Stage 2: a lightweight Nginx image serves that final built output
- Result: the final container does not need Node.js installed at runtime

## Learning Progress

Read this first if you are coming back after a long time. Notes live in [`docs/`](docs/), so no need to dig through code.

| # | Topic | Status | Notes |
|---|---|---|---|
| 1 | Images, containers, Dockerfile | Done | this README |
| 2 | Multi-stage build + Nginx | Done | [`Dockerfile.vercel`](Dockerfile.vercel) |
| 3 | Port mapping (`-p host:container`) | Done | [01-networking](docs/01-networking.md) |
| 4 | Networks (bridge, user-defined, DNS by name) | Done | [01-networking](docs/01-networking.md) |
| 5 | Docker Compose | Done | [02-compose](docs/02-compose.md), [`compose.yaml`](compose.yaml) |
| 6 | Docker Swarm | In progress | [03-swarm](docs/03-swarm.md) |
| 7 | Volumes / persistence | Todo | [04-cheatsheet](docs/04-cheatsheet.md) |
| 8 | Healthchecks, env vars, secrets | Todo | |
| 9 | Image size and security (alpine, non-root, `.dockerignore`) | Todo | |
| 10 | CI: build and push image (GitHub Actions) | Todo | |
| 11 | Kubernetes intro | Todo | |

Quick commands: [04-cheatsheet](docs/04-cheatsheet.md)

## Project Structure

```text
Docker_Learning/
├── docs/
│   ├── 01-networking.md
│   ├── 02-compose.md
│   ├── 03-swarm.md
│   └── 04-cheatsheet.md
├── src/
│   ├── App.jsx
│   ├── App.css
│   └── index.css
├── public/
├── index.html
├── vite.config.js
├── eslint.config.js
├── package.json
├── package-lock.json
├── Dockerfile.vercel
├── compose.yaml
├── vercel.json
├── README.md
└── .gitignore
```

## Local Development

### Prerequisites

- Node.js 22 or newer
- npm

### Start the app locally

```bash
npm install
npm run dev
```

Then open the local Vite URL shown in the terminal, typically:

```text
http://localhost:5173
```

### Production build check

```bash
npm run build
npm run lint
```

> This project does not define `npm run start` because it is designed as a Vite frontend. Use `npm run dev` for local development and `npm run build` for production output.

## Run with Docker

The repository includes a Docker configuration in `Dockerfile.vercel`.

### Build the image

```bash
docker build -f Dockerfile.vercel -t docker-learning .
```

### Run the container

```bash
docker run --rm -p 8080:80 docker-learning
```

Then visit:

```text
http://localhost:8080
```

### Or with Compose

```bash
docker compose up --build
```

Same result, one command. Details in [docs/02-compose.md](docs/02-compose.md).

The `-p 8080:80` flag maps:

- host port: `8080`
- container port: `80`

This means traffic sent to your local machine on port 8080 is forwarded to the container's Nginx server.

## Deployment

This project is also configured for Vercel deployment via `vercel.json`.

Typical Vercel settings:

```text
Framework preset: Vite
Build command: npm run build
Output directory: dist
Install command: npm install
```

Vercel deploys the static build directly, while the Docker setup is mainly useful for learning how a frontend can be containerized locally or in a container host environment.

## Why This Repo Matters

This project is a good example of containerization basics for a frontend app. It teaches a practical workflow that many developers use when moving from local development to deployment:

- build a frontend app
- create an optimized production bundle
- serve it with Nginx
- run the app in a container

## Author

GitHub: [Bokka-kartik](https://github.com/Bokka-kartik)
