# User management

Linux is a multi-user system. Every process runs as a user, and every file belongs to a user and a group. User management is the practice of creating, changing and removing those accounts, and deciding what each of them is allowed to do.

A user is identified by a number called a UID. Groups collect users, so that permissions can be given to many people at once. The special user `root` (UID 0) can do anything on the system.

Understanding user management is essential for system administration, DevOps, and Site Reliability Engineering (SRE). It controls who can log in, who can read logs or restart services, and who can become root. It also shows up everywhere in observability and eBPF: events are tagged with the UID of the process, and containers later map and isolate these IDs.

## Who am I?

```bash
whoami
id
groups
```

Example output of `id`:

```text
uid=1000(lahiru) gid=1000(lahiru) groups=1000(lahiru),27(sudo)
```

## Create a user

```bash
sudo useradd -m alice
```

`-m` creates the home directory (`/home/alice`).

Set a password:

```bash
sudo passwd alice
```

On Debian and Ubuntu, `adduser alice` does both steps interactively and is
friendlier.

## Switch user

```bash
su - alice
```

The `-` gives you alice's full login environment (home directory, `PATH`).
Without it you keep much of your current environment. Leave with `exit`.

## Give sudo access

Add the user to the sudo group.

Ubuntu and Debian:

```bash
sudo usermod -aG sudo alice
```

Red Hat based systems use the `wheel` group instead:

```bash
sudo usermod -aG wheel alice
```

Always use `-a` (append). Without it, `usermod -G` **replaces** all of the
user's other groups.

Check the result:

```bash
id alice
groups alice
sudo -l -U alice       # what alice may run with sudo
```

## Where the information lives

```bash
/etc/passwd     users: name, UID, GID, home, shell (readable by everyone)
/etc/shadow     password hashes (readable only by root)
/etc/group      groups and their members
/etc/sudoers    who may use sudo (edit with: sudo visudo)
```

```bash
grep alice /etc/passwd
```

```text
alice:x:1001:1001::/home/alice:/bin/bash
```

The `x` means the password hash is stored in `/etc/shadow`. Use `visudo` to
edit the sudoers file, because it checks the syntax before saving and a
mistake there can lock you out of sudo.

## See who is logged in

```bash
who          # logged in users
w            # what they are doing
last         # login history
```

## Mini experiment

Create a temporary user, log in, and remove it:

```bash
sudo useradd -m testuser
sudo passwd testuser
su - testuser
whoami
exit
sudo userdel -r testuser
```

`userdel -r` also deletes the home directory and the mail spool. Do this on a
test machine or VM, not on a shared server.

Check what the user could and could not do:

```bash
su - testuser
cat /etc/shadow        # Permission denied
ls /root               # Permission denied
```

## Users and files

Ownership is stored as numbers. Compare with the file permissions lesson:

```bash
ls -l /etc/shadow
ls -ln /etc/shadow     # numeric UID and GID
```

Change the owner and group:

```bash
sudo chown alice:alice file.txt
```

## Lock or remove access

```bash
sudo passwd -l alice        # lock the password
sudo usermod -s /usr/sbin/nologin alice   # no interactive shell
sudo userdel -r alice       # delete the user and the home directory
```

## Why this matters for observability and eBPF

- Many services run as dedicated users (`www-data`, `postgres`) with few
  rights. This limits the damage if one is broken into.
- `ps -eo user,pid,cmd` and tools such as `execsnoop-bpfcc` show the user that
  started each process.
- Containers use user namespaces to map a user inside the container to a
  different UID on the host. You will see this in the containers section.

## Key takeaway

Linux security is heavily based on users, groups, and permissions.

Next module: [Operating system concepts →](../../03-os-concepts/1-processes_threads/README.md)
