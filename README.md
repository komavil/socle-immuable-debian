# socle-immuable-debian

**by [Komavil](https://komavil.eu)** · [GitHub](https://github.com/komavil) · [YouTube](https://www.youtube.com/@komavil)

*[Version française](README.fr.md)*

The Debian 13 system under all the k\* server appliances. It is read-only, signed, and checked at every start.
You do not install it alone: each appliance already contains it.

## What it brings

| | |
|---|---|
| **Read-only system** | a restart brings back the published version |
| **Signed** | a modified image does not start |
| **Safe updates** | the previous version comes back by itself |
| **Separate data** | kept on their own disk |
| **Local console** | network, state, restart, reset |
| **Repair** | from the installation ISO |
| **Languages** | English, French |

## Where it runs

| | amd64 (Intel, AMD) | arm64 |
|---|---|---|
| Machine | Physical server with UEFI | Raspberry Pi 4 |
| Virtual machine | VMware, Proxmox, Hyper-V, XCP-ng, KVM | no |
| Formats | ISO, OVA, USB image | USB image (USB stick, USB SSD or SD card) |

The Raspberry Pi image is in preparation. Raspberry Pi 5 is not supported.

## For developers

[Build](docs/building.md) · [Changelog](CHANGELOG.md)

The functions shared by the applications themselves (sign-in, backup, updates page) are in
[ksocle-immuable-app](https://github.com/komavil/ksocle-immuable-app).

## Licence

[AGPL-3.0-or-later](LICENSE). Authors: Gregory Roche, Claude Code.
