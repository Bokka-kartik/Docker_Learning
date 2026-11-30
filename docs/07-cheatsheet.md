# 04 - Cheatsheet

## Images

```bash
docker build -f Dockerfile.vercel -t docker-learning .   # build
docker images                                            # list
docker rmi docker-learning                               # remove
docker image prune                                       # drop dangling images
```

## Containers

```bash
docker run --rm -p 8080:80 docker-learning   # run, auto-delete on exit
docker run -d --name web -p 8080:80 docker-learning   # background + name
docker ps            # running
docker ps -a         # all, including stopped
docker logs -f web   # follow logs
docker exec -it web sh   # shell inside
docker stop web && docker rm web
```

## Volumes

```bash
docker volume create data
docker run -v data:/var/lib/app ...      # named volume (Docker manages it)
docker run -v "$PWD":/app ...            # bind mount (your folder)
docker volume ls
```

## Cleanup (careful, deletes things)

```bash
docker system df          # what is using space
docker system prune       # unused containers, networks, dangling images
```

## Debug order when something won't work

1. `docker ps -a` - is it running or did it exit?
2. `docker logs <name>` - why?
3. `docker exec -it <name> sh` - poke around inside.
4. `docker network inspect <net>` - are both containers on the same network?
5. Port clash? Something else already uses the host port.

---
[< Confusions and mistakes](06-confusions-and-mistakes.md)  |  [Index](README.md)
