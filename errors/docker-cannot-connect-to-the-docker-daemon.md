# Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?

> The Docker client cannot reach the daemon through the Unix socket. Either `dockerd` is not running or the client is looking in the wrong place.

Example:

```
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
```

## Common causes

- The Docker service is not started or exited after an error, for instance because of a broken `/etc/docker/daemon.json`.
- Docker Desktop is not running (macOS, Windows) or the Linux VM behind it has not come up yet.
- `DOCKER_HOST` or a Docker context points to another socket or host that is unreachable.
- With rootless Docker the socket lives under `$XDG_RUNTIME_DIR/docker.sock`, but the client looks at the default path.
- The socket `/var/run/docker.sock` does not exist because the service has not finished starting after boot.

## How to check

Service status:

```bash
systemctl status docker --no-pager | head -n 15
```

Latest daemon log lines:

```bash
journalctl -u docker -n 50 --no-pager
```

Does the socket exist and who owns it?:

```bash
ls -l /var/run/docker.sock
```

Check the active context and DOCKER_HOST:

```bash
docker context ls; env | grep -i '^DOCKER'
```

## Fix

1. Start the service and enable it permanently: `sudo systemctl enable --now docker`.
2. If it will not start, read the cause in the journal. If `daemon.json` is broken, check it with `python3 -m json.tool /etc/docker/daemon.json` and fix it.
3. Remove a stray variable with `unset DOCKER_HOST` and switch back to the local daemon via `docker context use default`.
4. On macOS or Windows, start Docker Desktop and wait until it shows as running.
5. If you get "permission denied" instead, the daemon is there but the user is not in the `docker` group: `sudo usermod -aG docker $USER`, then log in again.

## FAQ

**How does this differ from "permission denied"?**

With "Cannot connect … Is the docker daemon running?" the daemon or socket is unreachable. With "permission denied while trying to connect" the socket exists but the user may not use it.

**Is <code>sudo docker</code> a good fix?**

It is a valid test: if it works with sudo, the daemon runs and only the group membership is missing. Long-term the `docker` group is more convenient but effectively grants the user root rights.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/docker-cannot-connect-to-the-docker-daemon/](https://daniele-michelin.com/en/errors/docker-cannot-connect-to-the-docker-daemon/)**
