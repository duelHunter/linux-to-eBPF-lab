# File permissions commands

### Why this matters

Linux file permissions control who can read, write, or execute files and directories, protecting sensitive data, preventing unauthorized modifications, and maintaining system security and stability.

### Let's understand the Linux File Permissions,

Linux defines three permission categories:

| Category | Description |
|--------|--------|
| User (`u`\) | The owner of the file or directory. |
| Group (`g`\) | A group of users who belong to the file's assigned group. Each file has an associated group, and users belonging to that group receive the permissions specified for it. |
| Others (`o`\) | All other users on the system. |

Each category can have three types of permissions:

| Permission | Symbol | Numeric value | Description |
|--------|--------|--------|--------|
| Read | `r` | 4 | Read file contents or list directory contents. |
| Write | `w` | 2 | Modify a file or create/delete entries in a directory. |
| Execute | `x` | 1 | Execute a file or traverse a directory. |


### Understanding Permission Representation

Use the following command to inspect file permissions:

```bash
ls -l
```

Example output:

```text
-rwxr-xr-- 1 lahiru developers 1024 Nov 30 10:00 script.sh
```

The first ten characters represent the file type and permissions:

```text
- rwx r-x r--
│  │   │   │
│  │   │   └── Others
│  │   └────── Group
│  └────────── Owner
└───────────── File type
```

Breaking it down:

- `-`: Regular file.
- `rwx`: Owner can read, write, and execute.
- `r-x`: Group can read and execute but cannot modify.
- `r--`: Others can only read.

Other common file type indicators include:

| Symbol | File type |
|--------|--------|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe |
| `s` | Unix socket |


```bash
touch demo.txt
```

```bash
chmod 777 demo.txt
chmod 755 demo.txt
chmod 644 demo.txt
```

Verify

```bash
ls -l
```

Result is `-rwxr-xr-x`

```bash
chown [OPTIONS] USER[:GROUP] FILE_OR_DIRECTORY
```

[Next lesson: Process management →](../3-process_management/README.md)
