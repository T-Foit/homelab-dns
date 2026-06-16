# homelab-dns

A private DNS setup for my home network. Pi-hole does the ad/tracker filtering, and Unbound behind it acts as my own recursive resolver. Everything runs in one unprivileged LXC container on Proxmox VE.

The point: block ads and trackers for every device in the network, and resolve DNS myself instead of sending all my lookups to Google or Cloudflare.

## Architecture

```
   Devices (PC, phone, ...)
        |
        |  DNS query (IPv4 + IPv6)
        v
   [ Pi-hole ]   filters ads/trackers/malware via blocklists
        |
        |  whatever passes the filter -> 127.0.0.1#5335
        v
   [ Unbound ]   recursive resolver, resolves on its own
        |
        |  Root -> TLD (.de) -> authoritative server
        v
    Internet
```

## Why two tools?

They do different jobs.

Pi-hole is the filter at the front. It checks each requested domain against blocklists and refuses the known ad/tracker/malware ones (it answers with `0.0.0.0` / `::`). I can allow single domains by hand if something gets blocked by mistake. Pi-hole does not resolve anything itself, it just passes everything else on to its upstream.

Unbound is that upstream. It is a recursive resolver, which means it does the lookup itself: it asks a root server, then the TLD server for `.de`, then the authoritative server for the domain. The alternative would be "forwarding", where you just hand the query to a big public DNS like `8.8.8.8` and trust their answer. With Unbound nobody in the middle sees my DNS traffic.

So Pi-hole filters, Unbound resolves. I need both.

## Components

| Component | Role |
|---|---|
| Proxmox VE 9 | host, unprivileged LXC container (Debian 13) |
| Unbound | recursive resolver, listens on `127.0.0.1:5335`, DNSSEC on |
| Pi-hole | filter + web dashboard, upstream set to Unbound |
| FritzBox | router/DHCP, hands out Pi-hole as the DNS server (IPv4 + IPv6) |

## Setup notes

Unbound config lives in `/etc/unbound/unbound.conf.d/pi-hole.conf`. It listens only on `127.0.0.1` port `5335`, so it is not reachable from outside. DNSSEC validation is on, which checks the signatures of DNS answers and drops forged ones.

In Pi-hole the custom upstream is `127.0.0.1#5335` (the `#` separates the port instead of `:`, because IPv6 addresses already use colons). Blocklists are StevenBlack plus HaGeZi Multi PRO. DNSSEC in Pi-hole stays off on purpose, because Unbound already does it and doing it twice causes trouble.

On the FritzBox I set the local DNS server (IPv4) and the local DNSv6 server to the container. The IPv6 part matters: if you only change IPv4, devices keep using the FritzBox over IPv6 and skip Pi-hole completely. I left the DNS server under Internet settings untouched so the FritzBox still works on its own and there is no loop.

## How to test it

From a PC:

```
nslookup doubleclick.net
```
`Server: pi.hole` means the query went through Pi-hole, and `0.0.0.0` / `::` means the ad domain got blocked.

Straight to Unbound, to see recursion and caching:

```
dig @127.0.0.1 -p 5335 google.de   # first run a few hundred ms
dig @127.0.0.1 -p 5335 google.de   # second run ~0 ms, from cache
```

To check DNSSEC actually rejects a bad signature:

```
dig dnssec-failed.org @127.0.0.1 -p 5335   # status: SERVFAIL
```

## Known issues

If the container is down the whole network has no DNS, there is no second resolver yet. A second instance or a Proxmox cluster is on my list.

The NTP error in the Pi-hole log ("Insufficient permissions") is harmless. An unprivileged container is not allowed to set the system clock, it gets the time from the host.

## What I took away from this

How DNS resolution works (name to IP), the hierarchy from root to TLD to authoritative server, the difference between resolving recursively and just forwarding, what DNSSEC does, and why running my own resolver behind a filter gives me both privacy and an ad-free network.
