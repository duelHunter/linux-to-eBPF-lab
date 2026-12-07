# Shell vs terminal

People often say "terminal" and "shell" as if they were the same thing, but they are two different programs. The terminal is the window you type into. The shell is the program inside it that understands what you type.

Knowing the difference explains why you can change your shell without changing your terminal, and why a remote SSH session behaves like a local one. Both look the same from the outside, but they are separate layers.

Understanding this is useful for system administration, DevOps, and Site Reliability Engineering (SRE), especially when you debug a login problem, a session that shows the wrong environment, or a script that behaves differently from your interactive terminal. In process listings and traces, the terminal also appears as the `TTY` of a process.

## Terminal

The application window that displays text and sends your key presses.

Examples:

- GNOME Terminal
- Windows Terminal
- Konsole

## Shell

The program running inside the terminal that reads your commands and runs
them.

Examples:

- bash
- zsh
- fish

## How they fit together

```bash
Keyboard / screen
      │
      ▼
Terminal (GNOME Terminal, Windows Terminal, Konsole)
      │      connected through a pseudo-terminal, e.g. /dev/pts/0
      ▼
Shell (bash, zsh, fish)
      │      fork + exec
      ▼
Commands (ls, ps, node)
```

On your WSL setup, Windows Terminal is the terminal and `bash` is the shell
inside it.

## Check your shell

```bash
echo $0
ps -p $$
tty
```

For example,

![Output of echo $0, ps -p $$ and tty showing a Bash shell on /dev/pts/2](present-shell.png)

- `echo $0` prints the name of the shell you are running right now.
- `ps -p $$` shows the process of the current shell (`$$` is its PID).
- `tty` prints the terminal device the shell is connected to, for example
  `/dev/pts/0`.

### `$SHELL` is not always the current shell

`echo $SHELL` shows your **login shell**, the one set in `/etc/passwd`. It does
not change when you start another shell inside it.

```bash
echo $SHELL     # /bin/bash
sh              # start another shell
echo $0         # sh
echo $SHELL     # still /bin/bash
exit
```

To see all installed shells, and to change the default one:

```bash
cat /etc/shells
chsh -s /usr/bin/zsh
```

## Try it: one terminal, two shells

Open the terminal, run `tty`, then open a second terminal tab and run `tty`
again. Each tab has its own pseudo-terminal and its own shell process:

```bash
ps -o pid,tty,cmd -C bash
```

Closing a terminal closes its pseudo-terminal, and the shell (and the programs
it started in the foreground) receives a hang-up signal (`SIGHUP`).

## Notes

1. Is SSH a terminal?

    No. `ssh` connects your local terminal to a shell on another machine. The
    remote side creates a pseudo-terminal for that session, so it behaves like
    a local terminal.

2. Why do `TTY` values appear in `ps`?

    The `TTY` column shows which terminal a process belongs to. A `?` means
    it has no terminal, which is typical for background services started by
    systemd.

## Key takeaway

- Terminal = interface (displays text, sends keys)
- Shell = command processor (understands and runs commands)

[Next lesson: Builtins vs external commands →](../03-builtins_vs_external/README.md)
