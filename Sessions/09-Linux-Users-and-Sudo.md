# Linux Users, Root and sudo

**Class:** Day 9

## Linux user accounts
The class discussed the difference between regular users, the root account and system/service accounts.
- **Regular user:** performs normal work within assigned permissions.
- **Root user:** superuser account with broad administrative privileges.
- **System user:** generally supports operating-system services or background processes.

Linux is a multi-user operating system, and different accounts can have different permissions and responsibilities.

## sudo
`sudo` is used to run a command with elevated privileges when the current user is permitted to do so. The trainer demonstrated sudo in the context of administrative actions.

**Safe-use reminder:** read a command carefully before using `sudo`. Do not run unfamiliar commands with elevated privileges simply because they appear in an example.

## su context
The session also mentioned `su` in the context of switching user identity or context. The source notes introduce this concept but do not provide a complete guide to account security.

## Revision table
| Term | What to remember |
|---|---|
| Regular user | Normal work within assigned permissions |
| Root user | Superuser with broad administrative control |
| System user | Account used by system services or processes |
| sudo | Requests elevated privilege for a command, subject to system configuration |
| su | Mentioned as a way to switch user context |
