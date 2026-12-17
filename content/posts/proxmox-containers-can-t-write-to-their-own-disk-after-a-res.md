---
title: "Proxmox Containers Can't Write to Their Own Disk After a Resize: Checking Quota, Reserved Blocks, and a Full Thin Volume"
date: 2026-12-17
description: "A container disk resize looks fine in the GUI but writes still fail. Here's how to tell a stale filesystem size from reserved blocks or a full backing pool."
tags: ["proxmox", "lxc", "storage", "troubleshooting"]
---

You resize a container's root disk from 8 GB to 16 GB in the Proxmox GUI. The task says OK. Inside the container, `apt upgrade` still dies with "No space left on device." The GUI shows the new size. The container disagrees.

A resize touches three layers, and any one of them can be the one that didn't change. Check them in order, from the container outward.

## Layer 1: what the container thinks it has

Inside the container:

```
df -h /
df -i /
```

If `df -h` still shows the old size, the filesystem was not grown. If it shows the new size and usage is nowhere near 100%, look at inodes with `df -i`. I covered that one separately, so skip ahead if the inode count is fine.

On the host, compare against what Proxmox recorded:

```
pct config 101 | grep rootfs
pct df 101
```

`pct config` shows the size Proxmox believes in. `pct df` shows what is used inside. If the config says 16G and the container sees 8G, the volume grew but the filesystem didn't.

## Layer 2: the filesystem didn't grow

For LVM-thin and ZFS-backed containers, `pct resize` normally grows the volume and then runs a filesystem resize for you. For ext4 on a raw volume, this is `resize2fs` under the hood. It can fail quietly if the container was running during an operation the storage type can't do online, or if you resized from the command line with a mistyped size.

A resize with a leading plus adds space. Without it, the number is absolute:

```
pct resize 101 rootfs +8G   # adds 8G
pct resize 101 rootfs 16G   # sets it to 16G
```

Mixing these up is a common way to end up with a size you didn't intend. Proxmox also refuses to shrink, so a mistake here is permanent without a restore.

To force the filesystem to catch up, stop the container and run the check from the host:

```
pct stop 101
pct fsck 101
pct start 101
```

On boot the container sees the full volume in most cases. If it still doesn't, find the device with `pvesm path local-lvm:vm-101-disk-0` and run `e2fsck -f` followed by `resize2fs` against it directly while the container is stopped.

## Layer 3: reserved blocks

ext4 reserves 5% of blocks for root by default. On a small root disk that is a surprising amount, and it means a non-root service can hit "No space left" while `df` still shows free space in the Avail column minus that reserve. Check it:

```
tune2fs -l /dev/mapper/pve-vm--101--disk--0 | grep -i 'reserved block'
```

Run that against the container's volume while it's stopped, or against a mounted one, since `tune2fs -l` only reads. Compare the reserved count to the total block count. On a data volume where only application users write, dropping the reserve is reasonable:

```
tune2fs -m 1 /dev/mapper/pve-vm--101--disk--0
```

Leave root volumes at 1 to 2 percent rather than zero. A completely full root filesystem with no reserve is miserable to recover from.

## Layer 4: the backing pool is full

This is the one that wastes the most time. The container's filesystem has room, but the thin pool underneath doesn't. Writes fail with I/O errors or the same ENOSPC, and the container looks broken while the pool is the culprit.

```
lvs -a
zpool list
```

On LVM-thin, look at the `Data%` and `Meta%` columns for the pool. Metadata at 100% is as fatal as data at 100%, and it often gets less attention. On ZFS, check `CAP` in `zpool list`, and remember that performance degrades well before a pool is completely full. Past roughly 80% you may see slowdowns, which is a rule of thumb rather than a hard limit.

If the pool is the problem, the container resize you just did made things worse on paper: you promised more space than exists. Thin provisioning lets you overcommit, and nothing stops you until writes land. Free space first. Delete old snapshots, which hold blocks that deleted files would otherwise release. Then consider whether the pool needs more physical disk.

## Layer 5: project quotas and refquota

Containers on ZFS can carry a `refquota` set by Proxmox from the configured size. After a resize it should update. Verify:

```
zfs get refquota,quota,used rpool/data/subvol-101-disk-0
```

If `refquota` still shows the old value, set it by hand to match the new size:

```
zfs set refquota=16G rpool/data/subvol-101-disk-0
```

Also check `quota` separately. A leftover `quota` from an earlier experiment caps the dataset including its snapshots, and will bite you long after you've forgotten setting it.

## Order of operations I use now

1. `df -h` and `df -i` inside the container.
2. `pct config` against what the container sees.
3. `lvs` or `zpool list` on the host, before touching anything else.
4. Reserved blocks or `refquota`, depending on the storage type.

Checking the pool before the filesystem would have saved me an afternoon the first time. The only fix that works when the pool is full is freeing or adding space at the pool level, and no amount of `resize2fs` changes that.
