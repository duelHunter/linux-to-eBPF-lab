# Process management commands

Linux process management is the practice of creating, monitoring, controlling, and terminating processes running on a Linux operating system.

A process is an instance of a running program. Whenever you execute a command, start an application, or run a background service, the Linux kernel creates and manages a process to execute its instructions.

Understanding process management is essential for Linux system administration, DevOps, and Site Reliability Engineering (SRE). It helps engineers investigate high CPU usage, identify memory leaks, troubleshoot unresponsive applications, manage background services, and diagnose production incidents.

Run:

Tell Linux to pause the current process for 1000 seconds.

```bash
sleep 1000
```

In another terminal you can check

```bash
ps aux | grep sleep
```
![sleep_process](sleep_process.png)


You can find the PID:

```bash
pgrep sleep
```

## Process Lifecycle

Linux processes follow a lifecycle from creation to termination.

![Process Lifecycle](process-lifecycle.png)

1. ### Process Creation

Linux commonly creates new processes using the `fork()` system call.

The child process initially receives a copy of the parent's process context. The child can then use the `exec()` family of system calls to replace its program with another executable.

For example:

```bash
ls
```

Your shell creates a child process to execute the `ls` program. You can learn these deeply in system call section.

2. ### Process Execution

Once created, the process is scheduled by the Linux kernel.

The scheduler determines which process gets CPU time and when. Multiple processes may compete for CPU resources, so the scheduler distributes CPU time according to scheduling policies and priorities.

3. ### Process Termination

A process terminates when it completes execution or receives a signal requesting termination.

For example:

```bash
kill 1234
```

This sends the default `SIGTERM` signal to process ID 1234.

## Process state

Seen in the `STAT` column of `ps aux` / `top`:


| State | Meaning |
|--------|--------|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep, commonly waiting for I/O |
| T | Stopped or traced |
| Z | Zombie process |
| I | Idle kernel thread |

`sleep 1000` shows up as `S` since it is idle, waiting for its timer.

## Signal handling
Signals are software notifications sent to processes to communicate events or request specific actions.
They are commonly used to control processes, handle interruptions, and manage application shutdown.
- `kill` doesn't always kill — it just sends a signal (default is `SIGTERM`, 15).
- Common signals:
  - `SIGTERM (15)` - ask the process to terminate gracefully; can be caught/handled.
  - `SIGKILL (9)` - force-terminate immediately; cannot be caught, blocked, or ignored (kernel does it directly).
  - `SIGSTOP` / `SIGCONT` - pause and resume a process.
- Prefer `SIGTERM` first so the process can clean up (close files, save state); only use `-9` if it doesn't respond.

## How SIGTERM works?
Suppose an Express web server is running, 
  ```bash
  lahiru      2208  0.2  0.6 617536 55532 pts/0    Sl+  23:23   0:00 node server.js
  ```

You send a SIGTERM:

```bash
kill 2208
```

The OS sends:
  ```bash
  SIGTERM
    │
    ▼
  Express Server
  ```
When the kill command is run, you can observe the server exits **gracefully**.:
  ```bash
  lahiru@DuelHunter:/mnt/d/linux-to-eBPF-lab/server$ node server.js
  Server running on http://localhost:3000

  SIGTERM received!
  HTTP server closed.
  Cleanup complete.
  ```

When the server receives the signal, it can decide what to do before exiting.
For example, it can:

- Finish current requests
- Save data
- Close database connections
- Close log files
- Release resources
- Exit cleanly

[Next lesson: Networking commands →](../4-networking_commands/README.md)
