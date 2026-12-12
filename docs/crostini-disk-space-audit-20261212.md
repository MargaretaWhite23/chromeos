# Crostini disk-usage audit — 2026-12-12

## Current state

The audit now lists files and directories that remain after cleanup. Removed installers, deleted checkouts and offloaded local data have been removed from the inventory and follow-up candidates.

| Filesystem | Type | Capacity | Used | Available | Usage |
|---|---|---:|---:|---:|---:|
| /dev/vdc | btrfs | 57G | 46G | **11G** | 81% |

This reading was rechecked after cleanup. The scope is the Debian Crostini root filesystem; ChromeOS shared files under `/mnt/chromeos` are excluded. The [2026-11-29 audit](fizz-disk-space-audit-20261129.md) provides earlier host and guest context.

All `~` paths refer to `/home/willmoss26`. The affected directories `~/vulk`, `~/pyxl` and `~/.wine` were remeasured for this update. Other directory figures are retained from the same-day inventory. All seven files in the large-file table were checked again and still exist with the recorded sizes.

## Large directories still present

| Directory | Observed size | Contents or interpretation |
|---|---:|---|
| `~/.local/share/containers/storage/vfs` | **23G apparent** | Btrfs sharing; the complete Podman store references **2.76 GiB of distinct file-data extents**, detailed below |
| `~/.hermes` | 3.5G | Tools 1.5G, agent directory 1.2G, installs 472M |
| `~/.cache` | 3.1G | Primarily Codex runtimes 1.8G and Playwright browsers 1.4G |
| `~/.codex` | 2.5G | Includes 1.8G under `packages` |
| `~/pyxl` | **2.3G** | Python environments and remaining trading data |
| `~/vulk` | **2.0G** | Extracted Vulkan SDK |
| `~/gpt1` | 1.6G | Projects and Python environments |
| `~/.wine` | **1.3G** | Wine installation and remaining application files; MetaTrader Bases is empty |
| `~/.rustup/toolchains` | 1.3G | Installed Rust toolchains |
| `~/oppo` | 1023M | User data |
| `~/subsidence2025` | 930M | User documents and archive |
| `~/.npm-global` | 763M | Installed global packages |
| `~/.local/share/claude/versions` | 677M | Installed Claude versions |
| `~/nationwide` | 607M | User data |
| `~/Chrome-Portable` | 595M | Browser installation |
| `~/whatsapp` | 551M | User data |
| `~/bridge` | 531M | Active repository, local commits and untracked project files |

System directory readings from the same-day inventory are `/usr` at 9.9G, `/opt` at 1.2G and `/var` at 464M. Within `/usr`, `lib` was 6.1G and `share` was 2.4G.

## Large individual files still present

The original root-filesystem scan selected regular files larger than 300 MiB. These seven files remain after cleanup; each size was rechecked for this update.

| File | Bytes | Approximate size |
|---|---:|---:|
| `/usr/share/ollama/.ollama/models/blobs/sha256-29d8c98fa6b098e200069bfb88b9508dc3e85586d20cba59f8dda9a808165104` | 986,048,576 | 940 MiB |
| `~/vulk/1.4.313.0/x86_64/lib/libVkLayer_khronos_validation.so` | 526,561,528 | 502 MiB |
| `~/subsidence2025/subsidence.tar.gz` | 457,933,765 | 437 MiB |
| `~/pyxl/kraken/trading/kraken bitstamp/kraken/merged.csv` | 413,648,254 | 394 MiB |
| `~/.local/bin/agy` | 338,625,512 | 323 MiB |
| `/usr/lib/chatgpt/resources/app.asar` | 318,576,267 | 304 MiB |
| `/usr/lib/chatgpt/ChatGPT` | 315,575,520 | 301 MiB |

## Measurement limits

- Directory figures are rounded `du -h` output: G and M use binary units. Individual-file sizes are file lengths converted from bytes to GiB or MiB.
- Parent and child directory sizes overlap and must not be added together.
- Btrfs shared extents and compression mean summed directory figures differ from physical filesystem usage. The Podman investigation below measures this sharing directly.
- Directory sizes and file lengths are not guaranteed deletion yields. Guest `df` is the measure used for observed free-space changes.
- Guest free-space recovery does not establish corresponding ChromeOS host recovery or a successful VM disk shrink. Neither was measured here.

## Completed cleanup summary

Completed actions are historical results, not outstanding cleanup targets:

| Action | Result |
|---|---|
| Package, browser and installer-cache cleanup | Approximately 1.6 GiB of guest free space recovered at that stage |
| Seven clean GitHub checkouts removed | Approximately 31 MiB by directory readings; checkouts with identified local changes or branch commits retained |
| MetaTrader history offloaded and verified | Guest available space increased by **6,377,676,800 bytes (5.94 GiB)** |
| Three installer files and a verified duplicate trading archive removed | Guest available space increased by **3,491,950,592 bytes (3.25 GiB)** |

Crostini initially had only 322M available. The latest reading is **11G available**. Stage measurements were taken at different times and are not an exact additive accounting of all concurrent filesystem activity.

## Remote archives retained

### MetaTrader history

**Offload completed:** 2026-12-12 at 16:41 UTC.

| Item | Verified result |
|---|---|
| Remote archive | `root@192.168.2.3:/srv/pool/incoming/crostini/metatrader-vantage-bases-20261212/Bases/` |
| Regular files | **1,305** |
| Directories | **151**, including the archive root |
| Symlinks | 0 |
| Total file lengths | **6,368,245,368 bytes (5.93 GiB)** |
| Verification | `rsync -aHnc --delete --itemize-changes` dry run exited 0 with no differences |
| Current local state | `~/.wine/drive_c/Program Files/Vantage International MT5/Bases` exists and is empty |

SSH ran as Crostini user `willmoss26` using the existing key to log in to remote account `root`. MetaTrader/Wine was stopped before transfer and before removing the verified local copy. The checksum verification was a dry run; no remote files were deleted.

Receipts remain at:

- Local: `~/.wine/drive_c/Program Files/Vantage International MT5/Bases-offload-20261212.json`
- Remote: `root@192.168.2.3:/srv/pool/incoming/crostini/metatrader-vantage-bases-20261212/Bases-offload-20261212.json`

The remote archive is not live-mounted. MetaTrader can create fresh local history; archived history requires restoration for offline use or backtesting.

To restore, stop MetaTrader/Wine, ensure sufficient local free space, and run as the Crostini user:

```bash
rsync -aH --protect-args -e 'ssh -o BatchMode=yes' \
  root@192.168.2.3:/srv/pool/incoming/crostini/metatrader-vantage-bases-20261212/Bases/ \
  "$HOME/.wine/drive_c/Program Files/Vantage International MT5/Bases/"
```

Keep the remote archive until restoration has been verified.

### Trading archive

An existing archive was verified on the server before its local duplicate was removed. No new transfer was needed.

| Item | Verified result |
|---|---|
| Remote archive | `root@192.168.2.3:/srv/pool/incoming/chromeos/Downloads/trading.zip` |
| File length | **614,917,137 bytes** |
| SHA-256 | `457a0ee823fb18f8ed95ad2ca1cd3a618344582edd303cdde58c2b4e9a805371` |

The local and remote SHA-256 values matched and were checked again immediately before local removal.

## Podman VFS investigation: apparent size versus shared extents

**Completed:** 2026-12-12. No existing containers, images, layers or database data were deleted or migrated.

### Referenced storage

Podman 4.3.1 is running rootless with the VFS driver. Inspection found exactly two images and two stopped containers:

| Container | Image | State |
|---|---|---|
| `litellm-gateway_db_1` | `docker.io/library/postgres:16` | Exited (0), stopped for six days |
| `litellm-gateway_litellm_1` | `docker.litellm.ai/berriai/litellm:latest` | Exited (0), stopped for six days |

Storage metadata contained **43 registered layers** and **43 corresponding directories**. Walking parent references from both image roots and both container roots reached **all 43 layers**. There were **zero unreferenced registered layers** and **zero unregistered layer directories**.

The PostgreSQL image has 13 layers and the LiteLLM image 28. Each container adds a writable layer. Both images are referenced by their containers, so an unused-image prune does not identify them as disposable. System pruning can remove stopped containers; it was not run. See [Podman 4.3 system-prune documentation](https://docs.podman.io/en/v4.3/markdown/podman-system-prune.1.html).

The database is a named volume, `litellm-gateway_postgres_data`, mounted at `/var/lib/postgresql/data`. A privileged directory measurement found **69M** under the volume storage directory. This data and the container definitions were retained.

### Btrfs-aware accounting

The earlier VFS directory reading counts repeated references to data. A representative PostgreSQL executable had an extent explicitly marked `shared` by `filefrag`.

A read-only measurement of the entire Podman storage root with Btrfs tools returned:

```text
     Total   Exclusive  Set shared  Filename
23239692288    80289792  2880659456  /home/willmoss26/.local/share/containers/storage
```

- Total referenced file extents: **23,239,692,288 bytes**.
- Exclusive file extents: **80,289,792 bytes (76.57 MiB)**.
- Shared extents counted once within this directory set: **2,880,659,456 bytes**.
- Exclusive plus set-shared: **2,960,949,248 bytes (2.76 GiB)** of distinct referenced file-data extents.

The [Btrfs filesystem documentation](https://btrfs.readthedocs.io/en/stable/btrfs-filesystem.html) explains that set-shared accounting handles overlapping shared extents. This is why adding up layer directory sizes substantially overstates distinct data.

The **2.76 GiB is an extent-accounting measurement**, not a guaranteed deletion yield or an exact physical filesystem allocation. Metadata, compression and any sharing outside the measured set can affect physical usage and reclamation. In particular, migration must not be presented as a way to reclaim 20–24 GB of physical space from this store.

The Btrfs 6.2 tool was obtained from Debian's configured official package repository and extracted into a temporary directory for this measurement. No package was installed; the temporary tool directory was removed afterward.

### Overlay feasibility test

An isolated temporary Podman graph root and run root were created with `overlay` plus `/usr/bin/fuse-overlayfs` 1.10. The existing VFS store and user storage configuration were not changed.

- Podman reported an overlay store on Btrfs with `Supports d_type: true`.
- The official `docker.io/library/busybox:1.37` image was pulled into the isolated store.
- A container ran `/bin/true` successfully with `--network none` and `--rm`.
- The test image and temporary store were removed.
- The original two containers remained stopped, and guest free space remained approximately **11G (81% used)**.

Overlay is therefore viable in this environment. However, the existing Btrfs sharing already avoids most of the apparent VFS duplication. Any physical savings from migration are **unmeasured** and are not expected to resemble the apparent 23–24 GB total.

### Recommended disposition

Keep the current store for now: there are no orphaned layers to remove, and the apparent size is misleading. A migration could improve layer management and reduce directory/inode overhead, but should be treated as a service migration rather than simple cache pruning.

If migration is later requested, first make and verify a backup of the PostgreSQL volume, container configuration and exact image identities. Build and validate the replacement overlay deployment separately, check database and gateway behavior, and measure guest `df` before retiring the old store. Do not manually remove individual VFS layer directories or reset the current store without preserving the service data.

`podman info`, container listing and inspection succeeded during this investigation. `podman system df -v` still did not finish within a 60-second bound, so no runtime-reported reclaimable-space estimate is claimed.

## Remaining follow-up candidates

1. **Playwright browsers, 1.4G:** inspect project requirements before removing browser revisions.
2. **Installed SDKs and toolchains:** the extracted Vulkan SDK, Rust toolchains and application runtimes remain. Review actual use before uninstalling them.
3. **User datasets and archives:** large remaining files are listed above. Preserve required trading data, documents and backups.
4. **Podman:** retain the store for now. All layers are referenced, Btrfs already shares most repeated data, and physical migration savings remain unmeasured.

## Reproducing the inventory

Run inside Crostini. These commands inspect the guest filesystem and do not delete data.

```bash
df -hT /
sudo du -xhd2 / 2>/dev/null | sort -h | tail -35
du -xhd2 "$HOME" 2>/dev/null | sort -h | tail -40

sudo find / -xdev -type f -size +300M -printf '%s\t%p\n' 2>/dev/null |
  sort -nr | head -35

sudo du -xhd1 "$HOME/.local/share/containers/storage" 2>/dev/null
du -xhd1 "$HOME/.wine/drive_c/Program Files/Vantage International MT5" 2>/dev/null
```

Scans can take time in trees with many small files. A stalled container-runtime usage query is not evidence that stored layers are disposable.
