# Bash fundamentals

Bash (Bourne Again SHell) is the default command interpreter on most Linux distributions. It reads the commands you type, asks the kernel to run them, and shows you the result. It is also a scripting language, so the same commands can be saved in a file and run automatically.

A shell is the program that sits between you and the operating system. Whenever you type `ls`, log in to a server, or run a deployment script, a shell is turning that text into processes.

Understanding Bash is essential for Linux system administration, DevOps, and Site Reliability Engineering (SRE). It helps engineers investigate incidents on a server with nothing but a terminal, automate repeated work, and read the scripts that start and monitor services. It also explains how programs receive their environment and how output moves between them, which you will see again when tracing system calls and eBPF events.

Run:

```bash
echo $SHELL
bash --version
pwd
whoami
date
```

- `echo $SHELL` prints the path of your login shell.
- `bash --version` shows which Bash version is installed.
- `whoami` prints the current user, `date` the current date and time.

## Variables

Create a variable and use it:

```bash
name="Lahiru"
echo "Hello $name"
```

- There must be **no spaces** around `=`. `name = "Lahiru"` fails, because Bash
  thinks `name` is a command.
- `$name` (or `${name}`) reads the value.

### Quoting

```bash
echo "Hello $name"    # double quotes: variables are expanded
echo 'Hello $name'    # single quotes: printed exactly as written
```

For example,

![Output of double quotes vs single quotes](quotes-difference.png)

| Quotes | Behavior |
|--------|----------|
| `"..."` | expands `$variables` and `$(commands)` |
| `'...'` | literal text, nothing is expanded |

Quote your variables (`"$name"`). Unquoted values are split on spaces, a
common cause of broken scripts.

## Exit status

Every command ends with a number. `0` means success, anything else means
failure.

```bash
ls /etc
echo $?        # 0

ls /nonexistent
echo $?        # non-zero
```

Commands can be chained using the exit status:

```bash
mkdir demo && cd demo      # run the second only if the first succeeded
cat missing.txt || echo "file not found"   # run the second only if the first failed
```

This is how scripts, cron jobs and monitoring checks decide whether something
worked.

## Environment variables

A normal variable exists only in the current shell. An **environment
variable** is also passed to every program started from it.

```bash
name="Lahiru"
bash -c 'echo "child sees: $name"'    # empty

export name
bash -c 'echo "child sees: $name"'    # child sees: Lahiru
```

View the environment:

```bash
env | head
printenv HOME
echo $HOME $USER
```

The kernel keeps the environment of every process, which you can read directly:

```bash
tr '\0' '\n' < /proc/$$/environ | head
```

`$$` is the PID of the current shell (see process management). Wrong or missing
environment variables are a frequent reason for "works on my machine, fails in
the service".

## Input, output and pipes

Every process starts with three streams:

```bash
          ┌─────────┐
 stdin 0 ─►         ├─► stdout 1
          │ process │
          │         ├─► stderr 2
          └─────────┘
```

Redirect them:

```bash
ls > files.txt                       # stdout to a file (overwrite)
ls >> files.txt                      # stdout to a file (append)
ls /nonexistent 2> errors.txt        # stderr to a file
ls /nonexistent > all.txt 2>&1       # both to the same file
```

Connect commands with a pipe, so the output of one becomes the input of the
next:

```bash
ps aux | grep sleep
cat /var/log/syslog | tail -n 20
```

The numbers 0, 1 and 2 are **file descriptors**. You will meet them again in
the system calls lesson.

## Key takeaway

Bash is both a command interpreter and a scripting language. Variables,
exit codes, the environment and redirection are the pieces everything else in
this module is built on.

[Next lesson: Shell vs terminal →](../02-shell_vs_terminal/README.md)
