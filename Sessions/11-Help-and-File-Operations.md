# Command Help and File Operations

**Class:** Day 11 — help systems, copying, moving/renaming, removal and wildcard introduction.

## Built-in and external commands
The trainer explained that some commands are built into the shell while others are external programs. `cd` was used as an example of a shell built-in; `ls` was used as an external command.

## Three ways to get help
| Example | Use |
|---|---|
| `help cd` | Help for a shell built-in command |
| `man ls` | Detailed manual page for an external command |
| `ls --help` | Quick usage/help summary |

The class noted that `man cd` may not work as expected because `cd` is a shell built-in. Learners were advised to focus first on options used in practice rather than memorizing every flag.

## Copying with cp
`cp` copies a source to a destination. The source is supplied first and the destination second. A normal `cp` command does not copy a directory tree by itself; the class demonstrated `-r` or `-R` for recursive directory copying.
- Example: `cp source.txt copy.txt`
- Directory example: `cp -r source_dir destination_dir`

## Moving and renaming with mv
`mv` moves a file or directory to another location. When the destination is a new name in the same directory, it renames the item.
- `cp` makes a copy and leaves the source in place.
- `mv` relocates the source, or renames it.

## Flags discussed
- `-i`: interactive behaviour; asks before overwriting in the demonstrated context.
- `-v`: verbose output; displays what the command is doing.

## rm and wildcard basics
The class introduced `rm` for removing files. The trainer noted that a file removed with `rm` should not be assumed to be recoverable from a Windows-style Recycle Bin.

The wildcard `*.txt` was shown as a pattern matching names ending in `.txt`. Multiple file names can be supplied without commas.

**Important caution:** wildcard patterns can match multiple files. Inspect the target set carefully before any removal operation. The session specifically warned learners to verify names and commands before using force removal.
- `rm -i`: asks for confirmation.
- `rm -f`: force option; the trainer warned that it is dangerous.

![Linux file operations](../assets/linux-file-operations.svg)

## Revision points
- `help` is for shell built-ins; `man` opens manual pages; `--help` gives quick usage.
- `cp` copies; recursive options are used for directory trees.
- `mv` moves or renames.
- `rm` removes; verify targets carefully.
- `*.txt` is a wildcard pattern.

**Source note:** the supplied PDF's final page is headed Day 11 and includes rm/wildcard material. The PDF index also associates rm with Day 12; the repository keeps the material together rather than inventing a more precise split.
