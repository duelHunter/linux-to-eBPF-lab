# Bash scripting

A Bash script is a text file that contains shell commands, which Bash runs from top to bottom. Anything you can type in the terminal can go into a script, together with variables, conditions, loops and functions.

Scripts turn work you do by hand into something repeatable. Backups, health checks, deployments and log cleanup are usually small Bash scripts that run on a schedule or on a trigger.

Writing scripts is essential for system administration, DevOps, and Site Reliability Engineering (SRE). It is how engineers automate operations and build custom checks, and the scripts that cron jobs and services run are often the first place to look when something silently stops working.

## Your first script

Create `backup.sh`:

```bash
#!/bin/bash
echo "Starting backup..."
tar -czf backup.tar.gz ~/Documents
echo "Backup completed"
```

- `#!/bin/bash` is the **shebang**. It tells the kernel which program should
  run the file.

Make it executable (see the file permissions lesson):

```bash
chmod +x backup.sh
```

Run it:

```bash
./backup.sh
```

You can also run it without the execute bit: `bash backup.sh`.

## Learn these first

### Variables and arguments

```bash
name="Lahiru"
echo "Hello $name"
echo "First argument: $1"
echo "All arguments: $@"
```

Run `./script.sh one two` to see `$1` and `$@`.

### Command substitution

Store the output of a command:

```bash
today=$(date +%F)
echo "Backup for $today"
```

### Conditions

```bash
if [ -f file.txt ]; then
    echo "file exists"
else
    echo "file not found"
fi
```

| Test | True when |
|------|-----------|
| `-f path` | it is a regular file |
| `-d path` | it is a directory |
| `-e path` | it exists |
| `-z "$var"` | the string is empty |
| `$a -eq $b` | numbers are equal |
| `"$a" = "$b"` | strings are equal |

Leave spaces inside the brackets: `[ -f file ]`.

### Loops

```bash
for f in *.txt; do
    echo "Found $f"
done
```

### Functions

```bash
backup() {
    echo "Backing up $1"
}
backup ~/Documents
```

### Exit codes

```bash
exit 0      # success
exit 1      # failure
```

The exit code is how cron, monitoring tools and other scripts know whether your
script worked.

## Safer scripts

Add this near the top:

```bash
set -euo pipefail
```

| Option | Effect |
|--------|--------|
| `-e` | stop at the first command that fails |
| `-u` | treat an undefined variable as an error |
| `-o pipefail` | a pipeline fails if any command in it fails |

Debug with:

```bash
bash -x ./backup.sh      # print every command before it runs
shellcheck backup.sh     # finds common mistakes (sudo apt install shellcheck)
```

## Log from a script

Print to a file, or send a message to the system journal:

```bash
echo "$(date '+%F %T') backup done" >> backup.log
logger -t backup "backup done"
```

Then read it like any other service log:

```bash
journalctl -t backup
```

## Mini project

Write a script that:

- Creates a folder
- Copies a file
- Logs the time
- Prints success/failure

Try it yourself first. One possible solution:

```bash
#!/bin/bash
set -u

dest="backup_$(date +%F)"
log="backup.log"

mkdir -p "$dest"

if cp notes.txt "$dest/"; then
    echo "$(date '+%F %T') success" >> "$log"
    echo "Backup succeeded"
else
    echo "$(date '+%F %T') failed" >> "$log"
    echo "Backup failed" >&2
    exit 1
fi
```

Check that it works, then break it on purpose (rename `notes.txt`) and confirm
that the exit code changes:

```bash
./backup.sh
echo $?
```

## Key takeaway

A script is a saved sequence of commands with logic. Use exit codes, logs and
`set -euo pipefail`, so failures are visible and not silent.

[Next lesson: SSH →](../08-ssh/README.md)
