# dmarc=none: no DMARC record found

> The receiver looked for a TXT record at `_dmarc.` plus your domain and found none, so no DMARC policy applies and you get no reports. Mail is not rejected because of that, but the domain can be spoofed without protection, and large mailbox providers expect a record from bulk senders.

Example:

```
Authentication-Results: mx.example.net; spf=pass smtp.mailfrom=example.com; dkim=pass header.d=example.com; dmarc=none header.from=example.com
```

## Common causes

- No DMARC record has ever been published for the domain.
- It sits at the wrong name. The record must be a TXT record at `_dmarc.example.com`, not at the main domain and not at `dmarc.example.com`.
- The DNS panel appends the zone automatically, so the entry `_dmarc.example.com` became `_dmarc.example.com.example.com`.
- The record is invalid and gets ignored: it must start with `v=DMARC1;` and contain a `p=` tag. Typos in the tag names count as well.
- Two DMARC records exist at the same name, which receivers ignore, or the new record was added recently and a negative answer is still cached.

## How to check

Does a DMARC record exist?:

```bash
dig +short TXT _dmarc.example.com
```

Accidentally doubled domain name?:

```bash
dig +short TXT _dmarc.example.com.example.com
```

Ask the authoritative nameserver directly:

```bash
dig +short TXT _dmarc.example.com @$(dig +short NS example.com | head -n 1)
```

What did the receiver conclude? Look at the header:

```bash
grep -iE 'dmarc=|authentication-results' message.eml
```

## Fix

1. Publish a TXT record with the name `_dmarc.example.com` and the value `v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com`. `p=none` only monitors, nothing is blocked.
2. Make sure SPF and DKIM work and align with the From domain before you tighten the policy.
3. Collect the aggregate reports for a few weeks, find all legitimate senders and fix them. Only then move to `p=quarantine` and later `p=reject`, if needed step by step with the `pct` tag.
4. If the `rua` address is in another domain, that domain must allow it with a TXT record `example.com._report._dmarc.reportdomain.tld` and value `v=DMARC1`.
5. Check there is exactly one record, the name is right and no zone name is doubled. Test with `dig +short TXT _dmarc.example.com`, ideally against the authoritative nameserver.
6. For larger sending volumes, Gmail and Yahoo have required a DMARC record from bulk senders since 2024. For the others it is the base for any later protection against spoofing.

## FAQ

**Does a missing DMARC record send my mail to spam?**

Not by itself. But without it you have no protection against spoofing of your domain, no reports, and bulk senders to Gmail and Yahoo risk rejection or spam placement, because both expect DMARC from them.

**Is p=none enough?**

As a start, yes. It turns on the reports and shows who sends mail in your name. It does not protect against spoofing, only `quarantine` and `reject` do. Treat `none` as the first stage, not the goal.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/dmarc-none-no-dmarc-record-found/](https://daniele-michelin.com/en/errors/dmarc-none-no-dmarc-record-found/)**
