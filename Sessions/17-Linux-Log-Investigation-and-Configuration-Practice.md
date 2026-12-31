# Day 17 — Linux Log Investigation and Configuration Practice

**Session focus:** Scenario-based practice and revision of `sed`, `grep`, `awk`, `head`, `tail`, pipes, redirection and directory creation.

> The instructor described this session as practice/revision, not a new-topic lecture. The notes below capture the commands and scenarios demonstrated or discussed in the transcript.

## 1. Review: `sed` configuration-file homework

The class reviewed the previous `config.txt` scenario:

1. Replace `development` with `production`.
2. Delete the DEBUG configuration line.
3. Print the database configuration.
4. Replace `debug` with `info`.
5. Append a maximum-connections setting after the port line.
6. Change the complete database-host line.

Examples discussed:

```bash
sed 's/development/production/g' config.txt
sed -i '/DEBUG/d' config.txt
sed -n '/DATABASE/p' config.txt
sed 's/debug/info/g' config.txt
sed '/PORT/a\
MAX_CONNECTIONS=100' config.txt
sed '/DATABASE_HOST/c\
DATABASE_HOST=192.168.12.12' config.txt
```

The instructor explained that `-i` makes edits directly in the original file. Review commands carefully before using in-place editing. Matching is case-sensitive by default.

## 2. Scenario: Analyse server-usage data with AWK

A monitoring script generates a file named `server_usage_log` with columns in this order:

| Field | Meaning | AWK field |
|---|---|---|
| 1 | PID | `$1` |
| 2 | User | `$2` |
| 3 | CPU usage | `$3` |
| 4 | Memory usage | `$4` |

The class used AWK to answer these questions:

### Display only the user column

```bash
awk '{print $2}' server_usage_log
```

### Display PID and CPU usage

```bash
awk '{print $1, $3}' server_usage_log
```

### Display processes with CPU usage greater than 80

```bash
awk '$3 > 80 {print}' server_usage_log
```

### Display processes belonging to root

```bash
awk '$2 == "root" {print $0}' server_usage_log
```

### Display processes where CPU is greater than 70 and memory is greater than 50

```bash
awk '$3 > 70 && $4 > 50 {print $0}' server_usage_log
```

**Notes:**
- `$0` represents the complete current row.
- `&&` means both conditions must be true.
- `NR > 1` can be added when the first row is a header and should be excluded; the instructor explained this as an optional way to skip the header.
- The example assumes CPU and memory values are represented numerically in the file. Do not add a percent sign to numeric comparisons unless the data format requires parsing it.

## 3. Scenario: Investigate an e-commerce payment issue using logs

The scenario used these example log files under `/var/log/myapp/`:

- `app.log`
- `database.log`
- `payment.log`
- `access.log`

A customer cannot complete a payment. The task is to inspect application logs and save an investigation report.

### Create a dated investigation directory

The instructor recommended creating the report directory under the user's home directory rather than directly under the root directory, where normal users may not have write permission.

Example:

```bash
mkdir -p ~/DevOps/investigation-2026-12-30
```

A date can also be generated dynamically, but the class accepted a manually written date as well.

### Find errors in app.log and save them in the report directory

```bash
grep -i "error" /var/log/myapp/app.log > ~/DevOps/investigation-2026-12-30/errors.txt
```

- `grep` searches for matching lines.
- `-i` ignores case, so ERROR, Error and error can match.
- `>` redirects the result into a separate file (overwriting that destination file if it already exists).

### Display the first 10 error lines from payment.log

```bash
grep -i "error" /var/log/myapp/payment.log | head -10
```

The pipe sends the matching lines from `grep` to `head`.

### Follow payment.log continuously and show error lines

```bash
tail -f /var/log/myapp/payment.log | grep --line-buffered -i "error"
```

- `tail -f` follows new lines appended to the log.
- `grep -i` matches error text without case sensitivity.
- `--line-buffered` helps matching lines appear promptly while processing a live stream.

To display the latest 20 lines of a log (not necessarily only errors):

```bash
tail -20 /var/log/myapp/payment.log
```

The transcript also mentioned `logger` and `journalctl` as ways to work with system logs; these were mentioned briefly, not taught as the focus of this practice scenario.

## 4. Scenario: Application directory structure and configuration management

The instructor described an application directory containing configuration, backup, logs and scripts directories.

Example structure:

```text
/home/devops/apps/app/
├── config/
├── backup/
├── logs/
└── scripts/
```

Create the structure:

```bash
mkdir -p /home/devops/apps/app/{config,backup,logs,scripts}
```

The transcript also refers to an existing configuration file at `/home/devops/app/config.txt`, then discusses placing the production configuration file inside the `config` directory. Confirm the actual directory and file path in the working environment before running commands; the singular/plural `app/apps` paths in the spoken explanation are not fully consistent.

### Change the environment from development to production

Example for a configuration file located at `/home/devops/apps/app/config/config.txt`:

```bash
sed -i 's/ENVIRONMENT=development/ENVIRONMENT=production/g' /home/devops/apps/app/config/config.txt
```

This is an in-place edit: it changes the original file.

### Change DEBUG=true to DEBUG=false and LOG_LEVEL=debug to LOG_LEVEL=info

```bash
sed -i -e 's/DEBUG=true/DEBUG=false/g' -e 's/LOG_LEVEL=debug/LOG_LEVEL=info/g' /home/devops/apps/app/config/config.txt
```

- `-i` edits the file in place.
- `-e` supplies an editing expression; multiple `-e` expressions allow multiple substitutions in one command.
- Each substitution uses the `s/old/new/g` form.

### Display only the database configuration using AWK

```bash
awk -F= '/^DATABASE/ {print $1, $2}' /home/devops/apps/app/config/config.txt
```

- `-F=` sets the field separator to the equals sign. Do not put spaces around the separator in this option.
- `^DATABASE` matches lines beginning with DATABASE.
- `$1` is the configuration key and `$2` is its value.

### Display the first five lines of the production configuration

```bash
head -5 /home/devops/apps/app/config/config.txt
```

## 5. Key takeaways

- AWK fields let us select columns and filter rows using conditions.
- Pipes connect command output to another command.
- Redirection saves command output into a file.
- `grep -i` is useful when log messages may use different letter cases.
- `tail -f` follows a changing log file; `grep --line-buffered` helps filter a live stream.
- `sed -i -e` can apply multiple substitutions directly to a configuration file.
- `awk -F=` is useful for key-value configuration lines separated by `=`.
- Always verify paths and review commands before making permanent configuration changes.

## 6. Practice checklist

- [ ] Extract selected columns from `server_usage_log` with AWK.
- [ ] Filter CPU and memory usage using AWK conditions.
- [ ] Create a dated investigation directory.
- [ ] Save case-insensitive error matches to a report file.
- [ ] Use `grep` with `head` through a pipe.
- [ ] Follow a payment log with `tail -f` and filter errors.
- [ ] Create the application directory structure.
- [ ] Apply multiple configuration substitutions with `sed -i -e`.
- [ ] Extract database key-value settings with `awk -F=`.

---
*Learner-created notes based on the class transcript. Example paths and values should be adjusted to the actual lab environment before execution.*

## 7. Lab verification and safe execution notes

Before running the examples in a VM or on a server:

1. Confirm that the sample log and configuration paths exist in your environment. The paths in this scenario are illustrative and may not exist on a fresh Ubuntu VM.
2. Check the input file before filtering it, for example with `cat` or `head`.
3. Run non-destructive `sed` commands first to preview the output. Add `-i` only when a permanent file update is intended.
4. When using `>`, remember that the destination file is overwritten. Use a new report filename when the earlier report must be preserved.
5. Stop a live `tail -f` command with `Ctrl+C` when monitoring is complete.
6. Verify the result after each configuration change by reading the file again.

These checks help prevent accidental edits and make log-investigation results easier to validate.
