# Crostini disk-usage audit — 2026-12-12

## Scope and outcome

This report records a read-only inventory of the Debian Crostini filesystem after the cache and clean-checkout cleanup described below. It supplements the [2026-11-29 disk audit](fizz-disk-space-audit-20261129.md).

The scan stayed on the Crostini root filesystem using `du -x` and `find -xdev`. ChromeOS shared files under `/mnt/chromeos`, including downloaded media, were excluded.

At the end of the cleanup and during this inventory, `df -hT /` reported:

| Filesystem | Type | Capacity | Used | Available | Usage |
|---|---|---:|---:|---:|---:|
| /dev/vdc | btrfs | 57G | 55G | 1.8G | 97% |

No files were deleted during the inventory itself. The largest directory found was **23G of Podman VFS container storage**. Its reclaimable portion was not established.

## Measurement limits

- Directory figures below are rounded `du -h` output: G and M use binary units. Individual-file sizes come from byte counts returned by `find`, converted to GiB or MiB.
- Parent and child directory sizes overlap and must not be added together.
- Btrfs shared extents and compression can make summed `du` readings differ from physical filesystem usage. The scan reported 73G for `/` and 61G for the user home even though `df` reported 55G used. These are different accounting views, not additional disk capacity.
- Sizes identify investigation targets; they do not establish how much physical space deleting a directory would recover.
- Guest free space does not demonstrate corresponding ChromeOS host recovery or a successful VM disk shrink. Neither host recovery nor disk shrinking was measured in this audit.

## Largest directories

All paths beginning with `~` are relative to `/home/willmoss26`.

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

## Largest individual files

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

## Follow-up candidates

1. **Podman storage, 23G:** inspect images, containers and storage references through Podman before cleanup. `podman system df` did not return during the audit and was stopped. No container/image/volume pruning was performed, and no reclaimable-space figure is available. Do not manually remove the VFS layer directory.
2. **Vulkan TAR, 1.93 GiB:** verify that it is redundant with the extracted SDK and can be replaced if needed.
3. **ChatGPT Debian installer, 381 MiB:** check whether this downloaded installer is still required.
4. **Partial Fedora image, 391 MiB:** establish whether the interrupted download or test remains useful.
5. **Playwright, 1.4G:** inspect project requirements before removing browser revisions.
6. **MetaTrader Bases, 6.0G:** preserve required trading/backtest history. This is application data, not a general cache-cleaning target.

The Vulkan TAR, Debian installer and partial Fedora image total approximately **2.68 GiB of file lengths**. They remain present; this is a candidate total, not verified physical space recovery. User datasets, financial records, phone/media backups, installed tools and trading history were not removed.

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
