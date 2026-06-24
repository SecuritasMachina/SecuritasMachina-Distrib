# SecuritasMachina-Distrib

> Distribution payload and installer scripts for the Securitas Machina "SecureWall" filtering web gateway.

![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)
![Squid](https://img.shields.io/badge/Proxy-Squid%204.6-orange)
![SquidGuard](https://img.shields.io/badge/Filter-SquidGuard-blue)
![ClamAV](https://img.shields.io/badge/AV-ClamAV-red)
![Debian](https://img.shields.io/badge/OS-Debian%20%2F%20Raspbian-A81D33?logo=debian&logoColor=white)
![PHP](https://img.shields.io/badge/WebAdmin-PHP-777BB4?logo=php&logoColor=white)

## Overview

This repository is the **distribution and installation payload** for Securitas Machina's
*SecureWall* — a self-hosted, SSL-bumping filtering web gateway built on Squid. It is not
application source code; it bundles the prebuilt artifacts and bootstrap scripts that turn a
fresh Debian or Raspberry Pi (Raspbian) host into a filtering proxy appliance.

The installers add the Securitas Machina APT repository (and the CISOfy Lynis repo for
hardening), install pinned Squid 4.6 `.deb` packages with SSL support, layer on the
`securitas-wall*` appliance packages, and load curated tracker/ad blacklists plus an SSL-bump
domain list. A PHP-based web administration UI (`webadmin.tgz`, derived from RaspAP) and an
optional tmpfs RAM-disk setup for the SquidGuard database and logs round out the appliance.

## Architecture

```mermaid
flowchart TD
    subgraph Host["Debian / Raspbian appliance host"]
        Installer["install*.sh bootstrap scripts"]
        Squid["Squid 4.6 (SSL bump)"]
        SquidGuard["SquidGuard URL filter"]
        ClamAV["ClamAV / c-icap AV scan"]
        WebAdmin["PHP WebAdmin UI (var/www/html)"]
        RamDisk["tmpfs RAM disk (db + logs)"]
    end

    APT["Securitas Machina APT repo\nupdates.securitasmachina.com"]
    Lynis["CISOfy Lynis repo (hardening)"]
    Blacklists["Tracker / whitelist / bump lists"]

    Installer --> APT
    Installer --> Lynis
    Installer --> Squid
    Installer --> ClamAV
    Installer --> WebAdmin
    Installer --> RamDisk
    APT --> SquidGuard
    Blacklists --> SquidGuard
    Squid --> SquidGuard
    SquidGuard --> ClamAV
    WebAdmin --> Squid
```

## Features

- One-shot bootstrap installers for **Debian** (`amd64`) and **Raspberry Pi / Raspbian** (`armhf`).
- Pinned **Squid 4.6** packages with SSL-bump support, held back from further upgrades (`apt-mark hold`).
- **SquidGuard** URL/category filtering with curated tracker and ad blacklists.
- **ClamAV** + `c-icap` for inline anti-virus / anti-malware scanning of proxied content.
- **SSL-bump domain list** (`bumpdomains.lst`) and whitelist for selective TLS interception.
- **PHP web administration UI** (RaspAP-derived) shipped as `distrib/tars/webadmin.tgz`.
- Optional **tmpfs RAM disk** with an rsync-backed systemd sync service for the SquidGuard DB and `/var/log`.
- Security hardening hooks via the **Lynis** auditing tool.
- A blacklist build utility that packs the SquidGuard sources into `securitasmachina.tgz`.

## Tech stack

| Layer | Technology |
| --- | --- |
| Forward proxy | Squid 4.6 (`deb10u1`), SSL bump |
| URL/content filtering | SquidGuard |
| Anti-virus / ICAP | ClamAV, ClamAV daemon, c-icap, libicapapi |
| Web admin UI | PHP (RaspAP-derived) |
| Bootstrap / automation | Bash shell scripts |
| Packaging | Debian `.deb` packages, APT repository |
| Target OS | Debian (buster) `amd64`, Raspbian `armhf` |
| Hardening | Lynis (CISOfy) |
| Runtime tuning | tmpfs RAM disk + systemd `ramdisk-sync` + rsync |

## Project structure

```
.
├── distrib/
│   ├── installSecureWall-debian.sh      # Debian (amd64) bootstrap installer
│   ├── installSecureWall-raspbian.sh    # Raspberry Pi (armhf) bootstrap installer
│   ├── installDevSecureWall-raspbian.sh # Raspbian dev variant
│   ├── installSecureWall-docker.sh      # Docker installer (stub / TODO)
│   ├── debian/                          # amd64 Squid 4.6 .deb packages + package.lst
│   ├── raspbian/                        # armhf Squid 4.6 .deb packages + package.lst
│   ├── blacklists/securitasmachina.tgz  # Packed SquidGuard blacklist DB
│   ├── whitelists/bumpdomains.lst       # SSL-bump / whitelist domains
│   └── tars/webadmin.tgz                # PHP web admin UI (var/www/html)
├── sources/
│   └── blackLists/squidguard/           # SquidGuard source lists (trackers, whitelist)
├── utilities/makeBlackLists.sh          # Builds securitasmachina.tgz from sources
└── mkRamdisk.sh                         # Sets up tmpfs RAM disk + sync service
```

## Getting started

> Run on a clean Debian or Raspberry Pi host. The installers modify APT sources, install
> system packages, and (on Debian) reboot the host at the end. Review each script before running.

**Debian (amd64):**

```bash
sudo bash distrib/installSecureWall-debian.sh
```

**Raspberry Pi (Raspbian / armhf):**

```bash
sudo bash distrib/installSecureWall-raspbian.sh
```

Each installer:

1. Installs base tooling and updates CA certificates.
2. Adds the CISOfy Lynis and Securitas Machina APT repositories and imports the signing key.
3. Installs the packages listed in the matching `package.lst`.
4. Installs the pinned Squid 4.6 `.deb` packages and holds them from upgrades.
5. Installs the `securitas-wall`, `securitas-wall-host`, and related appliance packages.
6. Disables Apache2 and (on Debian) reboots to finish provisioning.

**Optional RAM disk** (relocates the SquidGuard DB and `/var/log` to tmpfs):

```bash
sudo bash mkRamdisk.sh
```

**Rebuild the blacklist bundle** from the SquidGuard sources:

```bash
cd utilities && bash makeBlackLists.sh
```

> Note: `installSecureWall-docker.sh` is currently a placeholder (TODO) and does not provision an appliance.

## Configuration

- **APT repositories** are pinned in the installers to
  `updates.securitasmachina.com/repos/apt/<distro> <release> stable`; the signing key is fetched
  from `securitasmachina.com/SecuritasMachina.gpg.key`.
- **Package selection** is driven by `distrib/debian/package.lst` and `distrib/raspbian/package.lst`
  (`#`-commented lines are skipped).
- **SSL-bump scope** is controlled by `distrib/whitelists/bumpdomains.lst`.
- **Filtering categories** come from `sources/blackLists/squidguard/` (trackers, whitelist), packed
  into `distrib/blacklists/securitasmachina.tgz` by `makeBlackLists.sh`.
- **RAM disk size** defaults to `512M` in `mkRamdisk.sh` (`/etc/fstab` tmpfs entry).

<sub>README authored by Claude.</sub>
