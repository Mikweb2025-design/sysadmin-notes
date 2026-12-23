# Conflict. The container name is already in use

> Container names are unique per Docker host. A container with that name already exists, even if it is stopped or has exited.

Example:

```
docker: Error response from daemon: Conflict. The container name "/web" is already in use by container "3f1c0a9b7d2e". You have to remove (or rename) that container to be able to reuse that name.
```

## Common causes

- An earlier container with the same `--name` was only stopped, not removed; it still shows in `docker ps -a`.
- A `docker run` in a script or cron job runs repeatedly with a fixed name and without `--rm`.
- In Docker Compose `container_name` is hard-coded and an old container from another project or run blocks the name.
- A container is in a crash loop (restart policy) and keeps the name occupied.
- Two projects use the same name on the same host.

## How to check

List all containers with that name, including stopped ones:

```bash
docker ps -a --filter name=web
```

Details of the blocking container:

```bash
docker inspect -f '{{.Name}} {{.State.Status}} {{.Config.Image}}' web
```

Which Compose project does it belong to?:

```bash
docker inspect -f '{{ index .Config.Labels "com.docker.compose.project" }}' web
```

List old, exited containers:

```bash
docker ps -a --filter status=exited
```

## Fix

1. If the old container is no longer needed, remove it: `docker rm web`, or `docker rm -f web` if it is running.
2. If it should stay, rename it: `docker rename web web-old`, then start the new one.
3. To reuse the existing container, just run `docker start web` instead of `docker run` again.
4. For one-off runs use `docker run --rm --name web …` so the container is removed when it ends.
5. With Compose run `docker compose down` (optionally with `--remove-orphans`) or drop `container_name` so Compose assigns names itself.

## FAQ

**Will I lose data when I remove it?**

Data in the container filesystem, yes. Named volumes and bind mounts survive `docker rm`; anonymous volumes only survive as long as you do not pass `-v`.

**Why is the container missing from <code>docker ps</code>?**

That command only lists running containers. Stopped ones show up with `docker ps -a`, and they still block the name.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/docker-container-name-already-in-use/](https://daniele-michelin.com/en/errors/docker-container-name-already-in-use/)**
