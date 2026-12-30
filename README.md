![Cloud and DevOps Learning Journey overview](assets/cloud-devops-overview.svg)

<p align="center">
  <img src="https://img.shields.io/badge/Learning-Cloud%20%26%20DevOps-2563EB?style=for-the-badge" alt="Cloud and DevOps"/>
  <img src="https://img.shields.io/badge/Cloud-AWS%20%7C%20Azure-FF9900?style=for-the-badge" alt="AWS and Azure learning path"/>
  <img src="https://img.shields.io/badge/Notes-Class--wise-8B5CF6?style=for-the-badge" alt="Class-wise notes"/>
  <img src="https://img.shields.io/badge/Approach-Learn%20%26%20Build-16A34A?style=for-the-badge" alt="Learn and build"/>
</p>

# Cloud & DevOps Learning Journey

A growing, hands-on knowledge base of class notes, practical exercises, original diagrams and projects.

**Documentation rule:** One Markdown file represents one class/session. If a session covers several topics, all topics from that session stay together in the same file. They will not be split into separate topic files.

## Class notes

| Session | Topics | Notes |
|---|---|---|
| Day 1 | Cloud, DevOps, SRE, SDLC, Agile, CI, Continuous Testing, Continuous Delivery, case-study discussion | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/00-Induction.md) |
| Day 2 | Linux introduction, server/cloud context, learning roadmap | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/02-Linux-Introduction-and-Cloud-Context.md) |
| Day 3 | VirtualBox, hypervisor, host/guest OS, Ubuntu ISO and VM setup | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/03-VirtualBox-and-Ubuntu-Setup.md) |
| Day 4 | OS components, kernel, shell, terminal and Bash reference | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/04-Operating-System-Kernel-and-Shell.md) |
| Day 5 | Terminal practice, navigation, paths and basic commands | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/05-Linux-Command-Line-Basics.md) |
| Day 6 | Directory creation, nested paths, mkdir options and brace expansion | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/06-Directories-and-Paths.md) |
| Day 7 | cat, nano, echo and VI editor introduction | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/07-File-Content-and-Editors.md) |
| Day 8 | cat, more, less, VI follow-up and man vi | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/08-Viewing-Files-with-Pagers.md) |
| Day 9 | Users, root, system accounts, sudo and su introduction | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/09-Linux-Users-and-Sudo.md) |
| Day 10 | Linux directory structure, APT, Snap and distribution families | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/10-Filesystem-and-Package-Management.md) |
| Day 11 | help, man, --help, cp, mv, rm, wildcards and flags | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/11-Help-and-File-Operations.md) |
| Day 12 | chmod and permission basics (limited source detail) | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/12-Permissions-Introduction.md) |
| Day 13 | Linux file searching with `find`: name, type, size, time, permissions, ownership, AND/OR and delete filters | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/13-Linux-Find-Command.md) |
| Day 14 | `locate`, `plocate`, database refresh with `updatedb`, and introduction to `sed` text processing | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/14-Locate-and-Sed.md) |
| Day 15 | `sed` append/change, permanent edits, backups, multiple expressions, and `grep` search/options with an introduction to `grep -E` | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/15-Sed-and-Grep.md) |
| Day 16 | Extended regular expressions with `grep -E`, `awk` fields and filters, log-file searches, and `sed` configuration homework | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/16-Grep-Regular-Expressions-and-Awk.md) |
| Day 17 | Scenario-based practice: AWK server-usage analysis, e-commerce log investigation, grep/head/tail pipelines, application directory structure, and sed/AWK configuration management | [![Click here](https://img.shields.io/badge/Click%20Here-View%20Notes-2F81F7?style=for-the-badge&labelColor=30363D)](Sessions/17-Linux-Log-Investigation-and-Configuration-Practice.md) |

Note: The supplied index labels Day 12 as rm/chmod, while the detailed final PDF page is headed Day 11 and contains rm/wildcard content plus a chmod reminder. This repository preserves that source limitation rather than guessing.

## Original visual guides

- [DevOps delivery flow](assets/devops-delivery-flow.svg)
- [Virtual machine architecture](assets/virtual-machine-architecture.svg)
- [Linux OS layers](assets/linux-os-layers.svg)
- [Linux filesystem overview](assets/linux-filesystem-overview.svg)
- [Linux file operations](assets/linux-file-operations.svg)

## Structure

- Sessions/ — one complete note file per class/session
- assets/ — original SVG diagrams used in the notes

## How this repository will grow

After each class, the relevant session note will be added or updated with concepts actually covered, commands demonstrated, revision points, practical observations and diagrams where useful. Topics mentioned only as a future roadmap will be labelled as such, not as completed learning.

These are learner-created summaries, not official course material. Commands that modify or delete system data should always be reviewed carefully before use.
