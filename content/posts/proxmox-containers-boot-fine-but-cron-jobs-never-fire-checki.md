---
title: "Proxmox Containers Boot Fine But Cron Jobs Never Fire: Checking systemd Timers and Missed Runs After Downtime"
date: 2026-12-07
description: "Scheduled jobs inside homelab containers and VMs skip runs when the guest is off. Here is how cron, anacron, and systemd timers handle missed runs."
tags: ["proxmox", "lxc", "systemd", "cron", "maintenance"]
---

I had a nightly cleanup job in a container that ran at 03:00. The host rebooted for a kernel update at 02:50 and came back at 03:05. The job never ran. No error, no log line, nothing. I only noticed three weeks later when the disk filled up.

Cron has no memory. If the machine is off at the scheduled minute, that run is gone.

## What each scheduler does with a missed run

Classic cron (the Debian `cron` package, and Vixie-derived variants) checks the clock every minute and runs whatever matches. It does not look backward. A guest that was stopped, paused, or still booting at 03:00 simply skips the entry.

Anacron works differently. It records the last successful run date of each job in `/var/spool/anacron/` and, on startup, runs anything overdue. The catch is granularity: anacron thinks in days (or weeks, months). It can't do "every 15 minutes." Debian's `cron.daily`, `cron.weekly` and `cron.monthly` are handled by anacron when it is installed, which is why they usually survive reboots and your custom `0 3 * * *` line does not.

Systemd timers can do the same job with one setting: `Persistent=true`. When the timer is `OnCalendar=`-based and persistent, systemd stores the last trigger time on disk. On the next start, if a scheduled time passed while the system was down, the service fires right away.

## Check what you actually have

Inside the guest:

```
systemctl list-timers --all
ls /var/spool/anacron/
systemctl status cron anacron
```

The `list-timers` output shows the `LAST` and `NEXT` columns. A `LAST` of `n/a` on a timer you expected to have fired means it never caught up.

Minimal LXC templates often ship without anacron. Check with `dpkg -l anacron` on Debian-based guests. If it isn't there, `cron.daily` is plain cron at 06:25 and has the same blind spot.

## Converting a cron line to a persistent timer

Say you have this in a crontab:

```
0 3 * * * /usr/local/bin/cleanup.sh
```

Write a service:

```
# /etc/systemd/system/cleanup.service
[Unit]
Description=Nightly cleanup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/cleanup.sh
```

And a timer:

```
# /etc/systemd/system/cleanup.timer
[Unit]
Description=Run cleanup nightly

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

Then enable it:

```
systemctl daemon-reload
systemctl enable --now cleanup.timer
systemctl list-timers cleanup.timer
```

`RandomizedDelaySec` spreads the start a little. That helps when ten containers all wake up and try to run backups or apt updates at the same second after a host reboot.

Test the calendar expression before trusting it:

```
systemd-analyze calendar "*-*-* 03:00:00"
```

It prints the normalized form and the next elapsed time.

## The catch-up storm

Persistent timers fix one problem and create another. After a host reboot, every guest comes up and every overdue timer fires at once. If you have a dozen containers, each running a heavy job like a database dump or a `restic` backup, the host takes a hit right when it is also starting everything else.

Mitigations that worked for me:

- Keep `RandomizedDelaySec` generous on heavy jobs, a few minutes at least.
- Combine it with the startup delays you already set on the Proxmox side, so guests don't all boot together.
- Add `After=network-online.target` and `Wants=network-online.target` to the service if the job needs the network or a mount. Without them, a catch-up run at boot can fail because the NFS share isn't there yet.

## Using Persistent=true correctly

A few details trip people up:

- It only applies to `OnCalendar=` timers. A timer using `OnBootSec=` or `OnUnitActiveSec=` ignores it.
- The stamp file lives in `/var/lib/systemd/timers/`. In a container restored from backup, a stamp from the old state may suppress or trigger a run you did not expect. Delete the stamp if you want a clean slate.
- Only one catch-up run happens, no matter how many days were missed. A guest off for a week runs the job once, not seven times. For cleanup or backup jobs that is what you want. For anything that must process each day separately, the job itself needs to track state.

## Seeing whether it ran

Cron logs to syslog or the journal depending on the guest, and many minimal containers have neither running. Timers are easier to audit:

```
journalctl -u cleanup.service --since "7 days ago"
systemctl show cleanup.timer -p LastTriggerUSec
```

I also have each job touch a file or ping a healthcheck URL on success, then alert when that signal goes stale. A scheduler that skips silently can only be caught by something that expects to hear from it.

Next time you migrate a crontab into a fresh container, run `systemctl list-timers` before anything else. If your jobs are not in that list, they are one reboot away from a quiet gap.
