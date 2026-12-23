# bash: command not found

> The shell found the command neither as a builtin nor as an executable in a directory listed in `$PATH`. The exit code is 127.

Example:

```
bash: docker-compose: command not found
```

## Common causes

- The program is not installed, or the package name differs from the command name.
- The directory holding the program is missing from `PATH`, for example `/usr/sbin` for a regular user on Debian, or `~/.local/bin`.
- A typo or wrong capitalisation in the command name.
- A script in the current directory is called without `./`; the current directory is not in PATH.
- Under `sudo`, `su` or cron a different, shorter PATH applies than in the interactive shell.

## How to check

Where is the command and which variants exist?:

```bash
type -a docker-compose; command -v docker-compose
```

Show the current PATH, one entry per line:

```bash
echo "$PATH" | tr ':' '\n'
```

Which package ships the file? (Debian/Ubuntu, needs apt-file):

```bash
apt-file search --regexp 'bin/docker-compose$'
```

Compare PATH under sudo:

```bash
sudo sh -c 'echo $PATH'
```

## Fix

1. Rule out typos and check the name with tab completion.
2. Install the missing program, for example with `apt install packagename`; on Ubuntu the `command-not-found` hint helps if it is installed.
3. If the file exists but lies outside PATH, add the folder: `export PATH="$PATH:/usr/sbin"`, made permanent in `~/.profile` or `~/.bashrc`.
4. After installing or moving a program, clear the shell's hash cache: `hash -r`.
5. Call scripts with `./script.sh` or an absolute path; in cron jobs and scripts use absolute paths or set PATH at the top.

## FAQ

**What does exit code 127 mean?**

127 is the shell's usual exit code for "command not found". It differs from 126, which means "found but not executable", for example because of missing permissions.

**Why does it fail as root but work as a user?**

Because root and regular users can have different PATH values. Under `sudo`, `secure_path` from the sudoers file applies instead of the user's PATH.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/bash-command-not-found/](https://daniele-michelin.com/en/errors/bash-command-not-found/)**
