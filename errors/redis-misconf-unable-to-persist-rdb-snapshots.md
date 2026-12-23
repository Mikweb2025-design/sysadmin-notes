# MISCONF Redis is configured to save RDB snapshots, but it's currently unable to persist to disk.

> Redis tried to write its RDB snapshot to disk, the background save failed, and because `stop-writes-on-bgsave-error` is on, Redis now rejects every write command until a save succeeds again. Reads still work. The error is a protection against silently losing data.

Example:

```
(error) MISCONF Redis is configured to save RDB snapshots, but it's currently unable to persist to disk. Commands that may modify the data set are disabled, because this instance is configured to report errors during writes if RDB snapshotting fails (stop-writes-on-bgsave-error option). Please check the Redis logs for details about the RDB error.
# Failed opening the temp RDB file temp-1234.rdb (in server root dir /var/lib/redis) for saving: Permission denied
```

## Common causes

- The disk or partition holding the Redis data directory is full, or out of inodes. Saving needs room for a complete new RDB file next to the old one.
- The directory is not writable for the user Redis runs as, or the filesystem is mounted read-only. Systemd hardening such as `ProtectSystem` can also make a custom directory read-only for the service.
- The background save forks the process and the fork fails with `Cannot allocate memory`, typical on small servers with `vm.overcommit_memory = 0` and a large dataset.
- Storage problems underneath: an unavailable network mount, a missing Docker volume, or a disk with I/O errors.
- The configured `dir` or `dbfilename` does not exist or points to a wrong path after a config change.

## How to check

Status of the last background save:

```bash
redis-cli INFO persistence | grep -E 'rdb_last_bgsave_status|rdb_last_save_time|rdb_changes_since_last_save'
```

Cause in the Redis log:

```bash
journalctl -u redis-server -u redis --since '1 day ago' --no-pager | grep -iE 'save|rdb|fork|permission|no space' | tail -n 20
```

Data directory: owner, free space and inodes:

```bash
d=$(redis-cli CONFIG GET dir | tail -n 1); ls -ld "$d"; df -h "$d"; df -i "$d"
```

Memory overcommit setting (1 is recommended for Redis):

```bash
sysctl vm.overcommit_memory
```

## Fix

1. Find the real cause first. The Redis log and `INFO persistence` (`rdb_last_bgsave_status:err`) name it, usually in a line like `Failed opening the temp RDB file` or `Can't save in background: fork`.
2. Disk full: free space or inodes (old logs, old dumps) or enlarge the volume. Leave room for roughly one extra copy of the dataset.
3. Permissions: make the data directory writable for the Redis user, for example `chown redis:redis /var/lib/redis`, and check the systemd unit if you use a custom directory.
4. Fork fails: set `sysctl -w vm.overcommit_memory=1` and make it permanent in `/etc/sysctl.d/99-redis.conf` with `vm.overcommit_memory = 1`. This is what the Redis documentation recommends. Also keep memory free for the child process.
5. Check the result with `redis-cli BGSAVE` and `INFO persistence`. Once `rdb_last_bgsave_status` is `ok`, writes work again by themselves.
6. Only as a last resort for a pure cache, `redis-cli CONFIG SET stop-writes-on-bgsave-error no` lets writes through while saving fails. It hides the problem and risks data loss if persistence matters, so turn it back on after the repair.

## FAQ

**Do I lose data when MISCONF appears?**

Data already in memory stays, and reads still work. What is at risk is everything written since the last successful save if Redis restarts now. That is why Redis stops accepting writes instead of continuing silently.

**Is it safe to just restart Redis?**

Not as a first step. If the save keeps failing, a restart loads the old RDB file and discards everything newer. Fix the cause and get a successful `BGSAVE` before any restart.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/redis-misconf-unable-to-persist-rdb-snapshots/](https://daniele-michelin.com/en/errors/redis-misconf-unable-to-persist-rdb-snapshots/)**
