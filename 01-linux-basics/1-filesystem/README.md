# File system commands

### The Motivation

In Linux, the file system is more than just a place to store files and directories. It provides an interface to many parts of the operating system, including processes, devices, kernal information, and system configuration.

Understanding filesystem commands is essential for navigating and managing Linux systems, particularly in SRE and system administration.
- As a System Reliability Engineer you have to navigate to server directories to locate configurarion files(`/etc`), inspect logs(`/var/log/`), investigate disk usage, and troubleshoot issues that leads to service outages. 
- Access virtual files such as `/proc/meminfo, /proc/stat`, and `/sys/fs/cgroup` to inspect memory, CPU, and resource usage. Monitoring agents use these interfaces to collect system metrics.
- In eBPF and System Tracing, Understand how tools such as opensnoop trace file access by processes. Explore locations such as `/sys/fs/bpf` for pinned eBPF objects and `/sys/kernel/tracing` for kernel tracing interfaces.

### Just understand these commands...

```bash
pwd
```

List the files in the current working directory.

```bash
ls
```

List the files including hidden files.

```bash
ls -a
```

List the files with detailed information.

```bash
ls -l
```

Show detailed information for all files, including hidden ones.

```bash
ls -la
```

List the files with human-readable file sizes (KB, MB, GB).

```bash
ls -lh
```

Change the directory.

```bash
cd
```

Moves up one level into the parent folder.

```bash
cd ..
```

Takes you directly back to your home directory (your user profile folder).

```bash
cd
cd ~
```

Create new folders (directories).

```bash
mkdir
```

Create a new empty file or update the last modified timestamp of an existing
file.

```bash
touch
```

Copy files or directories from one location to another.

```bash
cp
```

Cut and paste files or directories from one location to another, or rename it.

```bash
mv
```

Remove (delete) files or directories.

```bash
rm
```

Stay Curious. Don't forget to run commands and explore outputs.

[Next lesson: File permissions →](../2-file_permissions/README.md)