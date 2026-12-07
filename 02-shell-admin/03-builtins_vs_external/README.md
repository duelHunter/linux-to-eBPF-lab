# Builtins vs external commands

Not every command you type is a separate program. Some commands are implemented inside Bash itself (**builtins**), and others are executable files stored on disk (**external commands**).

For example, `cd` is part of the shell, while `ls` is a program located at `/usr/bin/ls`. They look the same when you use them, but the system treats them very differently.

Understanding this difference is useful for system administration, DevOps, and Site Reliability Engineering (SRE). It explains why some commands appear in process lists and traces and others do not, why `cd` cannot be a separate program, and why a command can behave differently in a script than in your terminal. It also shows how often your shell creates new processes, which is exactly what eBPF tools observe.

## Builtins

Implemented inside Bash. They run in the **current** shell process, so no new
process is created.

Examples:

```bash
cd pwd echo history exit
```

## External commands

Executable files on disk. Bash starts each one as a **separate process**.

Examples:

```bash
ls cp mv git python3
```

## Find out which is which

```bash
type cd
type ls
type echo
which ls
```

Example output:

![Output of type and which for builtins and external commands](builting-vs-external.png)

- `type` is a builtin and tells you how Bash will treat a name.
- `which` only searches for files in `PATH`, so it does not know about
  builtins.
- On many systems `type ls` shows `ls is aliased to 'ls --color=auto'`. That is
  an alias (see the next lessons).

Some names exist as both:

```bash
type -a echo
```

```text
echo is a shell builtin
echo is /usr/bin/echo
```

Bash uses the builtin first.

List all builtins, and read the help for one:

```bash
compgen -b | head
help cd
```

For example,

![help works for the builtin cd but has no topic for the external command ls](help-and-man.png)

For external commands use `man ls` instead.

## Why `cd` must be a builtin

Each process has its own current directory. If `cd` were a separate program,
it would start as a child process, change **its own** directory, and exit. Your
shell's directory would stay the same.

```bash
Shell (in /home)
   │  fork()
   ▼
Child process: cd /etc     ← changes only the child
   │  exit
   ▼
Shell (still in /home)
```

Commands that change the state of the shell itself (`cd`, `export`, `exit`)
have to run inside it.

## Mini experiment

Compare these two:

```bash
echo hello
/bin/echo hello
```

The output is the same, but the first runs inside the shell and the second
starts a new process. You can prove it with `strace` (from the system calls
lesson):

```bash
strace -f -e trace=execve bash -c 'echo builtin; /bin/echo external'
```

You will see `execve` calls for `bash` itself and for `/bin/echo`, but none for
the builtin `echo`.

## Key takeaway

Builtins run inside the current shell. External commands run as separate
processes, created with `fork()` and `exec()`.

[Next lesson: Command execution flow →](../04-command_execution/README.md)
