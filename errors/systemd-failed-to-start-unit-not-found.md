# Failed to start …: Unit … not found.

> systemd finds no unit file with exactly that name in its search paths. The program was never started; this is a naming, installation or loading problem.

Example:

```
Failed to start myapp.service: Unit myapp.service not found.
```

## Common causes

- A typo or wrong service name; on Debian the SSH service is `ssh`, on RHEL `sshd`, and Apache is `apache2` or `httpd`.
- The package is not installed or ships no unit file.
- The unit file is in the wrong place; custom units belong in `/etc/systemd/system/`.
- `systemctl daemon-reload` was not run after creating or changing the file.
- Wrong file extension (not `.service`) or, for template units, the instance name after the `@` is missing.

## How to check

Search for similar unit names:

```bash
systemctl list-unit-files --type=service | grep -i myapp
```

Does the file exist in one of the search paths?:

```bash
ls -l /etc/systemd/system/ /usr/lib/systemd/system/ | grep -i myapp
```

Show the unit's content and location:

```bash
systemctl cat myapp.service
```

Check the unit file for syntax errors:

```bash
systemd-analyze verify /etc/systemd/system/myapp.service
```

## Fix

1. Check the name and look up the correct service name with `systemctl list-unit-files`.
2. If the program is missing, install the package; if only the unit is missing, place it at `/etc/systemd/system/myapp.service`.
3. Then run `sudo systemctl daemon-reload` so systemd reads the new file.
4. Verify the unit with `systemd-analyze verify`, then `sudo systemctl enable --now myapp.service`.
5. For template units give the instance, for example `systemctl start name@instance.service`.

## FAQ

**How does this differ from "Unit is masked"?**

With "not found" there is no file. A masked unit exists but is linked to `/dev/null` and deliberately blocked; `systemctl unmask` undoes that.

**Why does systemd not find my unit after copying it?**

Usually `daemon-reload` is missing. Also check that the file is readable and ends in `.service`, since other extensions are not loaded as services.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/systemd-failed-to-start-unit-not-found/](https://daniele-michelin.com/en/errors/systemd-failed-to-start-unit-not-found/)**
