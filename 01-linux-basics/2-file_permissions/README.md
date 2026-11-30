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


## Understanding Permission Representation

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


## Changing File Permissions with `chmod`

The `chmod` \(change mode) command is used to modify file and directory permissions.

There are two ways to set permissions:

### Numeric (Octal) Method

Each permission has a numeric value:

- Read (`r`\) = 4
- Write (`w`\) = 2
- Execute (`x`\) = 1

Add these values together to calculate the required permission.

| Permission | Calculation | Value |
|--------|--------|--------|
| `rwx` | 4 + 2 + 1 | 7 |
| `rw-` | 4 + 2 | 6 |
| `r-x` | 4 + 1 | 5 |
| `r--` | 4 | 4 |
| `-wx` | 2 + 1 | 3 |
| `-w-` | 2 | 2 |
| `--x` | 1 | 1 |
| `---` | 0 | 0 |

**Example:**

```bash
chmod 755 script.sh
```

This sets the permissions as follows:

```text
Owner:  rwx (7)
Group:  r-x (5)
Others: r-x (5)
```

Other commonly used permission combinations:

| Command | Owner | Group | Others | Use case |
|--------|--------|--------|--------|--------|
| `chmod 777 file` | rwx | rwx | rwx | Generally unsafe; unrestricted access |
| `chmod 755 file` | rwx | r-x | r-x | Executable scripts and directories |
| `chmod 644 file` | rw- | r-- | r-- | General files |
| `chmod 600 file` | rw- | \--- | \--- | Private files |
| `chmod 700 file` | rwx | \--- | \--- | Private executable scripts |
| `chmod 750 file` | rwx | r-x | \--- | Restricted group access |

**Important:** Avoid using `777` unless there is a specific, justified requirement because it allows everyone to read, modify, and execute the file.

### Symbolic Method

Instead of numeric values, you can use permission symbols.

| Symbol | Meaning |
|--------|--------|
| `u` | Owner (user) |
| `g` | Group |
| `o` | Others |
| `a` | All users |
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permissions |

**Examples:**

```bash
# Give the owner execute permission
chmod u+x script.sh

# Remove write permission from others
chmod o-w file.txt

# Give the group read and write permissions
chmod g+rw file.txt

# Set read-only permissions for everyone
chmod a=r file.txt

# Remove execute permission from everyone
chmod a-x script.sh
```

### Recursive Permissions

Use the `-R` option to apply permission changes recursively to a directory and its contents.

```bash
chmod -R 755 /var/www/html
```

This applies the permissions to all files and directories underneath the specified path.

**Warning:** Applying the same permissions recursively can be dangerous. Directories generally need execute permission for traversal. That means to access for a directory, that user needs executable permissions for that directory. But while using this command, ordinary files usually should not be executable unnecessarily. 

## Changing File Ownership with `chown`

The `chown` \(change owner) command changes the owner and optionally the group associated with a file or directory.

**Syntax:**

```bash
chown [owner]:[group] filename
```

**Examples:**

```bash
# Change the file owner
sudo chown lahiru file.txt

# Change the file group
sudo chown :developers file.txt

# Change both owner and group
sudo chown lahiru:developers file.txt

# Change ownership recursively
sudo chown -R lahiru:developers /var/www/html
```

To inspect ownership:

```bash
ls -l file.txt
```

Example:

```text
-rw-r--r-- 1 lahiru developers 1024 Nov 30 10:00 file.txt
```

Here:

- `lahiru` is the file owner.
- `developers` is the assigned group.

## Understanding Directory Permissions

File and directory permissions have slightly different meanings.

| Permission | On files | On directories |
|--------|--------|--------|
| Read (`r`\) | Read file contents | List directory contents |
| Write (`w`\) | Modify file contents | Create, delete, or rename directory entries |
| Execute (`x`\) | Execute the file | Traverse or access entries within the directory |

**Example:**

```bash
chmod 644 report.txt
chmod 755 /var/www/html
```

The first command allows the owner to modify the file while others can read it.

The second command allows everyone to traverse and list the directory, while only the owner can modify its contents (assuming no additional ACLs or other access controls).

**Important:** Directory write permission controls the ability to create, delete, and rename entries. Removing write permission from a file alone does not necessarily prevent someone from deleting it if they have sufficient permissions on its parent directory.

## Security Best Practices

1. **Follow the principle of least privilege:** Give users and applications only the permissions they actually need.
2. **Avoid `chmod 777`:** Do not grant unrestricted access as a quick fix for permission issues.
3. **Protect sensitive files:** Use restrictive permissions for SSH private keys, credentials, and configuration files.
4. **Use groups:** Manage shared access through Linux groups rather than granting permissions individually.
5. **Review ownership:** Ensure application files and directories belong to the appropriate users and groups.
6. **Be careful with recursive changes:** Avoid blindly running `chmod -R` or `chown -R` on system directories.
7. **Use ACLs when necessary:** Apply granular permissions when traditional owner/group/others permissions are insufficient.
8. **Audit permissions regularly:** Review sensitive directories, executable files, and service configurations.

---

[Next lesson: Process management →](../3-process_management/README.md)
