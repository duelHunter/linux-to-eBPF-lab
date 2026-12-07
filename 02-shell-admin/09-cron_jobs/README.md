# Cron jobs

Cron is a Linux service that runs commands automatically at scheduled times. You describe when a command should run in a small table called a crontab, and the cron daemon starts it on time without anyone logged in.

Typical uses are backups, log cleanup, report generation and health checks. It is the simplest way to turn the scripts from the previous lesson into something that runs by itself.

Understanding cron is essential for system administration, DevOps, and Site Reliability Engineering (SRE). Many maintenance tasks run through it, and many "it silently stopped working" incidents come from a cron job that fails without anyone noticing. Knowing how to schedule, test and read the logs of a job is part of the job.

## Edit your crontab

```bash
crontab -e       # edit
crontab -l       # list
crontab -r       # remove ALL your jobs (careful)
```

## The schedule format

```bash
┌──────── minute        (0-59)
│ ┌────── hour          (0-23)
│ │ ┌──── day of month  (1-31)
│ │ │ ┌── month         (1-12)
│ │ │ │ ┌ day of week   (0-7, 0 and 7 = Sunday)
│ │ │ │ │
* * * * *  command to run
```

| Schedule | Meaning |
|----------|---------|
| `* * * * *` | every minute |
| `*/5 * * * *` | every 5 minutes |
| `0 * * * *` | every hour, on the hour |
| `0 2 * * *` | every day at 2:00 AM |
| `30 3 * * 1` | every Monday at 3:30 AM |
| `@reboot` | once, when the system starts |

### Example: every day at 2 AM

```bash
0 2 * * * /home/lahiru/backup.sh
```

## Test a job

Run every minute and write to a file:

```bash
* * * * * echo "Cron works" >> /tmp/cron.log
```

Check after a minute or two:

```bash
tail -f /tmp/cron.log
```

Remove the test job when you are done (`crontab -e`).

## Is cron running?

```bash
systemctl status cron
```

On WSL, systemd may not start cron automatically:

```bash
sudo service cron start
```

## Check the logs

Cron records every job it starts:

```bash
journalctl -u cron --since "10 min ago"
grep CRON /var/log/syslog
```

You will see a line each time a job is launched. This shows that the job
**started**, not that it **succeeded**.

## Common problems

Cron runs commands with almost nothing from your interactive shell:

| Problem | Why | Fix |
|---------|-----|-----|
| `command not found` | cron has a short `PATH` | use absolute paths, or set `PATH` at the top of the script |
| Script not found | the working directory is your home | use absolute paths |
| `%` breaks the command | `%` has a special meaning in a crontab | write `\%`, for example `date +\%F` |
| No output, no errors visible | cron does not show you the output | redirect it: `>> /tmp/job.log 2>&1` |
| Alias or function missing | `~/.bashrc` is not read | put the logic in the script |
| Permission denied | no execute bit | `chmod +x script.sh` |

A reliable pattern:

```bash
0 2 * * * /home/lahiru/backup.sh >> /var/log/backup.log 2>&1
```

Make sure the script also finishes with a proper exit code, so failures can be
detected.

## System-wide cron

```bash
/etc/crontab           # system crontab (has an extra "user" column)
/etc/cron.d/           # drop-in files for packages and services
/etc/cron.daily/       # scripts run once a day
```

## Cron and systemd timers

Many modern systems also use **systemd timers**, which are scheduled units with
better logging:

```bash
systemctl list-timers
```

Cron is simpler, and it is still everywhere, so you need to know both.

## Watch it with eBPF

A cron job is a process started by the `cron` daemon, so tools like
`execsnoop-bpfcc` show it as a normal `exec` with `cron` as its parent. You can
see exactly when and what it launches.

## Key takeaway

Cron is essential for automation and maintenance tasks. Always redirect its
output, use absolute paths, and check that it ran.

[Next lesson: User management →](../10-user_management/README.md)
