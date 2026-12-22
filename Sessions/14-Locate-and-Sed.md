# Linux File Search with `locate` and Text Processing with `sed`

**Class index:** Day 14  
**Class date:** 22 December 2026  
**Main topics:** `locate` command and introduction to `sed` (stream editor)

This note records the commands and concepts demonstrated or explained in the class. The instructor said the next class would continue `sed` and move on to `grep`; those future topics are not counted as covered here.

## 1. The `locate` command

The `locate` command quickly searches for files and directories by name and displays their paths.

Unlike `find`, `locate` does not search through directories in real time for every request. It checks a database of file and directory paths maintained by the system.

### Install `plocate`

The class installed the package with:

```bash
sudo apt install plocate
```

### Basic search

```bash
locate new7.txt
locate documents
```

- No starting path is required for a normal `locate` search.
- The command can return matching file and directory paths from across the system.

### Case-insensitive search

```bash
locate -i new7.txt
```

The `-i` option makes the name search case-insensitive.

### Refresh the locate database

A newly created file may not appear in `locate` results until the database is refreshed.

```bash
sudo updatedb
```

The instructor explained that the database is automatically updated, with a default interval described in class as around 24 hours. When using `locate` frequently, run `sudo updatedb` after creating files if you need current results.

The class also viewed the database location:

```bash
/var/lib/plocate
```

### Limit or count results

```bash
locate -n 1 documents
locate -c documents
```

- `-n 1` limits the output to the first matching result. A limit can mean the result you need is not shown.
- `-c` counts the matching results instead of listing every path.

### `find` vs `locate`

| `find` | `locate` |
|---|---|
| Searches the filesystem in real time. | Searches the system's path database. |
| Usually slower for broad searches. | Usually faster. |
| Uses a starting path in the search command. | A starting path is not normally required. |
| Reflects the current filesystem search. | Results can be outdated until the database is refreshed. |

**Class takeaway:** Use `find` when you need a real-time search. Use `locate` for a quick name-based search, remembering that its database may need updating.

## 2. Introduction to `sed`

`sed` stands for **stream editor**. It processes text line by line and can search, substitute, delete, insert, append and print text.

The instructor demonstrated it using a sample text file named `sed.txt`.

Unlike opening a file in an editor such as `nano`, `sed` processes the input and displays the result in the terminal. The examples in this class were used to preview how text would look; they did not permanently change the original file.

### Basic substitution

General form:

```bash
sed 's/old_text/new_text/' filename
```

Example:

```bash
sed 's/Linux/Ubuntu/' sed.txt
```

By default, substitution changes only the **first matching occurrence on each line**.

### Replace every occurrence on each line

Use `g` (global) after the final slash:

```bash
sed 's/Linux/Ubuntu/g' sed.txt
```

### Case-insensitive substitution

Use `i` to make the pattern match case-insensitively:

```bash
sed 's/linux/Ubuntu/i' sed.txt
```

The class also combined the flags:

```bash
sed 's/linux/Ubuntu/gi' sed.txt
```

- `g`: replace all matching occurrences on each line.
- `i`: match without case sensitivity.

### Substitute on a specific line or range

```bash
sed '2s/old/new/' sed.txt
sed '2,4s/old/new/' sed.txt
```

- `2s`: apply the substitution on line 2.
- `2,4s`: apply it from line 2 through line 4 (both ends included).

### Delete lines

Use `d` to delete selected lines from the displayed result:

```bash
sed '2d' sed.txt
sed '2,5d' sed.txt
sed '$d' sed.txt
```

- `2d`: delete line 2.
- `2,5d`: delete lines 2 through 5.
- `$d`: delete the last line.

### Delete blank lines or lines matching a pattern

The class introduced two line anchors:

- `^` checks the start of a line.
- `$` checks the end of a line.

A blank line has nothing between the start and end anchors:

```bash
sed '/^$/d' sed.txt
```

Delete every line containing a matching word or pattern:

```bash
sed '/Linux/d' sed.txt
```

This removes the whole matching line, not just the word.

### Remove a word but keep the rest of the line

Replace the word with an empty string:

```bash
sed 's/Linux//g' sed.txt
```

Add `i` when the match should be case-insensitive:

```bash
sed 's/linux//gi' sed.txt
```

### Print selected lines or matching lines

The class explained that `sed` normally prints each processed line automatically. Adding `p` without suppressing the default output can therefore make lines appear twice.

```bash
sed -n '2p' sed.txt
sed -n '/Linux/p' sed.txt
```

- `p`: print the selected line(s).
- `-n`: suppress the normal automatic output, so only explicitly printed lines appear.

### Insert text before a line or matching pattern

Insert before a particular line number:

```bash
sed '3i\\
This is the new line.' sed.txt
```

Insert before every line matching a pattern:

```bash
sed '/Linux/i\\
This is the line added.' sed.txt
```

The class highlighted the slash distinction:
- Forward slash `/` is used to enclose a search pattern.
- Backslash `\\` is used in the inserted text syntax shown in class.

### Append text

The `a` operation was introduced as the way to append text after a selected line or pattern. The instructor mentioned it, but a complete append demonstration was not finished in this session.

## 3. Important points from the class

- `locate` is database-based and fast; `find` performs a real-time search.
- Refresh the `locate` database with `sudo updatedb` when needed.
- `sed` processes text line by line.
- In substitution, the default is the first match on each line; use `g` for all matches on that line.
- Use `i` for case-insensitive matching.
- `d` deletes matching lines from the output; `^` and `# Linux File Search with `locate` and Text Processing with `sed`

**Class index:** Day 14  
**Class date:** 22 December 2026  
**Main topics:** `locate` command and introduction to `sed` (stream editor)

This note records the commands and concepts demonstrated or explained in the class. The instructor said the next class would continue `sed` and move on to `grep`; those future topics are not counted as covered here.

## 1. The `locate` command

The `locate` command quickly searches for files and directories by name and displays their paths.

Unlike `find`, `locate` does not search through directories in real time for every request. It checks a database of file and directory paths maintained by the system.

### Install `plocate`

The class installed the package with:

```bash
sudo apt install plocate
```

### Basic search

```bash
locate new7.txt
locate documents
```

- No starting path is required for a normal `locate` search.
- The command can return matching file and directory paths from across the system.

### Case-insensitive search

```bash
locate -i new7.txt
```

The `-i` option makes the name search case-insensitive.

### Refresh the locate database

A newly created file may not appear in `locate` results until the database is refreshed.

```bash
sudo updatedb
```

The instructor explained that the database is automatically updated, with a default interval described in class as around 24 hours. When using `locate` frequently, run `sudo updatedb` after creating files if you need current results.

The class also viewed the database location:

```bash
/var/lib/plocate
```

### Limit or count results

```bash
locate -n 1 documents
locate -c documents
```

- `-n 1` limits the output to the first matching result. A limit can mean the result you need is not shown.
- `-c` counts the matching results instead of listing every path.

### `find` vs `locate`

| `find` | `locate` |
|---|---|
| Searches the filesystem in real time. | Searches the system's path database. |
| Usually slower for broad searches. | Usually faster. |
| Uses a starting path in the search command. | A starting path is not normally required. |
| Reflects the current filesystem search. | Results can be outdated until the database is refreshed. |

**Class takeaway:** Use `find` when you need a real-time search. Use `locate` for a quick name-based search, remembering that its database may need updating.

## 2. Introduction to `sed`

`sed` stands for **stream editor**. It processes text line by line and can search, substitute, delete, insert, append and print text.

The instructor demonstrated it using a sample text file named `sed.txt`.

Unlike opening a file in an editor such as `nano`, `sed` processes the input and displays the result in the terminal. The examples in this class were used to preview how text would look; they did not permanently change the original file.

### Basic substitution

General form:

```bash
sed 's/old_text/new_text/' filename
```

Example:

```bash
sed 's/Linux/Ubuntu/' sed.txt
```

By default, substitution changes only the **first matching occurrence on each line**.

### Replace every occurrence on each line

Use `g` (global) after the final slash:

```bash
sed 's/Linux/Ubuntu/g' sed.txt
```

### Case-insensitive substitution

Use `i` to make the pattern match case-insensitively:

```bash
sed 's/linux/Ubuntu/i' sed.txt
```

The class also combined the flags:

```bash
sed 's/linux/Ubuntu/gi' sed.txt
```

- `g`: replace all matching occurrences on each line.
- `i`: match without case sensitivity.

### Substitute on a specific line or range

```bash
sed '2s/old/new/' sed.txt
sed '2,4s/old/new/' sed.txt
```

- `2s`: apply the substitution on line 2.
- `2,4s`: apply it from line 2 through line 4 (both ends included).

### Delete lines

Use `d` to delete selected lines from the displayed result:

```bash
sed '2d' sed.txt
sed '2,5d' sed.txt
sed '$d' sed.txt
```

- `2d`: delete line 2.
- `2,5d`: delete lines 2 through 5.
- `$d`: delete the last line.

### Delete blank lines or lines matching a pattern

The class introduced two line anchors:

- `^` checks the start of a line.
- `$` checks the end of a line.

A blank line has nothing between the start and end anchors:

```bash
sed '/^$/d' sed.txt
```

Delete every line containing a matching word or pattern:

```bash
sed '/Linux/d' sed.txt
```

This removes the whole matching line, not just the word.

### Remove a word but keep the rest of the line

Replace the word with an empty string:

```bash
sed 's/Linux//g' sed.txt
```

Add `i` when the match should be case-insensitive:

```bash
sed 's/linux//gi' sed.txt
```

### Print selected lines or matching lines

The class explained that `sed` normally prints each processed line automatically. Adding `p` without suppressing the default output can therefore make lines appear twice.

```bash
sed -n '2p' sed.txt
sed -n '/Linux/p' sed.txt
```

- `p`: print the selected line(s).
- `-n`: suppress the normal automatic output, so only explicitly printed lines appear.

### Insert text before a line or matching pattern

Insert before a particular line number:

```bash
sed '3i\\
This is the new line.' sed.txt
```

Insert before every line matching a pattern:

```bash
sed '/Linux/i\\
This is the line added.' sed.txt
```

The class highlighted the slash distinction:
- Forward slash `/` is used to enclose a search pattern.
- Backslash `\\` is used in the inserted text syntax shown in class.

### Append text

The `a` operation was introduced as the way to append text after a selected line or pattern. The instructor mentioned it, but a complete append demonstration was not finished in this session.

## 3. Important points from the class

- `locate` is database-based and fast; `find` performs a real-time search.
- Refresh the `locate` database with `sudo updatedb` when needed.
- `sed` processes text line by line.
- In substitution, the default is the first match on each line; use `g` for all matches on that line.
- Use `i` for case-insensitive matching.
 were introduced as start/end-of-line anchors.
- `-n` suppresses `sed`'s default printing; `p` prints selected lines.
- The class examples previewed output; permanent in-place editing was not demonstrated.

## 4. Next class / not yet covered

The instructor said the next class would continue `sed` and start `grep`; `awk` might also be covered. These are future topics, not completed topics in this session.
