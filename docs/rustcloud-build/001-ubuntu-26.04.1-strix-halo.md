# RustCloud Build Manual — 001: Ubuntu 26.04.1 LTS on AMD Strix Halo

**Document status:** Installation procedure / hardware qualification checklist (not yet executed on a particular unit)  
**Document version:** 0.1 · 2026-12-03  
**Target:** AMD Ryzen AI Max / Max+ 300-series (Strix Halo) bare-metal PC  
**Baseline OS:** Ubuntu Server 26.04.1 LTS, amd64, UEFI  
**Scope:** firmware preparation → verified install media → OS installation → updates → read-only hardware checks → acceptance record  
**Out of scope:** production ROCm, NPU runtime, KVM guest deployment, containers, NATS, RustCloud modules, unattended provisioning.

> **Safety:** Installing an OS can irreversibly erase storage. This procedure assumes a **dedicated RustCloud installation disk**. Do not select any erase/repartition option until you have identified the disk by model, serial and capacity and backed up any data. BIOS choices vary by vendor: record settings rather than blindly copying other Strix Halo systems.

## 0. Decision and acceptance criteria

We start with **Ubuntu Server** to give RustCloud a predictable host without a desktop session. Ubuntu Desktop 26.04.1 can be installed instead when local display/UI evaluation is required; that is a separate profile. No blanket certification of every Strix Halo chassis is implied.

**Stage 001 is accepted when**:

- The exact motherboard/chassis, Ryzen AI Max model, BIOS/UEFI revision, memory and NVMe model have been recorded.
- The installation image and its signed checksums have been checked.
- The machine boots Ubuntu 26.04.1 LTS via UEFI, with no critical boot/storage errors.
- Package updates are applied and the machine has rebooted into its updated kernel.
- CPU, memory, NVMe, networking, AMD graphics PCI device, TPM (if present) and IOMMU status have been inventoried.
- No production GPU compute, VM, AI or tenant workload has been enabled yet.

## 1. Equipment and preflight

Prepare:

1. Strix Halo machine, stable power, monitor/keyboard for initial provisioning, and wired Ethernet if available.
2. A dedicated NVMe/SSD for RustCloud; a verified independent backup of anything previously on it.
3. An **8 GB or larger** USB drive (its content will be erased).
4. A separate trusted computer to download and verify the ISO and write USB media.
5. A password manager or offline vault to record the disk-unlock passphrase and initial administrator credentials.

Record the following **before installation**, using OEM labeling, BIOS information or the existing OS:

| Inventory field | Actual value |
| --- | --- |
| Manufacturer, product / chassis and serial | _fill in_ |
| AMD processor model (e.g., AI Max+ 395) | _fill in_ |
| BIOS/UEFI vendor and firmware version | _fill in_ |
| Installed RAM (GB) and OEM memory allocation settings | _fill in_ |
| Target NVMe model, serial and size | _fill in_ |
| Wired and wireless adapter model | _fill in_ |
| TPM present / version | _fill in_ |
| Installation ISO filename and SHA-256 | _fill in_ |
| Secure Boot state | _fill in_ |
| IOMMU/SVM settings | _fill in_ |

**Why model identification matters:** Strix Halo machines differ in BIOS configuration, memory carve-out, USB controllers, network devices and thermals. A procedure that succeeds on one OEM system is not proof of support on another.

## 2. Firmware setup — inspect, do not guess

Enter the vendor's UEFI setup (often F2, Delete or Esc) and record settings. Do not flash firmware merely because an update exists; review OEM release notes and recovery instructions first.

- Boot mode: **UEFI**. Preserve EFI boot support; avoid enabling legacy CSM unless the OEM requires it for a diagnosed issue.
- Storage: confirm the target NVMe is visible and verify its serial/capacity.
- CPU virtualization: enable **SVM** if available; enable **IOMMU** if available. These prepare for later KVM testing and do not themselves prove passthrough support.
- Secure Boot: **prefer enabled** when the machine boots the Ubuntu installer and installed kernel correctly. Do not disable it solely to simplify experimental GPU module installation; record any diagnostic exception and restore the intended policy.
- TPM 2.0: leave enabled if provided; do not assume presence or automatic TPM-bound encryption.
- GPU/shared-memory aperture: **leave OEM defaults** for Stage 001. Do not commit tens of gigabytes to a fixed UMA frame buffer before measuring the intended workload and current ROCm requirements.
- Cooling/power: retain manufacturer-safe defaults. No overclocking or unvalidated performance profiles.

If the installer cannot boot or fails to see the NVMe, stop and investigate the relevant OEM firmware documentation rather than modifying multiple firmware variables at once.

## 3. Obtain and verify Ubuntu 26.04.1 LTS

Official download: <https://ubuntu.com/download/server>. Select **Ubuntu Server 26.04.1 LTS for AMD64**, not ARM64 and not an arbitrary daily build. Ubuntu's release announcement is at <https://lists.ubuntu.com/archives/ubuntu-announce/2026-August/000326.html>.

On the trusted Linux download machine, place the ISO, `SHA256SUMS` and `SHA256SUMS.gpg` from the **same official ISO directory** in one folder. For the standard release directory:

```bash
mkdir -p ~/Downloads/rustcloud-ubuntu-26.04.1
cd ~/Downloads/rustcloud-ubuntu-26.04.1
# Download the Ubuntu Server amd64 ISO from the official Ubuntu download page first.
curl -fLO https://releases.ubuntu.com/26.04/SHA256SUMS
curl -fLO https://releases.ubuntu.com/26.04/SHA256SUMS.gpg
ls -lh *.iso SHA256SUMS*
```

**Important:** verify `SHA256SUMS.gpg` against the genuine Ubuntu Image Signing key following Canonical's full key-acquisition and fingerprint-validation procedure; *a hash comparison by itself does not authenticate the publisher*. The published procedure is <https://documentation.ubuntu.com/security/software-integrity/image-verification/>. Once the trusted signing key has been obtained in `ubuntu.gpg`:

```bash
gpgv --keyring ./ubuntu.gpg ./SHA256SUMS.gpg ./SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

**Expected:** a valid signing-key result and `OK` for the ISO being installed. If either fails, **stop**. Check that the ISO and checksum files came from the same directory/release before trying again. Do not bypass the result.

## 4. Write installation media

Use a graphical USB image writer (Ubuntu Disks, Startup Disk Creator, or equivalent) on the trusted computer. Select the **verified ISO**, then the USB **by serial/capacity**, write, and safely eject. The USB will be erased.

For advanced Linux users only, a raw `dd` write is possible, but selecting the wrong `of=` device destroys data. This manual intentionally does not provide an easily misapplied disk-erasing command.

Insert the USB into Strix Halo and select its **UEFI** boot entry from the OEM boot menu. If the machine does not start the installer, try a rear USB port and check the OEM's firmware/USB boot notes.

## 5. Install Ubuntu Server

Follow the [official Ubuntu Server installation guide](https://ubuntu.com/server/docs/installation/). Exact menu names may vary with installer updates.

1. Choose language and keyboard; allow installer updates if networking is stable.
2. Configure **wired DHCP** initially; record the IP address and NIC identifier. Avoid creating production VLAN or firewall rules before confirming reachability.
3. Use the normal official Ubuntu repository mirror. Do not add a PPA, third-party kernel, ROCm installer or custom driver repository at this stage.
4. Select the **dedicated OS disk only**. Check model, capacity and serial against the preflight inventory. Do **not** touch other drives.
5. Choose an installer-supported encrypted-disk layout with an explicitly recorded recovery/unlock procedure when available. Encryption choices and boot interaction must be tested on this exact device; do not imply that TPM-bound automatic unlock is configured by default. If guided encrypted storage is unavailable or conflicts with planned storage layout, stop and record the architecture decision before proceeding.
6. Create a named, non-root administrator with a unique strong password and a meaningful hostname such as `rustcloud-halo-01` (adjust for your naming policy).
7. Optional OpenSSH server: install only if needed for your managed network and use SSH public-key authentication. Do not expose port 22 to the public Internet.
8. Review the final storage summary **before confirming any destructive action**. Record the chosen partition layout.
9. Finish installation, remove the USB, reboot, and confirm the boot and (if configured) disk-unlock workflow.

**Stop gate:** If disk selection, encryption, or boot partitioning is uncertain, do not proceed with installation. A successful boot is more important than forcing an early disk architecture.

## 6. First boot: record the baseline

Sign in locally or over trusted SSH. Run the following read-only checks:

```bash
cat /etc/os-release
uname -r
hostnamectl
sudo dmidecode -t system -t bios | head -80
lscpu | sed -n '1,35p'
free -h
lsblk -o NAME,MODEL,SERIAL,SIZE,TYPE,FSTYPE,MOUNTPOINTS
lspci -nn | grep -Ei 'vga|display|3d|network|ethernet|non-volatile|nvme'
ip -br address
findmnt -no SOURCE,FSTYPE,OPTIONS /
systemd-detect-virt
mokutil --sb-state 2>/dev/null || true
```

**Expected:** `/etc/os-release` identifies Ubuntu 26.04 LTS (point-release information is not always displayed in this field), `uname -r` shows an Ubuntu-supported 26.04 kernel, expected memory and NVMe appear, and the PCI inventory includes the AMD graphics function. `systemd-detect-virt` should normally report `none` on a bare-metal machine. `mokutil` can be unavailable or report a firmware-dependent result; investigate rather than forcing its value.

For encryption, `lsblk -f`, `findmnt` and `sudo cryptsetup status <your-mapped-volume>` can confirm the actual layout; substitute the discovered mapping name, never assume one. **Do not post serial numbers, IP addresses, MAC addresses, credentials or full system logs publicly.**

## 7. Update the unmodified Ubuntu baseline

Use Ubuntu archive packages before considering any additional repositories:

```bash
sudo apt update
sudo apt full-upgrade
sudo apt install --no-install-recommends \
  pciutils usbutils dmidecode ethtool nvme-cli \
  smartmontools fwupd mokutil \
  curl ca-certificates gnupg jq
sudo reboot
```

After the reboot:

```bash
uname -r
apt list --upgradable 2>/dev/null
systemctl --failed
sudo journalctl -b -p err --no-pager | tail -80
```

**Expected:** the updated installed kernel boots, `systemctl --failed` has no unexplained critical failures, and logs contain no persistent storage/firmware/graphics probe errors that would undermine host stability. Some `journalctl` errors may be incidental; classify them rather than assuming any error line means failure. Record the exact kernel and installed firmware package versions for future pinning.

## 8. Hardware qualification checks — do not mistake detection for support

```bash
# CPU virtualization flags and host KVM capability (no VM created yet)
lscpu | grep -E 'Model name|Virtualization|Architecture'
ls -l /dev/kvm 2>/dev/null || true
# Graphics / kernel driver binding
lspci -nnk | grep -A4 -Ei 'vga|display|3d'
lsmod | grep -E '^amdgpu|^kvm' || true
# Graphics firmware package(s), as actually shipped by Ubuntu
dpkg-query -W 'linux-firmware*' 2>/dev/null || true
# NIC identification and carrier
ip -br link
# Disk controller and kernel messages
sudo nvme list 2>/dev/null || true
sudo dmesg --level=err,warn | tail -100
# IOMMU initialization evidence
sudo journalctl -k -b --no-pager | grep -Ei 'AMD-Vi|IOMMU' | tail -30 || true
# TPM (if present)
ls -l /dev/tpm* 2>/dev/null || true
```

Interpretation:

- **GPU appears and `amdgpu` binds:** necessary for basic graphics, **not proof** that HIP, ROCm, Vulkan or any LLM runtime works.
- **`/dev/kvm` exists:** helpful, **not proof** that a Cloud Hypervisor guest boots or that PCI passthrough is safe.
- **IOMMU messages appear:** helpful, **not proof** of suitable IOMMU groups for a desired passthrough topology.
- **TPM device exists:** helpful, **not proof** that Secure Boot, disk sealing, remote attestation or measured boot are correctly deployed.
- **NVMe visible:** test SMART health and storage throughput later under controlled conditions; don't launch destructive tests on live data.

### Strix Halo-specific caution: ROCm

AMD documents that kernel-side fixes are needed for GPU-compute queue creation on Strix Halo, and identifies Ubuntu 26.04 as shipping the required kernel support. This **does not automatically qualify a particular ROCm release or framework wheel**. Record the actual CPU/iGPU identity (e.g. Radeon 8060S / LLVM target `gfx1151`) and select a supported ROCm package/version based on AMD's versioned compatibility matrix, **after** Stage 001 is accepted. Do not install a random third-party driver or overwrite the kernel's working `amdgpu` stack to chase a benchmark.

Official AMD reference: <https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html>. Versioned AMD ROCm compatibility matrix: <https://rocm.docs.amd.com/en/docs-7.14.0/compatibility/compatibility-matrix.html>.

## 9. Basic security and management posture

- Keep full-disk encryption recovery materials offline and separate from the machine. Confirm that reboots are operationally possible when remote-only access is required.
- Avoid root SSH login and password-based Internet-facing SSH. Use a managed private network, host firewall and later an explicit IAM design.
- Do not create user-space groups or broad `/dev/dri` and `/dev/kfd` permissions just to make GPU compute work. Define service-user access once the local AI runtime is selected.
- Do not enroll new Secure Boot keys, replace the kernel or install proprietary drivers without a rollback plan.
- Do not treat this host as a multi-tenant appliance yet: isolation, auditing, backups, update policy and workload authorization are future acceptance stages.

## 10. Acceptance record (complete on the real device)

| Acceptance item | Result (PASS / FAIL / N/A) | Evidence / notes |
| --- | --- | --- |
| Device and firmware inventory complete |  |  |
| Verified genuine Ubuntu 26.04.1 Server ISO |  |  |
| Correct storage target and partition layout documented |  |  |
| UEFI boot and Secure Boot status recorded |  |  |
| Encryption and recovery procedure tested, or exception recorded |  |  |
| Ubuntu boot and successful reboot after updates |  |  |
| CPU, RAM, NVMe, NIC visible |  |  |
| AMD graphics PCI device and driver recorded |  |  |
| Firmware package and kernel versions recorded |  |  |
| KVM/IOMMU/TPM availability recorded |  |  |
| No unresolved critical failures |  |  |
| Inventory and logs stored in controlled local project records |  |  |

**Stage result:** `[ ] ACCEPTED` `[ ] BLOCKED`  
**Hardware identifier:** _fill in_  
**Ubuntu kernel:** _fill in_  
**Validated by / date:** _fill in_

## 11. What follows, only after Stage 001 passes

1. Stage 002 — reproducible Ubuntu host baseline: network configuration, hardening, monitoring and update/recovery policy.
2. Stage 003 — Strix Halo GPU and ROCm/HIP acceptance tests, with version-pinned binaries and reproducible inference benchmarks.
3. Stage 004 — KVM and Cloud Hypervisor host qualification, with isolated test VM and recovery checks.
4. Stage 005 — RustCloud control-plane bootstrap (Rust workspace, local messaging and audited interfaces).

## References (accessed 2026-12-03)

- Canonical, [Ubuntu 26.04.1 LTS announcement](https://lists.ubuntu.com/archives/ubuntu-announce/2026-August/000326.html).
- Canonical, [Ubuntu Server 26.04.1 download](https://ubuntu.com/download/server) and [server installation guide](https://ubuntu.com/server/docs/installation/).
- Canonical, [Ubuntu image integrity verification](https://documentation.ubuntu.com/security/software-integrity/image-verification/).
- Canonical, [Ubuntu 26.04.1 changes](https://documentation.ubuntu.com/release-notes/26.04/1/).
- AMD, [Strix Halo system optimization](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html).
- AMD, [ROCm 7.14.0 compatibility matrix](https://rocm.docs.amd.com/en/docs-7.14.0/compatibility/compatibility-matrix.html).
