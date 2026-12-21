# Linux Directory Structure and Package Management

**Class:** Day 10

## Linux filesystem root
The Linux filesystem is organized under the root directory, written as `/`. It is different from the root user's home directory, which is `/root`.

| Directory | Description from class |
|---|---|
| `/` | Top of the filesystem hierarchy |
| `/bin` | Essential user command binaries (as introduced in class) |
| `/sbin` | System-administration-related binaries |
| `/home` | Home directories for regular users |
| `/root` | Home directory for the root account |
| `/usr` | Major hierarchy containing user-space programs and related resources |
| `/srv` | Data used by services |
| `/snap` | Location associated with Snap packages on the demonstrated system |

![Linux filesystem overview](../assets/linux-filesystem-overview.svg)

## Package managers
The class introduced APT and Snap in the context of installing and managing software on Ubuntu.
- **APT:** package-management tool used in Debian/Ubuntu-based systems.
- **Snap:** package format and package-management system discussed as another way to install applications.

A package manager helps install, update and remove software packages.

## Distribution families
The trainer compared Debian-based and Red Hat-based Linux distributions. Ubuntu belongs to the Debian-based family. Package-management approaches can differ between distribution families.

**Remember:** `/` is the filesystem root; `/root` is the root user's home directory. This session introduced package management; it did not represent the full package-management roadmap.
