# win11-ssd-installer

Installs Windows 11 Pro fully unattended onto a bare external SSD (USB enclosure),
using QEMU/KVM with UEFI Secure Boot firmware and an emulated TPM 2.0, so the
resulting disk boots on real hardware like a normal internal Windows install — not
a "Windows To Go" portable image. The install never gets network access, and a
local `Administrators`-group account is created automatically during OOBE.

**Start here:** [`HOWTO.md`](HOWTO.md) — step-by-step run instructions, including
a hardware caveat (bus power) that will otherwise look like a driver bug.

## Installation and boot verification

The virtual machine writes to the physical SSD. Installation and verification are separate runs. Verification boots the installed system from the SSD and requires a human to check the result.

```mermaid
flowchart TD
    A["Select the external SSD"] --> B{"Privileged process, USB disk and no mounted partitions?"}
    B -->|No| C["Stop before writing"]
    B -->|Yes| D{"Which run?"}
    D -->|Install| E["Confirm disk wipe and prepare unattended media"]
    E --> F{"Media ready and disk wipe confirmed?"}
    F -->|No| C
    F -->|Yes| G["Erase selected disk"]
    G --> H["Boot Windows setup in offline QEMU with UEFI and TPM"]
    H --> I["Install Windows to the physical SSD"]
    I --> J["Finish setup and shut down"]
    J --> K["Start a separate verification run"]
    K --> A
    D -->|Verify| L["Boot the SSD without installer media"]
    L --> M{"Expected Windows session visible?"}
    M -->|Yes| N["Boot verified in the VM"]
    M -->|No| O["Record the failure and investigate"]
```

**Data loss warning.** Installation erases the selected drive. Check its identity and backups before confirming. Verification can also write to the disk during boot. See [the installation guide](HOWTO.md) for the full checks.

## Prerequisites

- Packages: `qemu-system-x86`, `ovmf`, `swtpm`, `swtpm-tools`, `gdisk`, `genisoimage`, `socat`.
- A VNC client if you want to watch the install (e.g. `tigervnc-viewer` or Remmina).
- Root: `install.sh` and `verify.sh` write raw to the block device and refuse to run without it.
- A Windows 11 ISO (the image index in `unattend.xml` is pinned to Windows 11 Pro on
  the specific ISO this was built against — re-check the image list before reusing
  this answer file against a different ISO).
- `verify.sh` needs a graphical session or a VNC client; both scripts open a QEMU
  VNC server on `127.0.0.1:5901` rather than a local window.

## Usage

```
sudo ./install.sh /dev/sdX /path/to/windows.iso   # ~20-30 min with KVM
sudo ./verify.sh /dev/sdX                         # confirm before shipping
```

`install.sh` wipes `/dev/sdX` completely after a typed `yes` confirmation. Both
scripts refuse a disk that has mounted filesystems or isn't USB-attached.

Full details, troubleshooting, and the reasoning behind the design are in
[`HOWTO.md`](HOWTO.md) and the completion report referenced there.

## Notes

- **Protect the local account.** Replace the sample credentials in a private working copy before installation. Use a unique password, change it after first sign-in and keep the completed answer file out of version control.
- If `verify.sh` shows "no bootable device", the install has not necessarily failed.
  It boots from a blank OVMF varstore with no NVRAM boot entry, so it relies on the
  UEFI removable fallback `\EFI\Boot\BOOTX64.EFI`, which Windows does not always
  create. Mount the ESP and copy `\EFI\Microsoft\Boot\bootmgfw.efi` to that path —
  no reinstall needed.
