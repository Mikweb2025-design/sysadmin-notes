# spf=permerror: too many DNS lookups

> To evaluate an SPF record the receiver may run at most 10 DNS-querying terms (RFC 7208, section 4.6.4). If the record, including everything it pulls in through `include`, needs more, the check ends with `permerror` and SPF counts as not passed for every message from that domain, even from legitimate servers.

Example:

```
Authentication-Results: mx.example.net; spf=permerror (too many DNS lookups) smtp.mailfrom=newsletter@example.com
```

## Common causes

- Too many `include:` terms, usually one per service (Google Workspace, Microsoft 365, newsletter tool, CRM, helpdesk). The lookups inside each included record count too, so nested includes add up quickly.
- Mechanisms `a`, `mx`, `ptr` and `exists` and the modifier `redirect` each count as one lookup. A bare `mx` can pull in several more names. `ip4`, `ip6` and `all` cost nothing.
- Old includes of services that no longer send mail are still in the record.
- The record grew unnoticed. A provider adds an include to its own record, or someone adds one more service, and the total tips from 10 to 11.
- Too many void lookups: names in the record that return no data or NXDOMAIN. More than two of them can also end in `permerror` (RFC 7208 recommends this limit).

## How to check

Current SPF record:

```bash
dig +short TXT example.com | grep -i 'v=spf1'
```

Terms at the top level that cost a lookup (nested includes come on top):

```bash
dig +short TXT example.com | tr -d '"' | grep -i 'v=spf1' | tr ' ' '\n' | grep -ciE '^[+?~-]?(include|a|mx|ptr|exists)([:/]|$)|^redirect='
```

Look into an included record (example):

```bash
dig +short TXT _spf.google.com
```

Verdict of the receiver in the message header:

```bash
grep -iE 'spf=|received-spf' message.eml
```

## Fix

1. Count exactly, including nested includes. The SPF checker on this site or any recursive SPF tester does it. Aim for 10 or less with a little reserve, because providers can change their own records.
2. Remove includes of services that no longer send. The DMARC aggregate reports show who really sends for the domain.
3. Replace `a` and `mx` for your own servers with `ip4:` and `ip6:` entries. They need no lookups. Do not use `ptr`, it is slow and discouraged by the RFC.
4. Move mail streams to subdomains with their own SPF record, for example `news.example.com` for the newsletter tool. Each domain has its own limit of 10. Many providers allow a custom MAIL FROM or return-path domain for this.
5. Flattening replaces includes by the IP ranges behind them and needs no lookups. The trade-off: providers change their ranges without notice, so a static flattened record goes stale and legitimate mail starts to fail. Only flatten with automation that refreshes the record, and watch the size limits of a TXT record (255 characters per string, and the whole answer should stay small).
6. Make sure every sender also signs with DKIM aligned to your domain. DMARC passes with an aligned DKIM signature alone, so a broken SPF then does not by itself cause DMARC failures.

## FAQ

**Are there other reasons for an SPF permerror?**

Yes. Two `v=spf1` records on the same domain give a permerror, as do syntax errors and an unknown mechanism. The "too many DNS lookups" text is one case among them, so read the exact message in the header.

**Does an SPF permerror make my mail bounce?**

Not by itself. The receiver treats SPF as failed or broken and decides from the rest: DKIM, DMARC policy and reputation. With `p=reject` and no aligned DKIM it can mean rejection, otherwise the mail often lands in spam.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/spf-permerror-too-many-dns-lookups/](https://daniele-michelin.com/en/errors/spf-permerror-too-many-dns-lookups/)**
