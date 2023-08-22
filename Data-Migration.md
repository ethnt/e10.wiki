## Option #0

- Move data
- Move 4 newer old drives (8TB)
- Add to pool

## Option #1

- Create `omnibus` with initial layout:

```
zroot (zpool)
  scsi
files (zpool)
  nvme0 (log, mirrored)
  nvme1 (log, mirrored)
  hdd0 (unmirrored)
  hdd1 (unmirrored)
  hdd2 (unmirrored)
blockbuster (zpool)
  nvme2 (log)
  nvme3 (cache)
  hdd3 -> hdd6 (unmirrored)
```

- Copy files from old TrueNAS to `files` pool.
- Move physical disks from old enclosure to new enclosure.
- Apply _partial_ Disko configuration to _only_ add old disks to `blockbuster` zpool, resulting in this layout:

```
zroot
  scsi
files
  nvme0 (log, mirrored)
  nvme1 (log, mirrored)
  hdd0 (unmirrored)
  hdd1 (unmirrored)
  hdd2 (unmirrored)
blockbuster
  nvme2 (log)
  nvme3 (cache)
  hdd3 -> hdd14 (unmirrored)
```

- Move all files from `files` zpool to `blockbuster` zpool.
- _Manually_ remove `hdd2` from `files` zpool.
- Apply _partial_ Disko configuration to _only_ modify HDDs in `files` zpool, resulting in this layout.

```
zroot
  scsi
files
  nvme0 (log, mirrored)
  nvme1 (log, mirrored)
  hdd0 (mirrored)
  hdd1 (mirorred)
blockbuster
  nvme2 (log)
  nvme3 (cache)
  hdd2 -> hdd14 (unmirrored)
```

- Move appropriate files from `blockbuster` to `files` zpools.

## Option #2

- Move hard drives to new system
- Import old zpool
- `zfs send`/`recv` from old pool to temp pool
- Destroy old pool, wipe disks
- Make new, final pool
- Run partial Disko to add old disks to new pool