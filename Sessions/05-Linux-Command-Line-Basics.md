# First Command-Line Practice

**Class:** Day 5

## Basic commands revised
| Command | Purpose |
|---|---|
| `pwd` | Displays the present working directory |
| `ls` | Lists files and directories in the current location |
| `cd` | Changes the current directory |
| `whoami` | Displays the current username |
| `history` | Displays previously entered commands |

## Absolute and relative paths
- An **absolute path** starts from the filesystem root, written as `/`.
- A **relative path** is interpreted from the current working directory.
- The current working directory matters when using relative paths.

## Navigation variations
| Command | Meaning |
|---|---|
| `cd ..` | Move to the parent directory |
| `cd ~` | Move to the current user's home directory |
| `cd .` | Refer to the current directory |
| `ls -l` | Long listing with details such as permissions, owner, size and modification time |
| `ls -a` | Include hidden entries whose names begin with a dot |

## Example practice flow
Use `pwd` to confirm where you are, `ls` to inspect the location, and `cd` to move. Then use `cd ..` to move upward or `cd ~` to return to the home directory.

**Revision reminder:** do not guess your current location. Confirm it with `pwd` before relying on relative paths.
