# ChromeOS Fizz disk-space incident: findings and recovery plan (2026-11-29)

**Status:** initial diagnostic audit completed before remediation. A later 2026-11-29 follow-up records a verified external archive offload and selected Downloads deletions. Virtual-disk shrink was not reported as completed. See the dated addendum below.  
**Host:** ChromeOS Fizz, `/mnt/stateful_partition`. **Guest:** Debian 12 Crostini (`termina`, home `/home/willmoss26`).  
**Objective:** return the host to a comfortable free-space margin (initial target 10–15 GiB or more) while protecting trading data, development environments, and backups.

## Executive findings

- The ChromeOS stateful filesystem reports **109G total, 100G used, 3.4G available, 97% used** (`df -h`). Values are `df` rounded and may not sum arithmetically because of reservations and rounding.
- The stateful directory scan (`du -xhd1`) reports **101G** traversed, including **93G** under `/mnt/stateful_partition/home`. These `du` readings are not a separate physical usage accounting; the encrypted user home is the dominant component.
- The user-visible `Downloads` directory accounts for **22G**, including an **OPPO** folder of **7.8G**, many large media files, installers, SDK archives, ZIPs and a partial `.crdownload`. **Do not automatically delete personal media, phone backups, trading archives or tax/financial files.**
- The Termina VM's raw image is approximately **57.0 GiB** (reported by `vmc list` as **61,203,714,048 bytes**). `vmc list` reports a **minimum shrinkable size of 56,693,555,200 bytes (~52.80 GiB)** at observation time: a **theoretical ~4.20 GiB shrink headroom** before cleanup. This is *not* a completed shrink or a guarantee of physical-space recovery.
- The Crostini filesystem reports roughly **57G capacity, 45G occupied, 11G available** (`df -h`); a scoped `du -xhd1 /` reports **44G**. Its `/home` is **32G**, `/usr` **9.6G**, `/opt` **1.2G**, and `/var` **705M**.
- `lsblk -D` shows **zero discard granularity and maximum discard** for `vda`, `vdb`, and `vdc`. Thus, file deletion inside the guest cannot be assumed to release corresponding host blocks through TRIM. Check the native VM resize capability and observe the actual host `df` after any operation.
- All diagnostic shell results exited 0, although the `rustup` command in one run was **not found in PATH**; the executable exists at `~/.cargo/bin/rustup`. No destructive operation has been run.

## Evidence snapshots

### ChromeOS physical host

| Observed component | Measurement | Notes |
|---|---:|---|
| Stateful volume | 109G total / 100G used / 3.4G available (97%) | `df -h /mnt/stateful_partition` |
| `/mnt/stateful_partition/home` | 93G | Encrypted home storage dominates |
| `/mnt/stateful_partition/dev_image` | 3.2G | Developer image: do not indiscriminately remove |
| `/mnt/stateful_partition/cros_sign_backups` | 673M | ChromeOS signing/backup data: do not delete without role-specific review |
| `~/MyFiles/Downloads` | 22G | Included inside the home figure, **not additive** |
| `~/MyFiles/Downloads/oppo` | 7.8G | Phone/media data; archive only after verifying a usable backup |
| `~/MyFiles/Downloads/vlc-wayland-test.MBUHU0` | 740M | Development test artifacts; investigate before deletion |
| `~/MyFiles/Downloads/koinly` | 613M | Financial application/data; protect |
| Termina raw image | 61,203,714,048 bytes | `vmc list`; some host command outputs show the file itself at 61,203,283,968 bytes |
| Minimum shrinkable size | 56,693,555,200 bytes | `vmc list`; re-query after any guest cleanup |
| Raw file allocated blocks | 119,538,504 x 512 bytes | ~61.20 billion allocated bytes (`stat`); close to raw image file length |

Large Downloads files observed include a **673M Debian netinstall ISO**, **382M ChatGPT Debian package**, **326M Linux Vulkan SDK archive**, **271M Alpine ISO**, **242M Windows Vulkan SDK installer**, **200M LibreOffice archive**, a **272M incomplete ISO download**, and a **587M trading ZIP**. These are *candidates for assessment*, not authorizations to delete. There are also multiple user media files individually over 300M–1.4G, which should be treated as personal data. A directory depth breakdown does not account for all files directly within Downloads; the subsequent largest-file scan identified some of them.

### Crostini guest

| Component | Observed usage | Notes |
|---|---:|---|
| `/home/willmoss26` | 32G | Most guest data |
| `~/.wine` | 7.2G | MT5 is the main contributor |
| Vantage International MT5 installation | 6.3G | Predominantly market history |
| `.../Bases/VantageInternational-Live 4/history` | **5.9G** | Keep if offline history, backtesting, or bandwidth is important |
| `~/vulk` | **3.9G** | ~2.0G extracted SDK plus ~2.0G uncompressed `vulkansdk-linux-x86_64-1.4.313.0.tar` |
| `~/pyxl` | 2.9G | Project/data: do not blanket-delete |
| `~/.cache` | 4.5G | Includes active/possibly re-creatable runtime assets |
| `~/.cache/codex-runtimes` | 2.0G | 1.8G primary runtime + 272M temporary installer; protect primary |
| `~/.cache/ms-playwright` | 1.4G | Chromium 1248 (403M), 1234 (389M), headless shells 1248 (273M), 1234 (262M) |
| `~/.cache/mozilla` | 481M | Prefer cleaning when related applications are closed |
| `~/.cache/claude` | 297M | Inspect before cleaning |
| `~/.cache/pip` | 245M | Typically reconstructible |
| `~/.rustup/toolchains` | 1.3G | Stable x86_64 GNU toolchain; leave unless unused |
| `/var/cache/apt/archives` | 201M | APT package cache |
| `/var/log/journal` | 100M | Not a major priority |

**MT5 subdirectories:** the `history` directory is 5.9G, while `ticks` is only 6.2M, and MQL5 scripts, indicators, experts and config together are much smaller. The dominant recovery opportunity is historical server data, **not** MT5 executable or logs. Before changing it, confirm the terminal is stopped, identify symbol/timeframe files, and preserve any indispensable offline history. The broker may need to re-download purged history; a trading/backtest workflow may depend on its continuity.

**Vulkan:** the extracted SDK folder and a 2.0G TAR coexist. If the archive is merely an extraction source and can be reobtained, it is a comparatively low-risk candidate after checking its role in local builds.

**Playwright:** two Chromium revisions and their paired headless shells are present. Do not assume either revision is obsolete solely because of its number: inspect pinned Playwright versions and project requirements before any browser-cache pruning.

**Activity:** the spot-check `ps` query for Wine, MT5, Chromium, Codex and Playwright returned no matching process. That is not proof that files cannot be in use later.

## Recommended remediation, staged by risk

### Stage 0 — prerequisites and protection

1. Record baseline `df -h` on host and guest, `vmc list`, `lsblk -D`, plus intended file locations and sizes.
2. Ensure a verified *external* copy of irreplaceable user, phone, finance, and trading data. With only 3.4G currently available on ChromeOS, **do not attempt a large same-disk VM export/backup**.
3. Avoid deleting or directly truncating `termina`'s `.img`, deleting `/mnt/stateful_partition/home/.shadow`, or changing partition/ChromeOS signing directories. Do not zero-fill the guest filesystem: it risks exhausting this almost-full host.
4. Confirm processes are stopped before considering any app-managed cache cleanup. Use narrowly scoped changes and re-measure after each.

### Stage 1 — recover host space directly

- Start with **replaceable installers, completed downloads, test artifacts and temporary files** in ChromeOS Downloads, after confirming they are not active and do not hold unique data.
- Consider archiving the 7.8G OPPO directory and large personal media **to externally verified storage**, rather than deleting them. Keep financial and trading archives unless specifically authorized.
- This stage has the clearest opportunity to increase *physical host* free space immediately, independently of Crostini discard behavior.
- Recheck `df -h /mnt/stateful_partition` after each action. Do not sum nested `du` sizes.

### Stage 2 — reduce Crostini occupied data cautiously

- Verify that the Vulkan TAR is redundant with the extracted SDK; it accounts for **~2.0G** of guest space.
- Identify disposable browser revisions with the Playwright package manager / project lockfiles. An older Chromium + shell pair is approximately **0.64G**, but only if no workloads require it.
- Consider `python3 -m pip cache purge` and `sudo apt-get clean` after confirming package-retrieval tolerance (roughly 245M + 201M observed).
- Review isolated temporary Codex installer files (~272M), not the ~1.8G primary runtime.
- Treat MT5 history (~5.9G) as **optional, high-impact, user-approved only**. Export or preserve historical market data if required. Never bulk-delete all MT5 `Bases`, account configuration, MQL5 code, or Wine prefix.
- Re-measure guest `df`, `du`, and host `vmc list`. Guest free-space gains **do not guarantee host recovery**.

### Stage 3 — native Termina disk shrink, only after backup and fresh preflight

- `vmc --help` advertises `vmc resize <vm name> <size>` (native disk resize capability). `vmc disk-op-status` was called with `--help` and returned *Unknown command uuid*; it requires a real operation UUID, not a generic help flag.
- Re-read `vmc list` and use its **new** minimum shrinkable size as a hard lower-bound, with extra headroom for future writes. The baseline minimum is ~52.8 GiB, so any illustrative **45 GiB** target is **not presently supported**.
- Verify supported size units and operational state per the local `vmc` implementation. Arrange a valid external guest backup/restore path, stop workloads, and plan a maintenance period before running resize. Do not run an unvalidated generic shrink command.
- Perform a *single* conservative native resize, monitor until complete, and confirm guest filesystem integrity, app startup, guest free space and host physical `df`. Record before/after results.
- The theoretical baseline difference of about **4.2 GiB** must not be represented as confirmed physical recovery. The actual result could be smaller or need additional system behavior.

### Stage 4 — ongoing management

- Keep a host free-space target of at least **10–15 GiB** where feasible, preferably more before VM upgrades, large browser builds or exports.
- Monitor `df -h /mnt/stateful_partition`, `vmc list`, guest `df -h /`, Downloads size, MT5 history, Playwright versions, and SDK archives.
- Add a periodic *read-only* low-storage report with thresholds and human approval for any removal/resizing; never automate deletion of personal or trading data.
- Where practical, keep large historical datasets or installer archives on separately backed-up external media.

## Safe verification commands (read-only)

**ChromeOS host (crosh/host shell):**

```bash
df -h /mnt/stateful_partition
vmc list
du -xhd1 /home/chronos/user/MyFiles/Downloads 2>/dev/null | sort -hr | head -30
sudo du -xhd1 /mnt/stateful_partition 2>/dev/null | sort -hr
```

**Crostini Debian guest:**

```bash
df -h /
lsblk -D
du -xhd1 "$HOME" 2>/dev/null | sort -hr | head -30
du -xhd2 "$HOME/.wine/drive_c/Program Files/Vantage International MT5/Bases" 2>/dev/null | sort -hr | head -30
du -xhd1 "$HOME/.cache" 2>/dev/null | sort -hr
```

## Acceptance criteria for resolution

- Host stateful partition free space exceeds an agreed threshold (initially 10–15 GiB), with measurements recorded.
- Crostini boots and mounts cleanly, guest applications and development runtimes still work, MT5 data either remains intact or has documented user-approved retention.
- If resized: `vmc list` shows the new virtual disk size and a valid minimum, and **host `df` confirms actual bytes recovered**. Do not treat `du` or guest `df` as physical recovery evidence.
- Rollback/restore procedure tested, or a documented reason and risk acceptance recorded.
- Any deleted items have explicit approval and verified retention/backups where required.

## Open questions / risks

1. Which MT5 historical symbols/timeframes must be retained for offline analysis?
2. Which Playwright revisions are required by current repositories?
3. Is the Vulkan TAR used by any repeatable offline build/install workflow?
4. Is external storage ready for a reliable backup before VM resize?
5. What resize target is permitted by the **post-cleanup** `vmc list` output?
6. Does the chosen resize operation actually return host physical capacity on this ChromeOS build?

## Provenance

Measurements are from interactive ChatGPT Browser + Shell Bridge diagnostics on **2026-11-29**, using `df`, `du`, `find`, `stat`, `vmc list`, `vmc --help`, `lsblk -D` and `ps`. No cleanup, disk shrink, VM export, reboot or partition modification was performed during these measurements. Sizes shown as G/M are rounded utility output; GiB conversions from exact VM byte counts are approximate.


## Addendum — 2026-11-29 completed archive offload to Alpine Linux

**Source and scope:** This is a retrospective record of the subsequent 2026-11-29 ChatGPT Browser + Shell Bridge discussion and reported execution, rather than an action performed during the earlier diagnostic snapshot. The initial audit's "no cleanup" provenance applies *only to that earlier snapshot*. The original measurements are preserved above as a before-state; they must not be mistaken for post-cleanup capacity.

### Destination host and storage

- Alpine Linux **3.22.2** received files across the **direct Ethernet** connection, rather than via an internet/cloud transfer.
- The user-designated target storage was **\`/dev/sdf\`**, **not** a raw disk to overwrite. It was in use by the Alpine host's existing LVM storage; the relevant mounted filesystem was **\`/dev/mapper/vg0-lv_root\`**. The file transfer went through the mounted filesystem at **\`/srv/pool/incoming/chromeos/Downloads/\`**, not to the raw \`/dev/sdf\` block device.
- Baseline reported for that filesystem: **911.4 GiB capacity**, **150.6 GiB used**, **714.4 GiB available** (filesystem capacity and available space need not sum with used space because of reserved space/metadata).
- After transfer, reported available space was **712.9 GiB**. The ~1.5 GiB decrease is consistent with the archived payload. **No dedicated /dev/sdf partition-table, PV, or block-device byte-capacity capture is reproduced here**; 911.4 GiB is the observed mounted root filesystem size, not a claimed exact hardware size of \`/dev/sdf\`.
- The operation did **not** create a RAID array or format/overwrite \`/dev/sdf\`.

### Completed transfers (reported and checksum-verified)

All seven archives were moved to \`/srv/pool/incoming/chromeos/Downloads/\`. The transfer report states **7/7 SHA-256 checksum matches**, followed by removal of their ChromeOS source copies. Individual hashes were recorded in the **Alpine-side** manifest, rather than reproduced in the discussion.

| Archive in ChromeOS Downloads | Reported size | Result |
|---|---:|---|
| \`trading.zip\` | 586.4 MiB | Moved; SHA-256 matched |
| \`95ef87cb…13ae7040ec444147bb36515d4ce0f7e2.zip\` | 398.3 MiB | Moved; SHA-256 matched; middle of basename abbreviated in discussion |
| \`lumenpnp-4.2.0.zip\` | 274.4 MiB | Moved; SHA-256 matched |
| \`Archive.zip\` | 80.9 MiB | Moved; SHA-256 matched |
| \`CARRENT.zip\` | 77.7 MiB | Moved; SHA-256 matched |
| \`ScanToApplication1.zip\` | 76.5 MiB | Moved; SHA-256 matched |
| \`manual-pick-and-place-machine-model_files.zip\` | 64.7 MiB | Moved; SHA-256 matched |

**Total reported transferred:** approximately **1.52 GiB**. The reported peak throughput was **111.8 MB/s (~895 Mbps)** on the direct Ethernet link. This rate was a peak observation, not necessarily the transfer-wide mean.

Alpine-side evidence paths recorded in the completion report:

- \`/srv/pool/incoming/chromeos/manifests/transfers-20261129.tsv\` — transfer inventory and per-file checksums.
- \`/srv/pool/incoming/chromeos/manifests/deletions-20261129.log\` — deletion inventory.

Those log contents and the complete SHA-256 digests have **not** been independently re-read in this documentation update; the above status reflects the earlier execution report.

### Other ChromeOS Downloads cleanup recorded the same day

The subsequent discussion reported deletion of **nine** selected *replaceable* downloads/test artifacts, separate from the seven verified archives: the Debian netinstall ISO; Alpine installation ISO; \`chatgpt_amd64.deb\`; the PDF Arranger Windows MSI; \`vlc-wayland-test.MBUHU0\`; the Linux Vulkan SDK installer/archive; the Windows Vulkan SDK installer; an incomplete LiveGUI ISO download; and a LibreOffice archive. Exact recorded basenames and evidence of the deletions belong in the Alpine-side \`manifests/deletions-20261129.log\`; descriptive names here intentionally avoid claiming missing exact basenames.

**Explicit protections followed:** the **\`oppo\`** phone/media directory (previously measured ~7.8 GiB) was **not moved**; **MT5 trading data** and its historical data were **not deleted**. The completed offload here concerns large archive files in ChromeOS Downloads, **not** bulk removal of Crostini \`~/.wine\`, \`~/pyxl\`, or the virtual-disk image.

### Reported result and boundaries

| ChromeOS stateful filesystem | Before (initial audit) | After reported offload and cleanup |
|---|---:|---:|
| Free space | 3.4 GiB (reported as \`df -h\` rounded) | 7.6 GiB |
| Occupancy | 97% | 93% |
| Change in free space | — | ~4.2 GiB regained |

The **~4.2 GiB** host-space recovery includes both the transferred/source-removed archives and the nine separate deletions; it should **not** be attributed entirely to the 1.52 GiB offload. These are reported 2026-11-29 results, not new live measurements. The original Crostini VM shrink and direct block reclamation issues remain separate: **no \`vmc resize\` completion or guest virtual-disk shrink was established** by this addendum.

For a fresh verification on Alpine, inspect the mounted filesystem and on-disk manifests (read-only):

\`\`\`sh
findmnt -T /srv/pool/incoming/chromeos/Downloads
lsblk -f /dev/sdf
df -h /srv/pool/incoming/chromeos/Downloads
cat /srv/pool/incoming/chromeos/manifests/transfers-20261129.tsv
cat /srv/pool/incoming/chromeos/manifests/deletions-20261129.log
\`\`\`

**Evidence qualification:** the seven transfers, checksum success, resulting capacity, nine deletions, and protected exclusions are recorded from the 2026-11-29 completion discussion. This update does not independently access either machine and makes no claim that current filesystem contents match that historic report.
