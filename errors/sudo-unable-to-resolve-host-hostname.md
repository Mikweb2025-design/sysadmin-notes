# sudo: unable to resolve host

> sudo tries to resolve the machine's own hostname and fails. The command usually still runs, but with a warning and sometimes with a delay.

Example:

```
sudo: unable to resolve host web01: Name or service not known
```

## Common causes

- The hostname was changed (`/etc/hostname`, `hostnamectl`) but `/etc/hosts` still holds the old name.
- The current hostname is missing from `/etc/hosts` and cannot be resolved through DNS either.
- On cloud images cloud-init rewrites `/etc/hosts` at every boot.
- The `/etc/hosts` file is empty, damaged or contains typos.
- `/etc/nsswitch.conf` was altered so that `files` is missing on the `hosts:` line.

## How to check

Current hostname:

```bash
hostname; cat /etc/hostname
```

Content of /etc/hosts:

```bash
cat /etc/hosts
```

Does the name resolve?:

```bash
getent hosts "$(hostname)"
```

Resolution order:

```bash
grep '^hosts' /etc/nsswitch.conf
```

## Fix

1. Check the hostname and add a line to `/etc/hosts` so it resolves, for example `127.0.1.1 web01` (customary on Debian and Ubuntu).
2. Edit the file with an editor: `sudo nano /etc/hosts`. If sudo itself is a problem, use `su -`.
3. If you renamed the machine, align hostname and file: `sudo hostnamectl set-hostname web01` and put the same name in `/etc/hosts`.
4. On cloud instances mind the cloud-init setting `manage_etc_hosts`; otherwise the entry is overwritten at the next boot.
5. Verify with `getent hosts "$(hostname)"` and `sudo true` that the warning is gone.

## FAQ

**Is the message dangerous?**

No, it is a warning with no security impact. sudo normally still runs the command, but it may wait for a DNS timeout and feel noticeably slow.

**Which IP belongs in the hosts entry?**

For a machine without a fixed address `127.0.1.1` (Debian convention) or `127.0.0.1` is enough. With a static IP you can use that instead, as long as the name resolves locally.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/sudo-unable-to-resolve-host-hostname/](https://daniele-michelin.com/en/errors/sudo-unable-to-resolve-host-hostname/)**
