# Shell & System Administration

This section focuses on how users interact with Linux systems through the shell. The goal is to understand how commands are interpreted, executed, automated, and administered.

## Lessons

| # | Lesson | What you learn |
|---|--------|----------------|
| 1 | [Bash fundamentals](01-bash_fundamentals/README.md) | variables, quoting, exit status, environment, redirection |
| 2 | [Shell vs terminal](02-shell_vs_terminal/README.md) | the difference between the two, TTYs, login shell |
| 3 | [Builtins vs external commands](03-builtins_vs_external/README.md) | `type`, `which`, why `cd` is a builtin |
| 4 | [Command execution flow](04-command_execution/README.md) | alias, function, builtin, PATH, then fork and exec |
| 5 | [PATH and command lookup](05-path_and_lookup/README.md) | how commands are found, adding your own |
| 6 | [Aliases and functions](06-aliases_functions/README.md) | shortcuts and reusable workflows, `~/.bashrc` |
| 7 | [Bash scripting](07-bash_scripting/README.md) | scripts, conditions, loops, exit codes |
| 8 | [SSH](08-ssh/README.md) | remote access, keys, config, port forwarding |
| 9 | [Cron jobs](09-cron_jobs/README.md) | scheduled automation and its pitfalls |
| 10 | [User management](10-user_management/README.md) | users, groups, sudo, `/etc/passwd` |

## How a command runs

```bash
You type: ls
   │
   ▼
Shell (bash): alias? function? builtin? search PATH
   │
   ▼
fork() + execve("/usr/bin/ls")
   │
   ▼
Kernel runs the process → exit status → back to the shell
```

## Final goal

By the end of this section, you should be able to:

- Explain how a command is executed
- Create reusable shell functions
- Write basic Bash scripts
- Connect to remote servers securely
- Automate tasks with cron
- Manage Linux users and permissions
- Debug common shell and PATH problems

This section gives you a real Linux administration foundation, which is the prerequisite for Docker, Kubernetes, observability, and eBPF.

[Start: Bash fundamentals →](01-bash_fundamentals/README.md)
