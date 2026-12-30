# Linux Text Processing with Extended Regular Expressions and `awk`

**Class index:** Day 16  
**Class date:** 29 December 2026  
**Main topics:** Extended regular expressions with `grep`, field-based text processing with `awk`, and log-file search scenarios.

This note follows the class transcript. It separates commands demonstrated in class from the homework questions assigned at the end.

## 1. Extended regular expressions with `grep -E`

The class began with a continuation of regular expressions. The instructor demonstrated the following patterns using `grep`.

### Search for either of two patterns — `|`

Use capital `-E` to enable extended regular expressions. The pipe symbol inside the expression means **OR**.

```bash
grep -E 'Linux|source' set.txt
```

This displays lines containing either `Linux` or `source`.

### Match the beginning of a line — `^`

The caret anchors a pattern to the beginning of a line.

```bash
grep '^V' grep.txt
```

This finds lines that start with the letter `V`.

### Character ranges

Square brackets define a character range:

| Pattern | Meaning |
|---|---|
| `[0-9]` | Any one digit from 0 to 9 |
| `[A-Z]` | Any one uppercase English letter |
| `[a-z]` | Any one lowercase English letter |

For example:

```bash
grep '[0-9]' sed.txt
grep '[A-Z]' sed.txt
grep '[a-z]' sed.txt
```

These patterns match characters from the specified range. The output is still the complete line containing a match.

### Match one or more characters — `+`

The plus sign means **one or more occurrences** of the preceding pattern. The instructor used it with extended regular expressions.

To match a line containing only digits, anchor the expression at both ends:

```bash
grep -E '^[0-9]+$' sed.txt
```

- `^` — beginning of the line.
- `[0-9]` — a digit.
- `+` — one or more digits.
- `$` — end of the line.

Both anchors matter: they prevent the expression from matching a digit sequence that is only part of a line containing other text.

### Match exactly five digits — `{5}`

Curly braces specify the required number of occurrences.

```bash
grep -E '^[0-9]{5}$' sed.txt
```

This matches a line containing exactly five digits and nothing else.

## 2. Introduction to `awk`

The instructor introduced `awk` as a text-processing language used to read and process structured-looking text, especially data arranged in rows and fields. It is useful for filtering and extracting information from text files, reports, and log-related data.

The class created an employee text file with four fields:

| Field | Example meaning |
|---|---|
| `$1` | Employee ID |
| `$2` | Employee name |
| `$3` | Designation |
| `$4` | Salary |

The example file was named `emp.txt`. Although it looked like a table, it was still a normal text file.

### Print the complete input

```bash
awk '{print}' emp.txt
awk '{print $0}' emp.txt
```

- `print` without a field selection prints the complete record.
- `$0` represents the complete current line/record.

### Print a particular field

```bash
awk '{print $1}' emp.txt
awk '{print $2}' emp.txt
awk '{print $4}' emp.txt
```

The field number selects the corresponding field from each record. By default, `awk` separates fields using whitespace.

### Filter records using a condition

The class demonstrated filtering employees whose salary (field 4) was greater than 80,000:

```bash
awk '$4 > 80000 {print}' emp.txt
```

To print only the employee name for matching records:

```bash
awk '$4 > 80000 {print $2}' emp.txt
```

The condition is evaluated against the selected field. The action inside the braces determines what is printed.

### Print the last field — `$NF`

```bash
awk '{print $NF}' emp.txt
```

`NF` represents the number of fields in the current record. Prefixing it with `$` selects the last field.

### Count fields and records — `NF` and `NR`

```bash
awk '{print NF}' emp.txt
awk '{print NR, $0}' emp.txt
```

- `NF` — number of fields in the current record.
- `NR` — number of records read so far; in the class example it was used to show record/line numbers.

### Change the field separator — `-F`

The employee example was then changed to comma-separated values. The instructor used `-F` to tell `awk` which character separates fields.

```bash
awk -F ',' '{print $2}' emp.txt
```

Here, the comma is the field separator and `$2` selects the second field.

If the file uses the default whitespace separation, the class example did not need `-F`.

### Filter by text in a field

The instructor demonstrated matching a particular designation in field 3 and printing selected fields:

```bash
awk -F ',' '$3 == "dev" {print $2, $4}' emp.txt
```

The equality comparison checks whether field 3 equals the supplied text. The print action selects the name and salary fields.

### Use two conditions — `&&`

The class combined two conditions: salary greater than 60,000 **and** designation equal to `dev`.

```bash
awk -F ',' '$4 > 60000 && $3 == "dev" {print}' emp.txt
```

Both conditions must be true for a record to be printed. The instructor also explained that selecting fields in the print action is optional; printing the complete record returns the whole row.

### Select records by record number — `NR`

Print the third record:

```bash
awk 'NR == 3 {print $0}' emp.txt
```

The class also demonstrated selecting a range of records using two conditions:

```bash
awk 'NR >= 2 && NR < 4 {print $0}' emp.txt
```

This selects records 2 and 3. The instructor also noted that individual record numbers can be selected with separate equality conditions.

## 3. Log-file search scenario with `grep`

The instructor introduced a Linux-administration scenario using an application log at:

```text
/var/log/app.log
```

The example log records included information messages and error messages. The class practised these requirements:

| Requirement | Command pattern discussed |
|---|---|
| Find error messages | `grep 'error' /var/log/app.log` |
| Count matching error lines | `grep -c 'error' /var/log/app.log` |
| Ignore uppercase/lowercase differences | `grep -i 'error' /var/log/app.log` |
| Show matching line numbers | `grep -n 'error' /var/log/app.log` |
| Exclude database-related matches from error results | `grep 'error' /var/log/app.log | grep -v 'database'` |
| List filenames containing a match across named files | `grep -l 'error' app.log db.log payment.log` |
| Follow a log as new lines appear | `tail -f /var/log/app.log` |

### Excluding matches with a pipe

The instructor explained that the pipe (`|`) sends the output of the first command to the next command.

```bash
grep 'error' /var/log/app.log | grep -v 'database'
```

The first `grep` selects error lines. The second `grep -v` excludes lines containing `database` from that output.

### Search across multiple files — `-l`

```bash
grep -l 'error' app.log db.log payment.log
```

The `-l` option displays the names of files that contain at least one matching line, rather than printing the matching lines.

### Follow a log and filter incoming lines

The class revisited `tail -f` for continuously following a log file and introduced `grep --line-buffered` for displaying matching lines as they arrive through a pipeline.

```bash
tail -f /var/log/app.log | grep --line-buffered 'error'
```

This combines live log following with filtering for the `error` pattern.

**Path reminder from class:** When a question provides a complete path such as `/var/log/app.log`, use that absolute path. A relative path depends on the current working directory.

## 4. Homework practice — `sed` and an application configuration file

The instructor assigned this scenario for practice. The file name is `config.txt`. The sample configuration shown in class used entries like these:

```ini
APP_NAME=Myapp
PORT=8080
DATABASE_HOST=localhost
DEBUG=true
```

The tasks mention replacing `development` with `production`, so an `ENVIRONMENT=development` entry was added to the practice file. The commands below print the transformed result without changing the original file; none uses `sed -i`.

### 1. Replace `development` with `production`

```bash
sed 's/development/production/g' config.txt
```

- `s` means substitute.
- The first text is the search pattern; the second is the replacement.
- `g` replaces every occurrence on each matching line.
- Without `-i`, the changed result is printed to the terminal and the file stays unchanged.

### 2. Delete the complete `DEBUG` configuration line

```bash
sed '/^DEBUG/d' config.txt
```

- `/^DEBUG/` selects lines that begin with `DEBUG`.
- `d` deletes the selected line from the output.
- Without `-i`, this does not delete the line from the original file.

### 3. Print only the database configuration

```bash
sed -n '/DATABASE_HOST/p' config.txt
```

- `-n` suppresses automatic printing.
- `/DATABASE_HOST/` selects the line containing that text.
- `p` prints the selected line.

This matches the uppercase key used in the sample file. Matching is case-sensitive unless a separate case-insensitive option is used.

### 4. Replace `DEBUG` with `INFO` everywhere in the file

```bash
sed 's/DEBUG/INFO/g' config.txt
```

This replaces every occurrence of the uppercase text `DEBUG` in the output. The original file remains unchanged because `-i` is not used.

### 5. Insert `MAX_CONNECTIONS=100` after the `PORT` line

```bash
sed '/^PORT=/a\
MAX_CONNECTIONS=100' config.txt
```

- `/^PORT=/` selects the line beginning with `PORT=`.
- `a` appends the supplied text after the selected line.
- The inserted key is written as `MAX_CONNECTIONS` (plural), matching the task.

A line-number alternative was also practised: `sed '4i\\MAX_CONNECTIONS=100' config.txt` inserts before line 4. That depends on the port line being line 3 and the desired insertion point being line 4, so matching the `PORT=` line is more robust.

### 6. Replace the complete line containing `DATABASE_HOST`

Example replacement value (the homework prompt did not specify a new value):

```bash
sed '/^DATABASE_HOST=/c\
DATABASE_HOST=127.0.0.1' config.txt
```

- `/^DATABASE_HOST=/` selects the database-host configuration line.
- `c` replaces the complete selected line.
- `127.0.0.1` is only an example replacement value; use the value required by the exercise or instructor.

### Important notes from practice

- `sed 's/old/new/g' file` prints a transformed result; it does not save the change to the original file.
- `sed -i ... file` edits the original file in place. Use it only when a permanent edit is intended and the command has been checked.
- Linux text matching is case-sensitive by default. For example, `DATABASE_HOST`, `Database_HOST`, and `database_host` are different strings.
- The sample file and practice file may contain additional entries. The commands above operate on matching text or lines, not on a fixed output line number unless a line number is explicitly used.
- The instructor assigned these tasks as homework; the solutions in this section were completed during subsequent hands-on practice, not demonstrated in the original class.

## 5. Quick revision

| Item | Meaning |
|---|---|
| `grep -E` | Enables extended regular expressions |
| `|` in an extended regex | OR between alternative patterns |
| `^` | Beginning of a line |
| `$` | End of a line |
| `[0-9]` | One digit |
| `[A-Z]` / `[a-z]` | One uppercase / lowercase letter |
| `+` | One or more occurrences of the preceding pattern |
| `{5}` | Exactly five occurrences |
| `awk` | Processes text records and fields |
| `$0` | Complete current record |
| `$1`, `$2`, ... | Individual fields |
| `NF` | Number of fields in current record |
| `$NF` | Last field |
| `NR` | Record number |
| `-F ','` | Use comma as the field separator |
| `&&` | AND: both conditions must be true |
| `grep -l` | List filenames containing a match |
| `grep -v` | Exclude matching lines |
| `tail -f` | Follow new lines added to a file |
| `grep --line-buffered` | Display matching piped lines without waiting for normal output buffering |

## 6. Class coverage

**Covered in this class:**
- Extended regular-expression patterns with `grep -E`.
- Anchors, character ranges, plus and repetition counts.
- `awk` field selection, filtering, separators, record and field counts, and multiple conditions.
- Practical `grep` operations for application log files.
- A `sed` configuration-file homework scenario.

**Assigned for the next class:** Solve the six configuration-file tasks listed above.
