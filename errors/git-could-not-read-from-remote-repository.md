# fatal: Could not read from remote repository.

> Git could not connect to the remote or was turned away. The real cause is usually in the line before it, such as "Permission denied (publickey)".

Example:

```
fatal: Could not read from remote repository.
```

## Common causes

- The SSH key is not loaded (no agent) or not registered in the Git host account.
- The remote URL is wrong, or the repository was renamed, moved or deleted.
- The account has no access to the repository, or it is private and the wrong user is signed in.
- A different key is offered than expected, for example because several keys are in the agent.
- Network problem: the host is unreachable, the host key changed or port 22 is blocked.

## How to check

Which remote URL is set?:

```bash
git remote -v
```

Test the SSH login to the Git host:

```bash
ssh -T git@github.com
```

Verbose SSH output: which keys are offered?:

```bash
ssh -vT git@github.com 2>&1 | grep -iE 'offering|denied|authenticated'
```

Which keys does the agent hold?:

```bash
ssh-add -l
```

## Fix

1. Read the line above the error: "Permission denied (publickey)" points to key problems, "Could not resolve hostname" to DNS or a typo, "Repository not found" to a name or permissions issue.
2. Load the key: `ssh-add ~/.ssh/id_ed25519`, and add the public key to the host account.
3. With several keys, set `IdentityFile` and `IdentitiesOnly yes` per host in `~/.ssh/config`.
4. Correct the remote URL: `git remote set-url origin git@github.com:user/repo.git`.
5. Alternatively switch to HTTPS with an access token if SSH is not possible on the network.

## FAQ

**Does the message always mean the repository does not exist?**

No. "Please make sure you have the correct access rights and the repository exists" is a generic hint. For private repos some hosts deliberately report missing access as a non-existent repository.

**How do I test the connection without changing the repo?**

Use `git ls-remote origin`. It only reads the references and performs the same authentication as fetch and push.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/git-could-not-read-from-remote-repository/](https://daniele-michelin.com/en/errors/git-could-not-read-from-remote-repository/)**
