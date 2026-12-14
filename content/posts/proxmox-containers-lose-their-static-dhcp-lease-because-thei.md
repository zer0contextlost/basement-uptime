---
title: "Proxmox Containers Lose Their Static DHCP Lease Because Their Hostname Changed: Pinning Leases by MAC, Not Name"
date: 2026-12-14
description: "Why renaming or restoring a Proxmox LXC can hand it a new IP from your router, and how to pin DHCP reservations to the MAC address instead of the hostname."
tags: ["proxmox", "lxc", "dhcp", "networking"]
---

I renamed a container one evening because the old name was embarrassing. The next morning, the service inside it was unreachable at its usual address. The container was fine. It had simply come back with a different IP, and every reverse proxy entry, firewall rule and monitoring check that pointed at the old one was now talking to nothing.

The cause was a DHCP reservation keyed on the wrong thing.

## What the DHCP server actually sees

When a container asks for a lease, the DHCP server gets a few identifiers in the request:

- The MAC address of the interface
- The hostname the client offers (option 12)
- Optionally a client identifier (option 61)

Many consumer routers and some dnsmasq setups let you create a reservation by hostname, or they auto-create one from the first request they see and label it with the name. If the reservation is matched on name, a rename breaks it. The server sees an unknown client and gives it the next free address from the pool.

Debian and Ubuntu templates behave differently from each other here, which makes it more confusing. Some send the hostname, some send a client identifier derived from the machine ID, and some send nothing useful. If your reservation matches on option 61 and you restore a container from backup or clone it, the identifier can change even though the MAC stayed the same.

## Check what your container is sending

Inside the container, find out which client is handling DHCP:

```
systemctl is-active systemd-networkd
ls /var/lib/dhcp/ 2>/dev/null
networkctl status eth0
```

With systemd-networkd, the relevant setting is `ClientIdentifier=` in the `[DHCPv4]` section of the .network file. The default is `duid` on many systemd versions, which is built from the machine ID. Clone a container without regenerating that ID and you get odd lease behaviour. Set it to `mac` and the identifier is predictable:

```
[DHCPv4]
ClientIdentifier=mac
```

On the host, you can see the MAC Proxmox assigned:

```
pct config 101 | grep net0
```

Look for `hwaddr=BC:24:11:xx:xx:xx`. That value lives in the container config, so it survives a rename. It does not necessarily survive a restore to a new VMID if you restore with a fresh MAC, so check it afterwards.

## Pin the reservation to the MAC

In your router or DHCP server, create the static lease against the MAC address and leave the hostname field as a label only. In dnsmasq it looks like this:

```
dhcp-host=BC:24:11:aa:bb:cc,192.168.1.50
```

Do not add the hostname as a second match key unless you mean it. With dnsmasq, `dhcp-host=bc:24:11:aa:bb:cc,myname,192.168.1.50` also sets the name the server hands out, which is useful, but the MAC is still the match.

Keep reservations outside the dynamic pool. If the pool is `.100` to `.200`, put pinned hosts in `.20` to `.99`. Otherwise a lease that expired while the container was off can be handed to something else, and your pinned address collides.

## Make the MAC itself stable

A reservation by MAC only helps if the MAC doesn't move. Two situations change it:

- Restoring a backup with the option that generates a new MAC. I covered the duplicate MAC side of this in an earlier post, but the flip side is that a "fixed" restore can orphan your reservation.
- Recreating a container from scratch rather than restoring it.

You can set the MAC explicitly in the container's network line so it is under your control:

```
pct set 101 -net0 name=eth0,bridge=vmbr0,hwaddr=BC:24:11:aa:bb:cc,ip=dhcp
```

Pick addresses in the locally administered range and keep a short list of which MAC belongs to which guest. A plain text file in your notes repo is enough.

## Or skip DHCP for infrastructure

For anything that other services depend on, such as DNS, the reverse proxy or the monitoring box, I now set the address statically in the container config:

```
pct set 101 -net0 name=eth0,bridge=vmbr0,ip=192.168.1.50/24,gw=192.168.1.1
```

DHCP reservations are convenient, but they put a second system between the container and its own address. Static config in the Proxmox side means the address is backed up with the guest. The cost is that you must keep that address out of the DHCP pool and check it is free first, using arping as described in the earlier post on static IPs.

## Verifying after a change

After any rename, restore or clone:

1. Compare `hwaddr` in `pct config` with the MAC on your DHCP reservation.
2. Restart the container's networking and check `ip -4 addr show eth0`.
3. Look at the lease table on the router to confirm the entry is matched by MAC.

If a container did pick up a wrong address, release it from the lease table first. Changing the reservation while the old lease is still active often leaves both in place until the lease timer runs out, which can be hours.

My own rule now: names are for humans, MACs are for DHCP, and anything that other machines hardcode gets a static address.
