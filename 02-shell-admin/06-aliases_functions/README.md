# Aliases and functions

Aliases and functions let you give your own names to commands and sequences of commands. An alias is a short text replacement, and a function is a small reusable piece of shell code that can take arguments.

Instead of typing the same long command or the same three steps over and over, you define them once and run them with a short name. Both are checked before the builtins and external commands in the lookup order you saw earlier.

Understanding them is useful for system administration, DevOps, and Site Reliability Engineering (SRE). During an incident, short helpers for the commands you repeat save time and reduce typing mistakes. They are also the first step toward scripts: a function is a script that lives inside your shell.

## Alias

A short text replacement.

```bash
alias gs='git status'
gs
```

More examples:

```bash
alias ll='ls -alF'
alias ..='cd ..'
alias ports='ss -tulnp'
```

List and remove them:

```bash
alias              # list all aliases
unalias gs         # remove one
```

An alias is **only** text substitution at the start of a command. It cannot
take arguments in the middle, and it does not work as a script.

## Function

Reusable logic. Use it when you need arguments or several steps.

```bash
mkcd() {
    mkdir -p "$1" && cd "$1"
}
```

Use it:

```bash
mkcd test-project
pwd
```

- `$1` is the first argument, `$2` the second, `$@` all of them.
- `&&` runs `cd` only if `mkdir` succeeded.

Show or remove a function:

```bash
declare -f mkcd    # print its definition
unset -f mkcd      # remove it
```

A function runs in the **current** shell, so it can change your directory,
unlike a separate script (see why `cd` is a builtin).

## Alias vs function

| | Alias | Function |
|---|-------|----------|
| What it is | text replacement | shell code |
| Arguments | only appended at the end | `$1`, `$2`, `$@` |
| Several commands | awkward | natural |
| Typical use | shortcuts | reusable workflows |

## Persist them

Aliases and functions disappear when the shell exits. To keep them, add them to
`~/.bashrc`:

```bash
nano ~/.bashrc
```

```bash
alias ll='ls -alF'

mkcd() {
    mkdir -p "$1" && cd "$1"
}
```

Reload the file in the current shell:

```bash
source ~/.bashrc
```

### Which startup file is read?

| Shell type | File read |
|------------|-----------|
| Login shell (SSH login, `bash -l`) | `/etc/profile`, then the first of `~/.bash_profile`, `~/.bash_login`, `~/.profile` |
| Interactive non-login shell (a new terminal tab) | `~/.bashrc` |
| Script (`bash script.sh`) | none of them |

On Ubuntu, `~/.profile` loads `~/.bashrc`, so one place is usually enough. That
last row matters: scripts, cron jobs and services do **not** get your aliases.

## Key takeaway

- Alias → shortcuts
- Function → reusable workflows

[Next lesson: Bash scripting →](../07-bash_scripting/README.md)
