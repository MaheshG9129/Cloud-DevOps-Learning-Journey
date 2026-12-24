# Linux Text Processing with `sed` and `grep`

**Class index:** Day 15  
**Class date:** 24 December 2026  
**Main topics:** Continuing `sed` operations, permanent editing, multiple `sed` commands, introduction to `grep`, and common `grep` options.

This note records the concepts and command patterns demonstrated in the class transcript. Examples use the filenames shown by the instructor; output depends on the contents of your own files.

## 1. Continuing with `sed`

The previous class introduced substitution, deletion, printing and insertion. This class continued with append, change, permanent editing and combining operations.

### Append after a line — `a`

The `a` operation adds a new line **after** the selected line. This differs from `i`, which inserts text before the selected line.

Append after line 3:

```bash
sed '3a\\
This is the new line added after the third.' sed.txt
```

Append after every line matching a pattern:

```bash
sed '/Linux/a\\
New line added.' sed.txt
```

Append after the last line:

```bash
sed '$a\\
This is the new last line.' sed.txt
```

- A line number selects a particular line.
- A pattern selects matching lines.
- `$` represents the last line.

### Change a complete line — `c`

The `c` operation replaces the selected line with new text.

```bash
sed '5c\\
This is the changed line.' sed.txt
```

The example changes the complete fifth line, rather than replacing only one word within it.

### Make changes permanent — `-i`

Normally, `sed` displays the processed result and leaves the original file unchanged. The `-i` option edits the file in place.

Preview a substitution:

```bash
sed 's/Linux/Mac/gI' sed.txt
```

Apply the substitution permanently:

```bash
sed -i 's/Linux/Mac/gI' sed.txt
```

After an in-place edit, the command may produce no text output. Use `cat sed.txt` to inspect the updated file.

**Important:** `-i` applies to the complete `sed` operation being run. It makes the selected edit(s) in that command permanent.

### Create a backup while editing — `-i.bak`

The instructor demonstrated creating a backup copy before changing the original file:

```bash
sed -i.bak 's/Mac/Linux/gI' sed.txt
```

This creates a backup file with the `.bak` suffix and applies the in-place change to `sed.txt`.

A backup is useful when you may need to refer to or restore the earlier contents.

### Run multiple operations — `-e`

Use `-e` before each editing expression when you want to pass multiple `sed` operations in one command.

Example structure:

```bash
sed -e 's/Linux/Mac/gI' -e 's/Windows/Mac/gI' sed.txt
```

The instructor also demonstrated combining substitution and deletion expressions:

```bash
sed -e '1d' -e 's/Linux/Mac/gI' sed.txt
```

- Each `-e` introduces another editing expression.
- The expressions are applied to the input in the order supplied.
- The class discussed `-i` separately as the in-place editing option. The instructor's combined-option attempt was not working in the demonstration, so this note does not claim a combined `-ie` syntax was verified.

### Replace digits with an empty string

The class used the character range `[0-9]` to match digits.

```bash
sed 's/[0-9]//g' sed.txt
```

- `[0-9]` matches a digit from 0 through 9.
- The empty replacement field removes the matched digit.
- `g` applies the replacement to every matching digit on each line.

The instructor highlighted that a space is not the same as an empty replacement.

## 2. Introduction to `grep`

The instructor explained `grep` as **Global Regular Expression Print**. It searches text for a supplied pattern and displays matching lines.

### Basic pattern search

```bash
grep 'Linux' sed.txt
```

This displays the lines in `sed.txt` that contain the pattern `Linux`.

The pattern does not have to be treated as a complete word by default; it can match text that appears as part of a longer string.

### Search multiple files

```bash
grep 'Linux' sed.txt file2.txt
```

The command searches each listed file and displays matching lines.

### Search matching text in files in the current directory

```bash
grep 'Linux' *.txt
```

The `*.txt` pattern selects text files in the current directory for the command. The instructor clarified that this form does not itself search inside subdirectories.

### Search recursively — `-r`

Use `-r` to search files inside directories and their subdirectories.

```bash
grep -r 'error' /var/log/
```

The class showed that permission-denied messages can appear when the current user cannot read particular files or directories.

### Ignore case — `-i`

```bash
grep -i 'Linux' sed.txt
```

This matches the pattern without distinguishing uppercase and lowercase letters.

### Invert the match — `-v`

```bash
grep -v 'Linux' sed.txt
```

This displays lines that **do not contain** the supplied pattern.

The instructor also demonstrated combining case-insensitive matching with inverted matching:

```bash
grep -vi 'Linux' sed.txt
```

### Display line numbers — `-n`

```bash
grep -n 'Linux' sed.txt
```

This displays matching lines with their line numbers.

### Count matching lines — `-c`

```bash
grep -c 'Linux' sed.txt
```

This counts the number of lines that match the pattern. It does **not** count every occurrence of the pattern within those lines.

### Display only filenames — `-l`

```bash
grep -l 'Linux' *.txt
```

This lists the filenames that contain at least one matching line, rather than printing the matching lines themselves.

### Match a whole word — `-w`

```bash
grep -w 'Linux' sed.txt
```

This matches `Linux` as a whole word, not when it is attached to other characters as part of a larger word.

### Show lines after a match — `-A`

```bash
grep -A 2 'Linux' new1.txt
```

This displays each matching line and the specified number of lines **after** it. The class demonstrated a value of 2.

### Show lines before a match — `-B`

```bash
grep -B 2 'Linux' new1.txt
```

This displays the specified number of lines **before** each matching line.

### Show context before and after — `-C`

```bash
grep -C 2 'Linux' new1.txt
```

This displays the specified number of lines both before and after each matching line, along with the match.

### Display only the matching part — `-o`

```bash
grep -o 'Linux' sed.txt
```

This prints only the portion of each matching line that matches the pattern, rather than the complete line.

## 3. Extended regular expressions — `-E`

The instructor introduced capital `-E` for extended regular expressions and demonstrated searching for more than one alternative pattern.

```bash
grep -E 'Linux|Windows' *.txt
```

The pipe symbol `|` separates alternatives in this example: a line can match `Linux` or `Windows`.

The instructor also explained that multiple alternatives can be included in the expression. The broader regular-expression topic was left for the next class.

**Do not confuse these options:**

- `sed -e` (lowercase `e`) introduces multiple `sed` editing expressions.
- `grep -E` (uppercase `E`) enables extended regular expressions.

## 4. Quick revision table

| Command / option | What it does |
|---|---|
| `sed '3a…'` | Append text after line 3 |
| `sed '/pattern/a…'` | Append after lines matching a pattern |
| `sed '$a…'` | Append after the last line |
| `sed '5c…'` | Replace line 5 |
| `sed -i` | Edit the file in place |
| `sed -i.bak` | Edit in place and create a `.bak` backup |
| `sed -e` | Supply multiple editing expressions |
| `[0-9]` | Match a digit from 0 to 9 |
| `grep` | Display lines matching a pattern |
| `grep -r` | Search recursively |
| `grep -i` | Ignore case |
| `grep -v` | Display non-matching lines |
| `grep -n` | Include matching line numbers |
| `grep -c` | Count matching lines |
| `grep -l` | Display filenames with matches |
| `grep -w` | Match a whole word |
| `grep -A N` | Show N lines after a match |
| `grep -B N` | Show N lines before a match |
| `grep -C N` | Show N lines before and after a match |
| `grep -o` | Print only the matching portion |
| `grep -E` | Use extended regular expressions |

## 5. Class coverage and next session

**Covered in this class:**
- `sed`: append, change, in-place editing, backup creation, multiple expressions and digit matching.
- `grep`: basic search, multiple files, recursive search and the options listed above.
- Introduction to extended regular expressions with `grep -E`.

**Left for a future class:**
- Further regular-expression patterns and syntax with `grep`.
- The instructor said this part would take more time and would continue in the next class.

## 6. Practice and safety notes

- Practise the preview form of a `sed` command before using `-i` to modify a file.
- Keep a backup when you are unsure about an in-place change.
- Use small sample text files while learning `grep` options.
- Review the exact target filename and expression before running a command that edits a file.
- The class examples are learning demonstrations; adjust filenames and patterns to match your own test files.
