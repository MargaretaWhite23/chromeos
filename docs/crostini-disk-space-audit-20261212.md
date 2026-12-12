# Crostini disk-usage audit — 2026-12-12

## Scope and outcome

This report records a read-only inventory of the Debian Crostini filesystem after cache and clean-checkout cleanup, followed by an explicitly authorized MetaTrader Bases offload and installer/archive cleanup. It supplements the [2026-11-29 disk audit](fizz-disk-space-audit-20261129.md).

The scan stayed on the Crostini root filesystem using `du -x` and `find -xdev`. ChromeOS shared files under `/mnt/chromeos`, including downloaded media, were excluded.

Before the MetaTrader offload, at the end of cache/checkout cleanup and during the inventory, `df -hT /` reported:

| Filesystem | Type | Capacity | Used | Available | Usage |
|---|---|---:|---:|---:|---:|
| /dev/vdc | btrfs | 57G | 55G | 1.8G | 97% |

Latest reading after installer/archive cleanup: **57G capacity, 46G used, 11G available, 81% usage**. The installer and archive results are recorded below.

Immediately after the verified MetaTrader offload, Crostini reported **57G capacity, 49G used, 7.6G available, 87% usage**. The offload increased guest available space by **6,377,676,800 bytes (5.94 GiB)**. See the transfer evidence and restore path below.

No files were deleted during the inventory itself. The subsequent authorized offload removed the verified local Bases copy. The largest directory found was **23G of Podman VFS container storage**; its reclaimable portion remains unverified.

## Measurement limits

- Directory figures below are rounded `du -h` output: G and M use binary units. Individual-file sizes come from byte counts returned by `find`, converted to GiB or MiB.
- Parent and child directory sizes overlap and must not be added together.
- Btrfs shared extents and compression can make summed `du` readings differ from physical filesystem usage. The scan reported 73G for `/` and 61G for the user home even though `df` reported 55G used. These are different accounting views, not additional disk capacity.
- Sizes identify investigation targets; they do not establish how much physical space deleting a directory would recover.
- Guest free space does not demonstrate corresponding ChromeOS host recovery or a successful VM disk shrink. Neither host recovery nor disk shrinking was measured in this audit.

## Largest directories before the offload

All paths beginning with `~` are relative to `/home/willmoss26`. These are the original inventory readings. After the offload, `~/.wine` measures **1.3G** and its MetaTrader `Bases` directory is empty.

| Directory | Observed size | Findings |
|---|---:|---|
| `~/.local/share` | 24G | Dominated by container storage |
| `~/.local/share/containers/storage/vfs` | **23G** | Podman VFS layers; active versus unused data unresolved |
| `~/.wine` | **7.2G** | Wine prefix |
| `~/.wine/drive_c/Program Files/Vantage International MT5` | 6.3G | Includes 6.0G under `Bases`; logs only 1.5M |
| `~/vulk` | **3.9G** | SDK archive plus approximately 2.0G extracted SDK |
| `~/.hermes` | 3.5G | Tools 1.5G, agent directory 1.2G, installs 472M |
| `~/.cache` | 3.1G | Codex runtimes 1.8G and Playwright browsers 1.4G |
| `~/pyxl` | 2.9G | Includes 1.4G trading subtree, environments and archive |
| `~/.codex` | 2.5G | Includes 1.8G under `packages` |
| `~/gpt1` | 1.6G | Projects and Python environments |
| `~/.rustup/toolchains` | 1.3G | Installed Rust toolchains |
| `~/oppo` | 1023M | User data |
| `~/subsidence2025` | 930M | User documents and archive |
| `~/.npm-global` | 763M | Installed global packages |
| `~/.local/share/claude/versions` | 677M | Installed Claude versions |
| `~/nationwide` | 607M | User data |
| `~/Chrome-Portable` | 595M | Browser installation |
| `~/whatsapp` | 551M | User data |
| `~/bridge` | 531M | Active repository, local commits and untracked project files |

System directories reported `/usr` at 9.9G, `/opt` at 1.2G, and `/var` at 464M. Within `/usr`, `lib` was 6.1G and `share` was 2.4G.

## Largest individual files at inventory time

The root-filesystem scan selected regular files larger than 300 MiB. It found the following 11 files.

| File | Bytes | Approximate size |
|---|---:|---:|
| `~/vulk/vulkansdk-linux-x86_64-1.4.313.0.tar` | 2,067,609,600 | **1.93 GiB** |
| `/usr/share/ollama/.ollama/models/blobs/sha256-29d8c98fa6b098e200069bfb88b9508dc3e85586d20cba59f8dda9a808165104` | 986,048,576 | 940 MiB |
| `~/pyxl/trading.zip` | 614,917,137 | 586 MiB |
| `~/vulk/1.4.313.0/x86_64/lib/libVkLayer_khronos_validation.so` | 526,561,528 | 502 MiB |
| `~/subsidence2025/subsidence.tar.gz` | 457,933,765 | 437 MiB |
| `~/pyxl/kraken/trading/kraken bitstamp/kraken/merged.csv` | 413,648,254 | 394 MiB |
| `~/.local/share/runner-cleanup-20261204-HmJEhsDD/runner-canary-preparation/Fedora-Cloud-Base-Generic-44-1.7.x86_64.qcow2.part` | 410,013,696 | 391 MiB |
| `~/chatgpt_amd64.deb` | 399,596,414 | 381 MiB |
| `~/.local/bin/agy` | 338,625,512 | 323 MiB |
| `/usr/lib/chatgpt/resources/app.asar` | 318,576,267 | 304 MiB |
| `/usr/lib/chatgpt/ChatGPT` | 315,575,520 | 301 MiB |

## Cleanup completed before this inventory

The initial Crostini reading was 57G used with only 322M available. Cache cleanup increased availability to approximately 1.9G, a net gain of about 1.6 GiB at that point.

Completed actions:

- Ran `sudo apt-get clean`.
- Removed npm content cache, pip cache, node-gyp cache, Winetricks cache and Firefox cache.
- Removed Claude installer staging and the older Codex temporary installer directory `codex-runtime-install-aS64OG`.
- Preserved installed runtimes, projects and downloaded media.

A subsequent authorized checkout cleanup removed seven clean GitHub checkouts, approximately 31 MiB by their directory readings:

- `~/claude0/SmsScheduler (3)`
- `~/claude0/SmsScheduler (4)`
- `~/gpt1/polyglot/br4/br1`
- `~/android-bssid-ssh`
- `~/fwknop_win`
- `~/alpine-pr29-final-acceptance`
- `~/alpine-pr26-reconciliation`

Checkouts identified with local changes or local branch commits were retained, including `~/bridge`. Final free space was approximately 1.8G; intervening writes and filesystem accounting mean this is not a precise subtraction of the preceding estimates.

## Verified MetaTrader Bases offload

**Completed:** 2026-12-12 at 16:41 UTC. SSH ran as Crostini user `willmoss26`, using that user's existing public-key identity to log in to remote account `root@192.168.2.3`. No SSH key or authentication configuration was changed.

| Item | Verified result |
|---|---|
| Local source | `~/.wine/drive_c/Program Files/Vantage International MT5/Bases` |
| Remote copy | `root@192.168.2.3:/srv/pool/incoming/crostini/metatrader-vantage-bases-20261212/Bases/` |
| Regular files | **1,305** |
| Directories | **151**, including the Bases root |
| Symlinks | 0 |
| Total regular-file lengths | **6,368,245,368 bytes (5.93 GiB)** |
| Transfer | `rsync -aH --protect-args --partial`; completed successfully |
| Verification | `rsync -aHnc --delete --itemize-changes` dry run exited 0 with **no itemized differences** |
| Remote count | Independently checked: **1,305 regular files** |
| Local state | Verified source tree removed; empty `Bases` directory recreated |
| Guest filesystem after cleanup | **57G capacity / 49G used / 7.6G available / 87% usage** |

MetaTrader/Wine process checks found no running terminal or Wine server before transfer and again before local removal. The rsync verification used checksums to compare file contents, with archive metadata and hard-link handling enabled. The `-n` flag made this verification a dry run: `--delete` checked for destination extras without removing remote data. No differences were reported.

Immediately before and after local removal, `df -B1 /` recorded:

| Measurement | Before | After | Change |
|---|---:|---:|---:|
| Used bytes | 58,874,388,480 | 52,483,932,160 | -6,390,456,320 |
| Available bytes | 1,782,669,312 | 8,160,346,112 | **+6,377,676,800** |
| Usage | 98% | 87% | -11 percentage points |

The free-space change is a guest measurement. The small difference between file lengths, used-space reduction and available-space increase reflects filesystem accounting and concurrent activity; no ChromeOS host-space recovery is claimed.

A JSON receipt containing source, destination, counts, byte total, completion time, verification result and before/after `df` output is saved in both locations:

- Local: `~/.wine/drive_c/Program Files/Vantage International MT5/Bases-offload-20261212.json`
- Remote: `root@192.168.2.3:/srv/pool/incoming/crostini/metatrader-vantage-bases-20261212/Bases-offload-20261212.json`

The remote copy is an offload, not a live-mounted replacement. MetaTrader can create fresh history in the empty local directory; archived history will require restoration for offline use or backtesting. No symlink or automatic remote mount was configured.

To restore, stop MetaTrader/Wine, ensure sufficient local free space, and run as the Crostini user:

```bash
rsync -aH --protect-args -e 'ssh -o BatchMode=yes' \
  root@192.168.2.3:/srv/pool/incoming/crostini/metatrader-vantage-bases-20261212/Bases/ \
  "$HOME/.wine/drive_c/Program Files/Vantage International MT5/Bases/"
```

Keep the remote archive until restoration has been verified. Container storage, other datasets, and downloaded media were not changed by this offload.

## Installer deletion and trading archive verification

**Completed:** 2026-12-12 at 16:46 UTC, after explicit authorization.

The following three local files were deleted. The extracted Vulkan SDK and installed ChatGPT application were retained.

| Deleted installer/archive | File bytes |
|---|---:|
| `~/vulk/vulkansdk-linux-x86_64-1.4.313.0.tar` | 2,067,609,600 |
| `~/chatgpt_amd64.deb` | 399,596,414 |
| `~/.local/share/runner-cleanup-20261204-HmJEhsDD/runner-canary-preparation/Fedora-Cloud-Base-Generic-44-1.7.x86_64.qcow2.part` | 410,013,696 |
| **Total installer file lengths** | **2,877,219,710 (2.68 GiB)** |

The local `~/pyxl/trading.zip` was already offloaded at:

```text
root@192.168.2.3:/srv/pool/incoming/chromeos/Downloads/trading.zip
```

Both copies had a file length of **614,917,137 bytes** and the same SHA-256:

```text
457a0ee823fb18f8ed95ad2ca1cd3a618344582edd303cdde58c2b4e9a805371
```

The remote hash and local hash were checked again immediately before removing the local duplicate. No new archive transfer was needed. The remote archive was preserved.

The four removed files total **3,492,136,847 bytes (3.25 GiB)** in file lengths. Guest filesystem measurements for this cleanup stage were:

| Measurement | Before installer/archive cleanup | After |
|---|---:|---:|
| Used bytes | 52,482,248,704 | 48,983,646,208 |
| Available bytes | 8,162,095,104 | 11,654,045,696 |
| Usage | 87% | 81% |

Available guest space increased by **3,491,950,592 bytes (3.25 GiB)** during this stage. These measurements do not establish ChromeOS host free-space recovery.

## Follow-up candidates

1. **Podman storage, 23G:** inspect images, containers and storage references through Podman before cleanup. `podman system df` did not return during the audit and was stopped. No container/image/volume pruning was performed, and no reclaimable-space figure is available. Do not manually remove the VFS layer directory.
2. **Vulkan TAR, 1.93 GiB:** deleted in the authorized follow-up; extracted SDK retained.
3. **ChatGPT Debian installer, 381 MiB:** deleted in the authorized follow-up; installed application retained.
4. **Partial Fedora image, 391 MiB:** deleted in the authorized follow-up.
5. **Playwright, 1.4G:** inspect project requirements before removing browser revisions.
6. **MetaTrader Bases, 6.0G at inventory time:** offload completed and verified as documented above. The remote archive preserves the history; the local directory is empty.

The Vulkan TAR, Debian installer and partial Fedora image total approximately **2.68 GiB of file lengths**. They were subsequently deleted in the authorized follow-up above; see its measured guest free-space change. Other user datasets, financial records, phone/media backups and installed tools were not removed. The verified local duplicate of `trading.zip` was removed after confirming the existing remote archive. Trading history was subsequently offloaded with verification as documented above.

## Reproducing the inventory

Run inside Crostini. These commands inspect the guest filesystem and do not delete data.

```bash
df -hT /
sudo du -xhd2 / 2>/dev/null | sort -h | tail -35
du -xhd2 "$HOME" 2>/dev/null | sort -h | tail -40

sudo find / -xdev -type f -size +300M -printf '%s\t%p\n' 2>/dev/null |
  sort -nr | head -35

du -xhd1 "$HOME/.local/share/containers/storage" 2>/dev/null
du -xhd1 "$HOME/.wine/drive_c/Program Files/Vantage International MT5" 2>/dev/null
```

The scans can take time in directory trees with many small files. A container-runtime usage query may require separate troubleshooting; a stalled query must not be interpreted as evidence that all stored layers are disposable.
