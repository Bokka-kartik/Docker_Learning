# 03 - Docker Swarm (IN PROGRESS)

> Status: still learning. This page is a map of what to cover, not finished notes. Tick items as I go.

**One-line idea:** Compose runs containers on one machine. Swarm runs them across many machines as one cluster, and keeps them alive.

## Vocabulary

- **Node:** a machine in the cluster. *Manager* (decides) or *worker* (runs).
- **Service:** the desired state, e.g. "run 3 copies of web". (Compose "service" and Swarm "service" are close cousins.)
- **Task:** one running container of a service.
- **Overlay network:** a network that spans all nodes ([01-networking](01-networking.md)).
- **Stack:** a Compose file deployed to Swarm.

## To learn / try

- [ ] `docker swarm init` on a single machine (one-node swarm is fine for practice)
- [ ] `docker service create --replicas 3 -p 8080:80 docker-learning`
- [ ] Scale: `docker service scale <name>=5`
- [ ] Kill a container, watch Swarm replace it (self-healing)
- [ ] Rolling update: `docker service update --image ...`
- [ ] Deploy a stack: `docker stack deploy -c compose.yaml mystack`
- [ ] Overlay networks + the routing mesh
- [ ] Secrets and configs
- [ ] Compare with Kubernetes (when to pick which)

## Compose vs Swarm at a glance

| | Compose | Swarm |
|---|---|---|
| Hosts | 1 | Many |
| Self-healing | Basic restart policy | Yes, reschedules tasks |
| Scaling | Manual | `replicas` / `service scale` |
| Command | `docker compose up` | `docker stack deploy` |

---
[< .dockerignore and CI](04-dockerignore-and-ci.md)  |  [Index](README.md)  |  [Confusions and mistakes >](06-confusions-and-mistakes.md)
