# ArchInstall

Bash scripts that take a machine from the Arch Linux live ISO to a working, encrypted, snapshot-capable Hyprland desktop, with no manual partitioning or bootloader setup. They are my personal setup, so several values (disk layout, timezone, drivers, packages) are hardcoded for my hardware. Read them and adjust before running.

> **Warning:** `install.sh` erases the entire disk you give it. Run it only on a disk you are willing to wipe.

## Scripts

| Script | Run from | Purpose |
| --- | --- | --- |
| `install.sh` | Arch live ISO, as root, booted in UEFI mode | Partitions and encrypts the disk, installs the base system, and makes it bootable |
| `post_install.sh` | The new system, after first boot, as your normal user | Network, desktop, tools, drivers, virtualization and Secure Boot |
| `timeshift.sh` | The installed system, as root | Create, delete and restore bootable btrfs snapshots |

## `install.sh`

1. Sets the timezone (Asia/Kolkata), enables NTP, ranks mirrors with `reflector` and refreshes the package database.
2. Asks which disk to use, then creates a GPT layout:

   | Partition | Size | Contents | Mounted at |
   | --- | --- | --- | --- |
   | 1 | 512 MiB | EFI system partition (FAT32) | `/efi` |
   | 2 | 200 GiB | LUKS container with btrfs | `/` |
   | 3 | rest of disk | LUKS container with ext4 | `/home` |

   Root and home are separate LUKS-encrypted volumes, each with its own passphrase. Partitions 2 and 3 use the GPT root and home partition types, so systemd can identify them by type.
3. Creates btrfs subvolumes `@root`, `@snapshots` (mounted at `/.snapshots`) and `@swap` (mounted at `/swap`, holding a 20 GiB swapfile).
4. Installs `base`, `linux`, `linux-firmware`, `linux-headers`, `base-devel`, `btrfs-progs`, `dosfstools`, `networkmanager`, `efibootmgr` and `systemd-ukify` with `pacstrap`.
5. Generates `fstab`, sets the locale (`en_US.UTF-8`), prompts for the root password and a new user, and gives the `wheel` group passwordless sudo.
6. Boots without a bootloader: `mkinitcpio` builds a **unified kernel image** at `/efi/EFI/Linux/arch-linux.efi` (hooks include `systemd`, `sd-encrypt` and `btrfs`), `ukify` generates TPM2 PCR signing keys, and `efibootmgr` registers the image as an EFI boot entry.

## `post_install.sh`

Run it after logging in as the user you created. It prompts for Wi-Fi credentials, a hostname and a keyring password, then sets up:

- **Network:** NetworkManager Wi-Fi with autoconnect
- **Packages:** the [Chaotic-AUR](https://aur.chaotic.cx) repository and `paru`
- **Desktop:** Hyprland (via `uwsm`) with XDG portals, polkit agent, an `oo7` keyring, Qt Wayland support, screenshot, clipboard and media tools, notifications and `xremap`
- **Audio, Bluetooth, fonts:** PipeWire (ALSA, JACK, Pulse), BlueZ, Noto fonts
- **Development tools:** Git, GitHub CLI, Neovim, Go, Rust, Node, Java build tools, clang, gdb, CMake, Meson, Docker with buildx and Compose, kubectl
- **Drivers:** AMD microcode and Vulkan, NVIDIA open drivers with PRIME
- **Apps:** kitty, mpv, Brave, Chrome, OBS, Discord, Slack
- **Virtualization:** QEMU/KVM, libvirt and virt-manager
- **Secure Boot:** creates keys with `sbctl`, enrolls them alongside Microsoft's, and signs the unified kernel image. The firmware must be in Setup Mode.
- **System:** weekly `fstrim`, suspend-then-hibernate on lid close
- **VPN:** a WireGuard server and client config generator, disabled by default

## `timeshift.sh`

Bootable root snapshots built on btrfs and unified kernel images. Must be run as root.

```
./timeshift.sh -c <name>   # create a snapshot
./timeshift.sh -d <name>   # delete a snapshot
./timeshift.sh -r          # restore
./timeshift.sh -m          # maintenance
```

- **Create:** snapshots `/` into `/.snapshots/<name>`, builds a dedicated unified kernel image that boots from that subvolume, and adds an EFI boot entry called "Arch Linux (<name>)".
- **Delete:** removes the subvolume, its image and its EFI entry.
- **Restore:** boot into the snapshot you want from the firmware boot menu, then run `-r`. It replaces `@root` with a copy of the running system. Reboot into the default entry afterwards.
- **Maintenance:** runs a full btrfs balance, a recursive defragment and a scrub.

Snapshot images are not signed by the script. If Secure Boot is enforcing, sign them with `sbctl sign` before booting them.

## Hardware assumptions

Written for a UEFI machine with an AMD CPU and integrated graphics plus an NVIDIA GPU. The Wi-Fi interface name, timezone and partition sizes are hardcoded or specific to my machine.
