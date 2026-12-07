# PATH and command lookup

`PATH` is an environment variable that holds a list of directories. When you type the name of an external command, the shell searches these directories, from left to right, for an executable file with that name.

Without `PATH` you would have to type the full location every time, for example `/usr/bin/ls` instead of `ls`. It is also the reason a program you just installed may not run until its directory is added to `PATH`.

Understanding `PATH` is essential for system administration, DevOps, and Site Reliability Engineering (SRE). Many incidents come down to "command not found" or the wrong version of a tool being run. Cron jobs and services use a much smaller `PATH` than your terminal, which is a classic reason a script works by hand and fails when scheduled.

## View PATH

```bash
echo $PATH
```

Example output:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/home/lahiru/.local/bin
```

Directories are separated by `:`. To show one per line:

```bash
echo $PATH | tr ':' '\n'
```

## Find commands

```bash
which python3
which -a python3
whereis bash
command -v python3
```

- `which -a` lists every match in `PATH`, not only the first.
- `whereis` also finds the manual page and source locations.
- `command -v` is the portable way to check for a command in scripts.

## Add your own command

Create a personal bin directory:

```bash
mkdir -p ~/bin
```

Create a script:

```bash
cat > ~/bin/hello <<'EOF'
#!/bin/bash
echo "Hello from PATH"
EOF
```

Make it executable (see the file permissions lesson):

```bash
chmod +x ~/bin/hello
```

Add the directory to `PATH`:

```bash
export PATH="$HOME/bin:$PATH"
```

Run it from anywhere:

```bash
hello
```

### Make it permanent

`export` only lasts for the current shell. Add the same line to `~/.bashrc`
and reload it:

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Order matters

Putting `$HOME/bin` **before** `$PATH` makes your script win over a system
command with the same name. Putting it after means the system one wins.

Never add `.` (the current directory) to `PATH`. A file named `ls` in a
directory you visit could then run instead of the real `ls`.

## Debugging command problems

```bash
hello
bash: hello: command not found
```

| Problem | Check |
|---------|-------|
| `command not found` | `echo $PATH`, is the directory listed? Is the name spelled correctly? |
| `Permission denied` | the file is not executable: `ls -l`, then `chmod +x` |
| `bad interpreter` | wrong path after `#!`, or Windows line endings (`^M`) |
| An old version runs | `which -a name` and `hash -r` |

### Windows line endings

A script written on Windows and run in WSL can fail with
`/bin/bash^M: bad interpreter`. The file has `CRLF` line endings. Convert it:

```bash
sed -i 's/\r$//' ~/bin/hello
```

## PATH in cron and services

Programs started by cron or systemd do not read your `~/.bashrc`, so they get a
short default `PATH` (often just `/usr/bin:/bin`). In scheduled scripts, use
absolute paths, or set `PATH` at the top of the script.

## Key takeaway

`PATH` controls how Linux finds programs.

[Next lesson: Aliases and functions →](../06-aliases_functions/README.md)
