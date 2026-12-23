# ssh: connect to host … port 22: No route to host

> The operating system reports EHOSTUNREACH: there is no path to the target, or a router or the host itself answered with host unreachable. The SSH service was never even reached.

Example:

```
ssh: connect to host 192.168.1.50 port 22: No route to host
```

## Common causes

- The target host is powered off or not on the same network, so ARP resolution on the LAN fails.
- The destination IP is wrong or sits in another subnet for which no route or gateway is configured.
- A firewall on the target rejects with REJECT and "icmp-host-prohibited", which produces exactly this message.
- A VPN or VLAN link is down and the route to it is missing.
- The hostname resolves to a stale IP address where no device answers any more.

## How to check

Which route would be used?:

```bash
ip route get 192.168.1.50
```

Does the host answer ping?:

```bash
ping -c 3 192.168.1.50
```

Check the ARP/neighbour entry on the LAN (FAILED or INCOMPLETE is a bad sign):

```bash
ip neigh show | grep 192.168.1.50
```

Test the port directly with a short timeout:

```bash
nc -vz -w 3 192.168.1.50 22
```

## Fix

1. Verify the IP address and hostname first: `getent hosts server.example.com` shows what the name really resolves to.
2. If the host is on the same LAN, check the entry with `ip neigh show` and power the machine on or check the cable or Wi-Fi.
3. For another subnet, check the route or default gateway: `ip route`. With a VPN, bring the tunnel up again.
4. On the target, check the firewall and allow SSH, for example `ufw allow 22/tcp` or `firewall-cmd --permanent --add-service=ssh` followed by `firewall-cmd --reload`.
5. Then connect again. If the message stays, test from a third machine on the same network to rule out a client problem.

## FAQ

**How is this different from "Connection timed out"?**

With "No route to host" an active reply (host unreachable) came back or ARP resolution failed. With a timeout there was no reply at all, typical for a firewall using DROP.

**Is the SSH server at fault?**

Usually not. The error occurs before any service answers. Only once the host is reachable by ping or `nc` is it worth looking at sshd.

---
More detail, related guides and tools: **[daniele-michelin.com/en/errors/ssh-no-route-to-host-port-22/](https://daniele-michelin.com/en/errors/ssh-no-route-to-host-port-22/)**
