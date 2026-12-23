# ERR_NAME_NOT_RESOLVED: “Server DNS address could not be found”

> The browser could not resolve the hostname to an IP address. Either the name does not exist (typo, expired domain, missing record), or the DNS server in use is not answering or answers wrongly.

Example:

```
This site can’t be reached
Server DNS address could not be found.
ERR_NAME_NOT_RESOLVED
```

## Common causes

- A typo in the hostname, or a domain that is not registered or has expired.
- The A/AAAA record is missing, or the domain's name servers are wrong or unreachable.
- The local DNS server (router, ISP, corporate DNS) is down or blocks the name.
- A stale or corrupt DNS cache in the browser, the operating system or the router.
- A VPN, proxy, Pi-hole or an entry in the `hosts` file redirects resolution.

## How to check

Does the name resolve at all?:

```bash
dig +short example.com A
```

Does a public resolver answer differently than the local one?:

```bash
dig @1.1.1.1 example.com A; dig @9.9.9.9 example.com A
```

Which name servers are set for the domain?:

```bash
dig NS example.com +short
```

What does the system use as resolver (Linux)?:

```bash
resolvectl status; resolvectl query example.com
```

## Fix

1. Check the hostname for typos and confirm the domain is still registered (`whois example.com`).
2. At the site owner's side, create or correct the A/AAAA record, and check the name servers at the registrar.
3. Flush the DNS cache: Windows `ipconfig /flushdns`, macOS `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`, Linux `resolvectl flush-caches`.
4. As a test, set a different DNS server (for example 1.1.1.1 or 9.9.9.9) and restart the router and the device.
5. Briefly turn off VPN, proxy and filters such as Pi-hole, and search the `hosts` file for the name.
6. After a fresh DNS change, wait for the TTL to run out; a negatively cached answer can linger for a while.

## FAQ

**How is it different from DNS_PROBE_FINISHED_NXDOMAIN?**

ERR_NAME_NOT_RESOLVED is the general error: resolution failed, for whatever reason. Chrome shows DNS_PROBE_FINISHED_NXDOMAIN when its diagnostic query explicitly gets “name does not exist” back.

**It works on my phone but not on my PC. Why?**

Usually the two use different DNS servers or caches. A phone on mobile data asks the carrier's DNS, the PC asks the router. Flush the cache and try another resolver.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/err-name-not-resolved-dns-lookup-failed/](https://daniele-michelin.com/en/errors/err-name-not-resolved-dns-lookup-failed/)**
