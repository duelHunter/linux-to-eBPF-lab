# Command execution flow

When you press Enter, Bash does a lot before your command runs. It reads the line, expands variables and wildcards, decides what the command name refers to, and only then asks the kernel to start it.

The most important step is the lookup. A name like `ls` can be an alias, a function, a builtin, or a file on disk, and Bash checks them in a fixed order.

Understanding this flow is essential for system administration, DevOps, and Site Reliability Engineering (SRE). It helps you debug the classic "wrong command executed" and "command not found" problems, and it shows exactly where the kernel gets involved: every external command becomes a `fork()` and an `exec()`, which you can observe with eBPF tools.

## Lookup order

When you type a command name, Bash searches in this order and stops at the
first match:

1. Alias
2. Function
3. Builtin
4. External executable (looked up in `PATH`)

(Shell keywords such as `if` and `for` are checked before these.)

```bash
You type: ls
   │
   ▼
Alias?        no
   │
   ▼
Function?     no
   │
   ▼
Builtin?      no
   │
   ▼
Search PATH   → /usr/bin/ls
```

## Practice

```bash
alias ll='ls -alF'
myfunc() { echo "function"; }

type ll
type myfunc
type cd
type ls
```

Example output:

```text
ll is aliased to `ls -alF'
myfunc is a function
cd is a shell builtin
ls is /usr/bin/ls
```

`type` shows how Bash resolves each name. Use `type -a name` to list **all**
matches, in the order Bash would use them:

```bash
type -a ls
```

## Bash remembers where commands are

After the first lookup, Bash caches the path of an external command so it does
not search `PATH` again.

```bash
hash          # show the cache
hash -r       # clear it
```

If you install or move a program and Bash still runs the old one, `hash -r`
fixes it.

## What happens after the lookup

For an external command, the rest of the flow uses the process calls you saw in
[processes and threads](../../03-os-concepts/1-processes_threads/README.md):

```bash
bash (PID 100)
   │ fork()                 child copy of the shell
   ▼
child (PID 200)
   │ execve("/usr/bin/ls")  replace the program with ls
   ▼
ls (PID 200)
   │ exit(0)
   ▼
bash (PID 100)              wait() collects the exit status → $?
```

Check the exit status of the last command:

```bash
ls /etc
echo $?
```

## Watch it happen

Install the tools from BCC and trace every program that starts. The command is
`execsnoop-bpfcc` on Ubuntu:

```bash
sudo execsnoop-bpfcc
```

Run `ls` in another terminal and you will see its PID, parent PID (the shell)
and arguments. This is the same fork + exec flow, seen from the kernel with
eBPF.

The BCC tool `bashreadline` goes further: it prints every command typed in any
running Bash.

## Debugging "wrong command executed"

```bash
type -a python3        # all matches, in lookup order
command -v python3     # the one that will run
echo $PATH
```

| Symptom | Likely cause |
|---------|--------------|
| A command behaves differently than expected | an alias or function hides the real one |
| `command not found` | not in `PATH`, or a typo |
| An old version runs after an upgrade | cached path, run `hash -r` |
| Works in your terminal, fails in cron | different `PATH` and no aliases in cron |

To skip an alias or function and run the real command:

```bash
\ls
command ls
```

## Key takeaway

Understanding this order helps debug "wrong command executed" problems: the
name you type is not always the program that runs.

[Next lesson: PATH and command lookup →](../05-path_and_lookup/README.md)
