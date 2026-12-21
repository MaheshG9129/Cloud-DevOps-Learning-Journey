# Linux File Searching with `find`

**Class index:** Day 13  
**Main topic:** Searching files and directories using `find`

This session focused on the `find` command and its filters. Examples were demonstrated in Ubuntu/Linux terminal.

## 1. What `find` does

The `find` command searches for files and directories from a specified starting path. It searches recursively through subdirectories.

**General structure:**

```bash
find <path> <options/filters> <expression>
```

- **Path:** where the search should begin.
- **Options/filters:** what property to search by.
- **Expression:** the name or matching condition.

Examples:

```bash
find .
find /home -name "new7.txt"
```

A dot (`.`) means the current directory. If no path is supplied, `find` uses the current directory.

## 2. Search by name

```bash
find . -name "new7.txt"
find /home -name "new7.txt"
find . -iname "new7.txt"
```

- `-name` matches the name with case sensitivity.
- `-iname` matches without case sensitivity.
- Put names and wildcard patterns in quotes.

### Wildcard pattern examples

```bash
find . -type f -name "*.txt"
find . -type f -name "*.log"
```

The `*` wildcard matches any sequence of characters. Use `-type f` when you want files only; otherwise a directory with a matching name/extension may also appear.

## 3. Search by type

```bash
find . -type f
find . -type d
```

- `-type f`: regular files.
- `-type d`: directories.

## 4. Search by file size

The class covered these size units:

| Suffix | Meaning |
|---|---|
| `c` | bytes |
| `k` | kilobytes |
| `M` | megabytes |
| `G` | gigabytes |

Examples:

```bash
find . -type f -size 126c
find . -type f -size +10M
find . -type f -size -100M
find . -type f -size +10M -size -100M
```

- No sign: exact size (in the selected unit).
- `+`: larger than the specified size.
- `-`: smaller than the specified size.
- Two `-size` conditions can define a range.

## 5. Search for empty files

```bash
find . -type f -empty
```

The `-empty` test finds empty files (and can also be used with directory searches).

## 6. Search by modification time

`-mtime` checks modification age in days.

```bash
find . -type f -mtime -7
find . -type f -mtime +7
find . -type f -mtime 2
```

- `-mtime -7`: modified within the last 7 days.
- `-mtime +7`: modified more than 7 days ago.
- `-mtime 2`: approximately the 2-day age bucket.

For minutes, the class demonstrated `-mmin`:

```bash
find . -type f -mmin -30
find . -type f -mmin +30
```

- `-mmin -30`: modified within the last 30 minutes.
- `-mmin +30`: modified more than 30 minutes ago.

## 7. Search by access time

`-atime` checks when a file was last accessed, in day-based units.

```bash
find . -type f -atime -1
```

The class also demonstrated minute-based access-time filtering:

```bash
find . -type f -amin -30
```

Use access-time filters with an understanding of filesystem mount settings and permissions; results depend on the system's access-time recording behavior.

## 8. Search by permissions

The class introduced `-perm` with numeric permission values.

```bash
find . -type f -perm 664
find . -type f -perm -644
find . -type f -perm /777
```

- Exact value (no prefix): matches that exact permission mode.
- `-` prefix: matches files that have at least the specified permission bits.
- `/` prefix: matches when any of the specified permission bits are present.

The instructor used `chmod a+r` in a demonstration, then checked the resulting numeric permissions with `ls -l` before searching.

## 9. Search by owner, group and IDs

```bash
find /home -user <username>
find /home -group <groupname>
find /home -uid <user_id>
find /home -gid <group_id>
```

The class used `/etc/passwd` as an example source for user account information and demonstrated searching by username and UID. Group and GID searching were also introduced.

A search can only traverse directories that the current user is permitted to access. Permission errors do not necessarily mean the target file is absent. The class discussed how directory permissions and the current logged-in user affect search results.

## 10. Combining conditions: AND and OR

Multiple tests are combined with AND by default: all conditions must match.

```bash
find . -type f -name "*.txt"
```

For OR, the class demonstrated `-o`:

```bash
find . -name "*.txt" -o -name "*.log"
```

Both name conditions are repeated after `-o`.

## 11. Delete matches with find

The class demonstrated the `-delete` action after filtering the intended files:

```bash
find <path> -type f -name "<pattern>" -delete
```

It was also shown together with empty-file and modification-time filters. **Important:** `-delete` permanently removes every match. First run the same search without `-delete` and inspect the results carefully. Never copy a broad deletion command without confirming its path and filters.

## 12. Other commands mentioned

- `Ctrl+C`: stop the currently running foreground command; demonstrated when a broad search was taking a long time.
- `grep`: briefly shown with a pipe (`|`) to filter displayed output by a text pattern. This was only a short introduction, not a full grep lesson.
- `locate`: mentioned as a topic planned for a later session; it was not taught in this session.
- SUID, SGID and sticky bit: introduced conceptually as special permission topics for later learning. Detailed configuration and practice were not covered.

## Key takeaways

- Start with the correct path; `find` searches recursively.
- Choose the correct filter: name, type, size, time, permission or ownership.
- Understand the difference between `+`, `-`, exact values and the `/` permission prefix.
- Search results are limited by directory traversal permissions and the current user.
- Preview matches before using actions such as `-delete`.

**Practice note:** This page records topics demonstrated or explained in the class. A brief mention of a future topic is labelled separately rather than counted as completed instruction.
