# 00 - Dockerfile -> Image -> Container (why that order?)

The confusing part: **three different things** with similar names. Think of cooking.

| Thing | Analogy | Is it running? | Made by |
|---|---|---|---|
| **Dockerfile** | Recipe (text file) | No, just text | You |
| **Image** | Frozen, packaged meal | No, read-only snapshot | `docker build` reads the Dockerfile |
| **Container** | The meal being served and eaten | Yes | `docker run` starts an image |

## Why not just run the Dockerfile?

Because the Dockerfile is only instructions. Building turns it into an image once; then you can start **many containers from the same image**, anywhere (your laptop, a server, CI) and get the same result.

```text
Dockerfile --docker build--> Image --docker run--> Container (your app is running here)
   (recipe)                 (frozen)                  (live, has its own filesystem + network)
```

## Where does my app "live"?

Follow `Dockerfile.vercel` line by line:

```text
FROM node:22-alpine AS build    start from a base image that has Node
WORKDIR /app                    make /app *inside the image* and work there
COPY package*.json ./           copy files from MY machine -> /app in the image
RUN npm ci                      run a command at BUILD time (installs deps into the image)
COPY src ./src
RUN npm run build               produces /app/dist inside the image

FROM nginx:alpine               NEW stage: fresh small image with Nginx
COPY --from=build /app/dist /usr/share/nginx/html    take only the built files from stage 1
CMD ["nginx", "-g", "daemon off;"]                   what runs when a CONTAINER starts
```

Key points:
- The paths (`/app`, `/usr/share/nginx/html`) are **inside the image/container**, not on my laptop. The container has its own private filesystem.
- `RUN` happens at **build** time. `CMD` happens at **run** time.
- Each instruction makes a **layer**. Unchanged layers are cached, which is why we `COPY package*.json` and `npm ci` *before* copying `src`: editing code doesn't redo the install.
- Stage 1 (Node) is thrown away. Only the `dist` output reaches the final image, so the final image is small and has no Node.

## Mental model for commands

```bash
docker build -t docker-learning .      # Dockerfile -> image
docker images                          # list images
docker run -p 8080:80 docker-learning  # image -> container
docker ps                              # list containers
```

One image, many containers:

```bash
docker run -d -p 8081:80 docker-learning
docker run -d -p 8082:80 docker-learning   # same image, second independent container
```

---
[Index](README.md)  |  [Networking >](01-networking.md)
