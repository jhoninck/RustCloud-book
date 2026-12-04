# RustCloud Build Manual — Stage 000: Factory-System Inspection and Hardware Acceptance

**Status:** Procedure prepared; **NOT EXECUTED**.
**Document version:** 1.0 — 2026-12-04
**Target hardware:** AMD Ryzen AI Max+ 395 (Strix Halo), **128 GB unified RAM**, **4 TB NVMe PCIe 4.0**.
**Factory operating system:** Unknown until verified; supplier may have installed Ubuntu 24.04.x LTS.
**Planned replacement:** Ubuntu **26.04.1 LTS Server** in [Stage 001](001-ubuntu-26.04.1-strix-halo.md).
**Prerequisite:** Trusted removable boot media, another trusted computer, and a separate removable evidence drive.
**Authority:** The RustCloud architectural book (`book/en/`); this document is an operational inspection procedure, not a change to that architecture.

> **Safety and trust boundary** — The factory OS is *untrusted*, regardless of where the machine was manufactured. Do not sign in, reset its password, run vendor scripts, install software into it, or connect it to RustCloud's trusted network. Inspect the machine from **your own verified Ubuntu Desktop Live USB**. Do not format, wipe, repair, unlock, resize, or mount the factory disk read-write during Stage 000. Stop whenever the identity of a disk, partition, filesystem, or operation is uncertain.

## 0. Purpose, order and exit conditions

This inspection answers four questions before the factory installation is replaced:

1. **Is the delivered hardware what was ordered?** Check CPU, RAM, NVMe capacity and identity, network devices, GPU, and available security/virtualization features.
2. **Does it boot trusted removable media independently of the factory OS?** Verify USB boot, firmware settings and basic host stability.
3. **What can be learned from the factory logs and configuration?** Review offline files for hardware faults and unusual services, *without treating their contents as proof of trustworthiness*.
4. **Can the SSD safely be selected for a subsequent clean installation?** Record its exact make, model, serial and partitions; Stage 000 never authorizes or performs a wipe.

**Stage 000 PASS:** Hardware inventory matches the order; trusted USB boots; the target SSD is unambiguously identified; there are no unresolved critical hardware errors; collected evidence and any uninspectable items are documented; the operator makes an explicit *separate* decision to proceed to Stage 001. If encryption prevents access to the factory logs, that is **INCONCLUSIVE**, not automatically a failure.

**Stage 000 BLOCKED:** Wrong or ambiguous storage target; unexpected CPU/RAM/capacity; persistent NVMe or machine-check faults; inability to boot trusted media; suspicious firmware changes that cannot be explained; or insufficient information for a safe reinstall.

## 1. Prepare trusted tools on a different computer

You need:

- **USB A — live inspection:** a verified **Ubuntu 26.04.1 Desktop amd64** installer/live image that offers **Try Ubuntu**. This is for temporary inspection only.
- **USB B — evidence:** a separate removable drive for a small, controlled diagnostic report. Label it unmistakably. Never use it as an installer destination.
- **Later, Stage 001:** a separately verified **Ubuntu 26.04.1 Server amd64** installation image (or another explicitly documented installer profile). The Desktop Live USB is not evidence that the Server image has been verified.
- A keyboard, display, stable power, and a place to record the chassis model, invoice/order details and firmware observations.

Download from Canonical's official [Ubuntu Desktop page](https://ubuntu.com/download/desktop), and follow [Canonical's image verification procedure](https://documentation.ubuntu.com/security/software-integrity/image-verification/). Verify the signed `SHA256SUMS` with the authentic Ubuntu image-signing key and verify the exact ISO hash **before** writing USB A. Do not trust a checksum copied from the same unverified download source without authenticating it. Follow the [official bootable-USB instructions](https://ubuntu.com/desktop/docs/en/26.04/how-to/create-a-bootable-usb-stick/) with a tool that identifies the **removable USB by capacity and model**.

Record before arrival or before first boot:

| Item | Expected / recorded |
|---|---|
| Ordered CPU | AMD Ryzen AI Max+ 395 |
| Ordered memory | 128 GB unified memory |
| Ordered storage | 4 TB NVMe PCIe 4.0 (manufacturer's decimal capacity) |
| Manufacturer / exact model | _Record on arrival_ |
| Product serial / asset label | _Keep privately_ |
| Live ISO filename / SHA-256 | _Record verified values_ |
| Signature verification | PASS / FAIL, key fingerprint verified independently |
| USB A brand / capacity | _Record_ |
| USB B brand / capacity | _Record_ |
| Date/time, operator | _Record_ |

**Do not boot the internal operating system merely to create a login account.** The live session gives access to its own temporary user and terminal. The factory account and password are unnecessary for an offline inspection of an unencrypted filesystem.

## 2. First power-on: inspect firmware before booting an OS

1. Leave Ethernet unplugged; do not connect to Wi-Fi or the trusted RustCloud network.
2. Photograph or record the chassis label and visible ports (keep serial numbers out of public reports).
3. Enter the UEFI/firmware menu using the manufacturer's documented key.
4. Record the firmware vendor, version/date, boot mode, Secure Boot state, TPM availability, and whether SVM/AMD-V and IOMMU/AMD-Vi options are visible. Record the drive model/capacity shown in firmware.
5. Choose the **one-time boot menu** to launch USB A in **UEFI mode**. Avoid changing boot order permanently or changing firmware configuration without a reason.
6. Choose **Try Ubuntu**. **Do not choose Install Ubuntu** and do not accept any installer partitioning or erase prompts.

**Stop gate:** If the USB will not boot, document the symptoms and seek the OEM's firmware instructions. Do not disable Secure Boot, flash firmware or alter storage mode as a first guess. A Secure Boot exception, if later necessary, must be recorded and reverted as appropriate.

## 3. Establish that you are in the live environment

Open a terminal from the Live Desktop. You should not need a password to inspect ordinary system information; `sudo` is typically configured in the live session. Do not create a persistent user on the factory installation.

```bash
cat /etc/os-release
uname -r
findmnt -no SOURCE,FSTYPE,OPTIONS /
systemd-detect-virt
lsblk -e7 -o NAME,PATH,SIZE,MODEL,SERIAL,TRAN,TYPE,FSTYPE,MOUNTPOINTS
```

**Expected:** `/` is the live environment (typically an overlay or live-media-backed root), not the internal factory Ubuntu root. The live Ubuntu version/kernel reflects **USB A**, not the installed factory version. Check that the internal NVMe is not already mounted by the graphical desktop. If it has been mounted automatically, stop and document before continuing; a rigorous read-only examination requires known mount options.

## 4. Inventory the machine — without opening the factory filesystem

These commands inspect the currently running trusted live kernel and detected hardware; they do not prove that the factory OS is healthy or authentic.

```bash
lscpu | sed -n '1,45p'
free -h
sudo dmidecode -t system -t baseboard -t bios -t memory 2>/dev/null | less
lsblk -e7 -o NAME,PATH,SIZE,MODEL,SERIAL,TRAN,TYPE,FSTYPE,MOUNTPOINTS
sudo blkid
lspci -nnk | grep -A4 -Ei 'vga|display|3d|ethernet|network|nvme|non-volatile'
ip -br link
ls -l /dev/kvm /dev/tpm* 2>/dev/null || true
sudo journalctl -k -b -p warning --no-pager | tail -n 120
```

**Interpretation:**

- Verify **Ryzen AI Max+ 395**; **approximately 128 GB installed** may display less available RAM because some memory is reserved by firmware and graphics.
- Confirm the **Radeon 8060S** or the precise integrated GPU identifier reported by `lspci`; recognize that a GPU PCI listing is not a ROCm acceptance test.
- A marketed **4 TB** SSD ordinarily appears around **3.64 TiB** in binary units; confirm model and **serial**, not capacity alone.
- Record NIC models, firmware version, CPU virtualization capabilities, Secure Boot state (`mokutil --sb-state` if available) and TPM. A detected `/dev/kvm` does **not** prove Cloud Hypervisor guest compatibility.
- Review the live kernel warnings for PCIe, NVMe, ACPI, IOMMU, GPU, memory or firmware faults. Differentiate harmless probes from repeatable faults.

If tools such as `dmidecode`, `nvme`, `smartctl` or `mokutil` are absent from the live image, **do not install them into the factory OS**. Either use available read-only commands or document the missing check. Installing a tool into the *RAM-backed live environment* may be acceptable later from a trusted source, but is unnecessary for the first offline pass.

### 4.1 Storage-health observations

Start with read-only information:

```bash
lsblk -d -o NAME,PATH,SIZE,MODEL,SERIAL,ROTA,TRAN
sudo dmesg --level=err,warn | grep -Ei 'nvme|pcie|i/o error|timeout|reset|aer' | tail -n 80 || true
```

If `nvme-cli` is already available **and the identified internal NVMe is `/dev/nvme0n1`**, a read-only SMART log can be requested with `sudo nvme smart-log /dev/nvme0n1`. Substitute the *actual* discovered device path. Record critical warnings, media/data integrity errors, percentage used and temperature. Do **not** run NVMe format, sanitize, firmware-update, write benchmarks or filesystem repair in Stage 000.

## 5. Identify the factory system partitions

Run:

```bash
lsblk -e7 -o NAME,PATH,SIZE,MODEL,SERIAL,TYPE,FSTYPE,UUID,MOUNTPOINTS
sudo blkid
sudo fdisk -l  # read-only partition-table inspection
```

Write down: the complete internal device path, model, serial, partition numbers, sizes, filesystem types and whether the root appears to be **plain ext4**, **LVM**, **LUKS encrypted**, **btrfs**, **ZFS**, or something else.

**Do not assume** `/dev/nvme0n1p2` is root. Do not open files in the graphical file manager by double-clicking partitions: it may mount them with defaults unsuitable for evidence preservation. Read the correct path from `lsblk` before using any of the examples below.

### 5.1 Plain ext4 root: explicitly read-only mount

Only if the root partition was conclusively identified as ext4, for example `/dev/nvme0n1p2`:

```bash
sudo mkdir -p /mnt/rustcloud-factory
sudo mount -t ext4 -o ro,noload /dev/nvme0n1p2 /mnt/rustcloud-factory
findmnt /mnt/rustcloud-factory
```

**Replace the example partition path with the actual one.** The Linux kernel warns that plain read-only ext4 mounts may still replay a journal; `ro,noload` suppresses that replay. This can leave recently uncommitted metadata unseen. If the mount fails or the result does not resemble a Linux root (`etc`, `usr`, `var`), unmount and stop; do not try repair commands.

### 5.2 LUKS, LVM or other filesystem

- **LUKS encryption:** without a legitimate unlock secret, stop. There is no need to bypass encryption or reset the factory account. The reason is *factory logs unavailable due to encryption*; complete hardware checks from the Live USB instead.
- **LVM:** inspect with `sudo pvs`, `sudo vgs`, `sudo lvs` *if those tools exist*. Activating groups or volumes and selecting mount options requires reviewing the actual layout; do not copy ext4 commands onto an unidentified logical volume. A normal LVM activation is not a factory login, but do not perform it until the volume identity is clear.
- **btrfs, ZFS, unusual or damaged filesystems:** use the filesystem-specific no-replay/read-only procedure established for that exact layout or stop. Do not assume ext4's `noload` option applies elsewhere.
- **BitLocker/Windows/unknown partitions:** do not attempt to convert or repair the filesystem. Record and escalate the unexpected layout.

## 6. First priority: read factory syslog and offline journal

These commands operate only if the factory root was **successfully mounted read-only** at `/mnt/rustcloud-factory`. They are *reading data on an untrusted disk* with tools from the live OS, **not executing factory binaries**.

### 6.1 Confirm factory release without logging into it

```bash
cat /mnt/rustcloud-factory/etc/os-release
ls -lah /mnt/rustcloud-factory/var/log/ | head -n 80
```

Record the actual Ubuntu version (which may be 24.04.5 LTS or another release) and timestamps. Do not confuse these with `cat /etc/os-release` from the live session.

### 6.2 Read traditional syslog, if present

```bash
if [ -f /mnt/rustcloud-factory/var/log/syslog ]; then
  sudo tail -n 300 /mnt/rustcloud-factory/var/log/syslog
else
  echo 'No /var/log/syslog present; check persistent systemd journal.'
fi
```

If rotated compressed logs exist, inspect their names first:

```bash
sudo find /mnt/rustcloud-factory/var/log -maxdepth 1 -type f \
  \( -name 'syslog*' -o -name 'kern.log*' -o -name 'auth.log*' \) -print
```

For **one identified** `.gz` file, `sudo zcat /mnt/rustcloud-factory/var/log/syslog.2.gz | tail -n 300` is an example. Use the actual filename. Do not run `zcat` over filenames that do not exist.

### 6.3 Read persisted systemd journals offline

```bash
sudo ls -ld /mnt/rustcloud-factory/var/log/journal 2>/dev/null || true
sudo journalctl --directory=/mnt/rustcloud-factory/var/log/journal \
  --list-boots --no-pager
sudo journalctl --directory=/mnt/rustcloud-factory/var/log/journal \
  -p warning --no-pager | tail -n 250
```

These commands work only if persistent journal files exist. A missing directory or zero historical boots does **not** establish that the factory OS never ran; its journal may have been stored in RAM, deleted or rotated. Do not `chroot` into the factory image or start its services to generate new logs.

### 6.4 What to flag

| Category | Examples to investigate | Limit of inference |
|---|---|---|
| Storage | NVMe timeouts/resets, I/O errors, filesystem errors | Absence in logs does not prove SSD health |
| CPU/memory | machine-check events, EDAC reports, unexplained crashes | Hardware self-tests may still be necessary |
| Boot/firmware | ACPI failures, TPM/Secure Boot issues, recurring firmware warnings | Firmware cannot be validated from OS logs alone |
| GPU | `amdgpu` faults, firmware-loading failures, PCIe errors | Does not establish ROCm compatibility |
| Network | unexpected listeners, repeated link resets, unexplained connections | Logs are untrusted and may be incomplete |
| Accounts/services | unknown administrator accounts, system units or scheduled jobs | An unknown item is not proof of compromise |
| Persistence | unfamiliar auto-start services or package sources | Investigate with evidence; do not execute them |

**Important:** Do not publish complete `auth.log`, full journals, usernames, IP addresses, MACs, serials, Wi-Fi names, tokens or passwords. Review privately; redact before sharing.

## 7. Inspect configuration as data, not executable software

If the read-only mount is available, check for unexpected startup configuration and package repositories. **Do not execute the files being inspected.**

```bash
sudo ls -lah /mnt/rustcloud-factory/etc/systemd/system/
sudo ls -lah /mnt/rustcloud-factory/etc/apt/sources.list.d/
sudo ls -lah /mnt/rustcloud-factory/etc/cron.d/ 2>/dev/null || true
sudo ls -lah /mnt/rustcloud-factory/etc/ssh/ 2>/dev/null || true
sudo ls -lah /mnt/rustcloud-factory/home/ 2>/dev/null || true
```

Optionally read small text service-unit files or repository `.sources`/`.list` files using `sed` or `less`; **do not run shell scripts, binaries, or unfamiliar installers**. An unexpected vendor service is an item for assessment, not automatically malicious. Do not attempt to log into or alter the factory OS to “clean it up”; the next stage replaces its storage installation.

## 8. Preserve a minimal evidence record on USB B

Create a private inspection record consisting of: exact device/firmware inventory, live OS/kernel version, disk layout, notable log excerpts and any failures/inconclusive tests. **Avoid copying the entire factory filesystem or unredacted journals** without a specific reason and a secure evidence-handling plan.

1. Unmount the factory filesystem when finished: `sudo umount /mnt/rustcloud-factory` (only if you mounted it).
2. Connect **USB B** and identify its model, size, serial and mount point with `lsblk` and `findmnt`.
3. Confirm that USB B is **not the internal 4 TB SSD** and is already mounted writable by the live desktop. Do not repartition or format a drive during this inspection.
4. Copy a manually prepared, redacted Markdown summary and, if necessary, selected diagnostic excerpts from the live session to USB B. Never run copied executable content.
5. Record a SHA-256 for each evidence file to detect later accidental changes: `sha256sum /path/to/evidence-file`.
6. `sync` and eject USB B normally. Store it separately from the machine. Keep serial numbers and raw logs in a private location.

A live session is ephemeral: **do not assume files saved to its home directory will survive shutdown**. Also be aware that copying data to USB B is an intentional write to USB B; Stage 000's no-write rule concerns the **factory internal SSD**.

## 9. Final inspection report and decision gate

Fill this table before contemplating Stage 001:

| Acceptance item | Result: PASS / FAIL / INCONCLUSIVE | Evidence or private note |
|---|---|---|
| Verified genuine Ubuntu Desktop Live USB | | |
| Booted from USB without factory login | | |
| Manufacturer/model and firmware recorded | | |
| Ryzen AI Max+ 395 identified | | |
| Approximately 128 GB installed RAM identified | | |
| 4 TB NVMe model **and serial** identified | | |
| SSD partition layout understood | | |
| Radeon GPU and driver/probe status recorded | | |
| Wired/wireless interfaces identified | | |
| Secure Boot, TPM, SVM and IOMMU states recorded | | |
| Live boot kernel warnings inspected | | |
| SSD SMART/health checked or limitation recorded | | |
| Factory OS version identified, if accessible | | |
| Factory syslog/journal inspected, or access limitation recorded | | |
| Unfamiliar services/repositories assessed, if accessible | | |
| No unresolved critical hardware or boot fault | | |
| Evidence secured on separate USB | | |
| Exact intended Stage 001 erase target confirmed | | |

**Disposition:** `[ ] ACCEPT Stage 000`  `[ ] BLOCK / INVESTIGATE`  `[ ] INCONCLUSIVE — record exceptions`
**Date / operator:** ____________________
**Machine model / private asset reference:** ____________________
**Observed factory Ubuntu version:** ____________________
**Intended installation target (full model + serial; keep private):** ____________________
**Outstanding issues:** ____________________

### Explicit handover — no wipe yet

Only after Stage 000 is approved, proceed to [Stage 001: Install Ubuntu 26.04.1 LTS on Strix Halo](001-ubuntu-26.04.1-strix-halo.md). Reverify the **Server installation ISO and signature**, confirm the exact intended internal drive and its model/serial in the installer, confirm independent backups or absence of valuable data, and review the **final destructive partitioning summary** before accepting it. If the actual disk selection differs from the Stage 000 inventory, **STOP**.

A fresh installation replaces the factory operating system on the selected disk. It is not proof of an untouched UEFI firmware image or option-ROM firmware. Assess firmware provenance using the OEM's authentic update/recovery procedures if there is specific evidence requiring that work; do not flash firmware indiscriminately.

## 10. References and cautions

- Canonical: [Try Ubuntu Desktop 26.04](https://ubuntu.com/desktop/docs/en/26.04/tutorial/try-ubuntu-desktop/).
- Canonical: [Ubuntu Desktop 26.04 download](https://ubuntu.com/download/desktop).
- Canonical: [Bootable USB procedure](https://ubuntu.com/desktop/docs/en/26.04/how-to/create-a-bootable-usb-stick/).
- Canonical: [Ubuntu image integrity verification](https://documentation.ubuntu.com/security/software-integrity/image-verification/).
- systemd: [`journalctl` offline journal options](https://www.freedesktop.org/software/systemd/man/latest/journalctl).
- Linux kernel: [ext4 and `ro,noload` safety warning](https://docs.kernel.org/admin-guide/ext4.html).
- RustCloud: [Stage 001 Ubuntu Server procedure](001-ubuntu-26.04.1-strix-halo.md).

**Status of every test in this document:** NOT RUN as of this draft. Findings must be entered after physical receipt and inspection of the machine. This is not a firmware security certification or a forensic chain-of-custody process.
