# SSH (Secure Shell)

SSH is a protocol and a tool for opening a shell on another machine over the network. All traffic between the two machines is encrypted, and you prove who you are with a password or, better, a cryptographic key.

Almost every Linux server you will ever manage is reached through SSH. You use the same shell and commands you have learned, but on a remote machine instead of your own.

Understanding SSH is essential for system administration, DevOps, and Site Reliability Engineering (SRE). It is the standard way to investigate and fix servers, copy files, and securely reach internal services. Its logs are also an important security signal, because every login and every failed attempt is recorded.

## Connect to a remote server

```bash
ssh user@server-ip
```

The first time, SSH shows the server's fingerprint and asks you to confirm it.
After you accept, it is saved in `~/.ssh/known_hosts`. If the fingerprint later
changes, SSH warns you, because it could be a different (or malicious) server.

```bash
ssh -p 2222 user@host                 # a different port
ssh -i ~/.ssh/id_ed25519 user@host    # a specific key
ssh user@host 'uptime'                # run one command and exit
```

## Key-based login

Passwords can be guessed. Keys are far safer. A key pair has two parts:

```bash
Private key  (~/.ssh/id_ed25519)      stays on your machine, never shared
Public key   (~/.ssh/id_ed25519.pub)  copied to the servers you want to access
```

### Generate a key pair

```bash
ssh-keygen -t ed25519
```

### Copy the public key to the server

```bash
ssh-copy-id user@server-ip
```

This appends your public key to `~/.ssh/authorized_keys` on the server. Now
`ssh user@server-ip` logs in without a password.

### Permissions matter

SSH refuses keys when the files are too open (see the file permissions
lesson):

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 600 ~/.ssh/authorized_keys
```

## Save connection settings

`~/.ssh/config`:

```text
Host web1
    HostName 192.168.1.20
    User lahiru
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

Then connect with just:

```bash
ssh web1
```

## Copy files

```bash
scp file.txt user@host:/tmp/
scp user@host:/var/log/syslog ./
```

## Reach a remote service (port forwarding)

Forward a port on the remote machine to your own machine. For example, to open a
Prometheus UI that is not exposed publicly:

```bash
ssh -L 9090:localhost:9090 user@server-ip
```

Then open `http://localhost:9090` in your browser.

## Mini experiment

SSH into your own machine:

```bash
ssh localhost
```

If it fails with `Connection refused`, no SSH server is running yet:

```bash
sudo apt install openssh-server
sudo systemctl status ssh
```

On WSL you may need `sudo service ssh start` first.

## The server side

The program that accepts connections is `sshd`, managed by systemd (see the
system logs lesson):

```bash
sudo systemctl status ssh
ss -tlnp | grep :22          # sshd listens on port 22 by default
```

Watch logins and failed attempts:

```bash
journalctl -u ssh -f
```

The main configuration file is `/etc/ssh/sshd_config`. Common hardening
options:

```text
PermitRootLogin no
PasswordAuthentication no
```

Reload after changes, and test in a second terminal before closing your
current session:

```bash
sudo systemctl reload ssh
```

## Debugging

```bash
ssh -v user@host       # verbose, shows each step
ssh -vvv user@host     # even more detail
```

| Message | Likely cause |
|---------|--------------|
| `Connection refused` | sshd not running, or wrong port |
| `Connection timed out` | firewall or network problem (see networking commands) |
| `Permission denied (publickey)` | key not installed, or wrong permissions |
| `Host key verification failed` | the server's key changed |

## Key takeaway

SSH is the standard tool for secure remote administration.

[Next lesson: Cron jobs →](../09-cron_jobs/README.md)
