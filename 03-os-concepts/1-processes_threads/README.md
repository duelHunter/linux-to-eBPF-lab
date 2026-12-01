# Learning Objectives

By the end of this lab, you should be able to answer:

- What is a process?
- What is a thread?
- Why do we need threads?
- How does Linux manage them?
- How can I inspect them?
- How do they relate to system calls and eBPF?


1. What is a process?

    Process is a program that is currently being executed by the OS.

2. What is Process lifecycle?

    Process does not simply start and stop. It has several steps during its lifecycle.

```bash
       New
        │
        ▼
      Ready
        │
        ▼
     Running
        │
        ├─────────────┐
        ▼             │
     Waiting          │
        │             │
        └──────► Ready│
                      │
                      ▼
                 Terminated
```

You can display the information about all running processes using,
```bash
    ps
```
Unlike `top`, `ps` takes a snapshot of the processes in the moment.

***
```bash
    ps aux
```
Shows all running processes on the system with detailed information.
This is one of the most commonly used commands by Linux administrators.

***
```bash
    pstree
```
This command displays running processes in a tree structure,showing parent-child relationships.
Instead of getting a list of processes, you can see which processes started others.

Example:
```bash
systemd
├── NetworkManager
├── sshd
│    └── bash
│         └── python
└── chrome
     ├── chrome
     ├── chrome
     └── chrome
```

Why is this useful?
Suppose you run: `python app.py`

The process hierarchy looks like:
```bash
Terminal
    │
    └── Python
```

You can identify:
- Parent process
- Child process
- Process hierarchy

***

```bash
    top
```
This shows all the running  processes in live and contineously updating view.
Unlike ps, top refreshes automatically every few seconds.

### Information at the Top

top also shows system-wide statistics, such as:
```bash
Tasks: 235 total
CPU: 18%
Memory: 42%
Swap: 0%
```

This tells you:

- Number of running tasks
- CPU usage
- Memory usage
- Swap usage
- System uptime
- Load average

Here are the useful keyboard shortcuts,

| Key | Action               |
| --- | -------------------- |
| `q` | Quit                 |
| `P` | Sort by CPU usage    |
| `M` | Sort by memory usage |
| `k` | Kill a process       |
| `h` | Help                 |


***

```bash
htop
```
htop is an improved, interactive version of top.

***

# Threads

3. What is a thread?

    A thread is a unit of execution inside a process. One process can have
    many threads. They all **share the same memory** (code, heap, open
    files), but each thread has its own stack and CPU registers.

```bash
Process (PID 2208)
├── shared: code, heap, open files
├── Thread 1  (own stack, own registers)
├── Thread 2  (own stack, own registers)
└── Thread 3  (own stack, own registers)
```

Why do we need threads?

- Do several things at once (serve many requests, read a file while updating
  the screen).
- Use several CPU cores for one program.
- Cheaper than processes: creating a thread and switching between threads is
  faster, and threads share data directly.

The cost is that shared memory needs **synchronization** (locks). Two threads
changing the same data without a lock cause race conditions.

4. Process vs thread

| | Process | Thread |
|---|---------|--------|
| Memory | own address space | shared with the other threads |
| Crash | usually affects only itself | can bring down the whole process |
| Creation cost | higher | lower |
| Communication | needs IPC (pipes, sockets) | shared memory |

### How Linux sees threads

In the kernel, a thread is just a **task** that shares memory with other
tasks. Processes and threads are both created with the `clone()` system call.
The only difference is which resources are shared.

| Name | Meaning |
|------|---------|
| PID (user view) | the id of the whole process, same for all its threads |
| TID | the id of one thread |
| TGID (kernel view) | thread group id, equals the PID of the main thread |

### Fork and exec

New processes are made in two steps:

```bash
bash (PID 100)
   │ fork()          copy of the parent: new PID 200, same program
   ▼
bash (PID 200)
   │ exec("ls")      replace the program inside the same PID
   ▼
ls   (PID 200)
   │ exit()
   ▼
bash (PID 100)       parent reads the exit status with wait()
```

- `fork()` creates a child that is a copy of the parent.
- `exec()` replaces the child's program with a new one. The PID does not
  change.
- `wait()` lets the parent collect the exit status. If the parent never does,
  the child stays a **zombie** (`Z` in `ps`, see process management).

Every command you type in a shell goes through this fork + exec.

### Inspect threads

```bash
ps -eLf | head                   # one line per thread (LWP = thread id, NLWP = count)
ps -T -p <PID>                   # threads of one process
top -H -p <PID>                  # live view per thread
ls /proc/<PID>/task              # one folder per thread
grep Threads /proc/<PID>/status  # number of threads
```

Try it with the Node app. It looks like one process, but it has several
threads (the main thread, V8 helper threads, the libuv thread pool).

```bash
node server.js &
grep Threads /proc/$!/status
```

## Why this matters

- **SRE:** a stuck process, a thread leak or a fork storm is a common cause of
  slow or crashing services. You need to tell which process, and which thread,
  is using the CPU.
- **Observability:** process count, thread count and process state are basic
  metrics. Exporters read the same `/proc` files.
- **eBPF:** events are tagged with `pid`, `tid` and the command name. Tools
  such as `execsnoop` trace every `exec`, and `clone`/`exit` events show how
  your system creates and ends processes.

[Next lesson: Memory management →](../2-memo_management/README.md)
