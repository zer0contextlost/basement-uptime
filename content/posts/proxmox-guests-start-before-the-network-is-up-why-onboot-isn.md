---
title: "Proxmox Guests Start Before the Network Is Up: Why onboot Isn't Enough With a Bridge on a Slow Switch"
date: 2026-12-10
description: "Guests with onboot=1 can come up before the bridge has a link, leaving DHCP and mounts broken. Here's how to spot it and fix the ordering."
tags: ["proxmox", "networking", "lxc", "troubleshooting"]
---

After a power outage, one of my containers came back with no IPv4 address. Everything else was fine. The container config looked right, the bridge was up, and a restart of that one container fixed it in seconds. It took two more outages before I stopped blaming the container and looked at the timing.

The guests had started before the physical link behind vmbr0 was actually passing traffic.

## What happens at boot

Proxmox brings up `vmbr0` through ifupdown2 early in boot. The bridge exists, and the guest tap and veth interfaces can attach to it, as soon as the config is applied. That does not mean the NIC has negotiated a link with the switch. A managed switch coming back from the same power cut may spend 30 to 60 seconds booting, and even a healthy unmanaged one can take a few seconds to negotiate. Spanning tree on the switch can add more delay, since a port may sit in listening and learning states before it forwards frames.

Meanwhile `pve-guests.service` starts anything with `onboot: 1`. A container that sends its DHCP discover into a bridge with no forwarding uplink gets no answer. Some DHCP clients retry for a while and recover. Others give up, or a service that binds to a specific address fails before the address exists.

The result is intermittent. If the switch is fast that day, nothing goes wrong. That's why it can take several outages to notice.

## Confirming it is a timing problem

Compare the guest start time against the link-up time in the host journal:

```
journalctl -b -u pve-guests --no-pager | head -20
journalctl -b -k | grep -Ei 'vmbr0|eno1|link is up|entered forwarding'
```

Substitute your own NIC name for `eno1`. You are looking for a line like `Link is Up` from the NIC driver, and `vmbr0: port 1(eno1) entered forwarding state`. If the guests started several seconds before that forwarding line, you have your answer.

Inside the container, the DHCP side shows up too. For a Debian-based guest using systemd-networkd:

```
journalctl -b -u systemd-networkd | grep -i dhcp
```

Look for a lease acquired well after boot, or no lease at all.

## Fix 1: Delay the first guest

The simplest repair is a startup delay on the first guest in the order. The `startup` option takes `order`, `up`, and `down`. The `up` value is how many seconds Proxmox waits after starting that guest before moving to the next one.

```
pct set 100 --startup order=1,up=45
```

Pick a guest that does not need the network, or a small dummy container, and use it as a speed bump. Everything after it waits. This is crude, but it costs nothing and works on any switch. Note that the delay applies only after the guest starts, so the speed bump itself still starts immediately. Its job is to hold back the rest.

If you already tuned start order, see the earlier post on startup delays and dependencies. This is the same mechanism, aimed at the host's network rather than at another guest.

## Fix 2: Wait for the link, not a number of seconds

A fixed delay is a guess. A better approach is a systemd drop-in that blocks `pve-guests.service` until the gateway answers.

```
systemctl edit pve-guests.service
```

Add:

```
[Service]
ExecStartPre=/usr/local/bin/wait-for-gw.sh
TimeoutStartSec=300
```

And the script:

```
#!/bin/sh
# Wait up to 120s for the LAN gateway to answer
for i in $(seq 1 60); do
  ping -c1 -W1 192.168.1.1 >/dev/null 2>&1 && exit 0
  sleep 2
done
exit 0
```

Make it executable. Note the final `exit 0`. If the gateway never answers, you still want your guests to start. A dead router should not also take down the services that work fine without it.

Adjust `TimeoutStartSec` to be longer than the loop, or systemd will kill the script. The default for `pve-guests` is already generous because it waits on guest startup, but set it explicitly so you are not relying on that.

The trade-off is that a gateway outage delays everything by two minutes on every boot. For me that is acceptable. If your gateway is itself a guest on this host, do not use this approach. It will wait on itself. Use the fixed delay instead, and put the router guest first in the order.

## Fix 3: Reduce the switch's side of the delay

If the switch runs spanning tree, mark the port facing the Proxmox host as an edge port (called PortFast, edge, or admin-edge depending on vendor). That cuts the listening and learning delay on that port. Only do this for ports that go to hosts, never to another switch, or you risk a loop.

You can also check whether the NIC is renegotiating speed at boot:

```
ethtool eno1 | grep -E 'Speed|Link detected'
```

A cable or port that flaps between 100 and 1000 Mbit/s on every boot adds seconds you can't see in the Proxmox config.

## Guests that still miss it

Some containers use static addressing and don't care about timing. Others run services that bind at startup, and those need their own retry or ordering. For those, a `Restart=on-failure` with `RestartSec=10` in the service unit inside the guest covers the gap without touching the host.

After applying a fix, test it properly. Pull the switch's power, power-cycle the host, and restore the switch a few seconds later. That recreates the ugly case on demand instead of waiting for the next outage to prove it.
