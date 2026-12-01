# System calls

### The Motivation

A system call (syscall) is the only way a program can ask the kernel to do
something. Every file read, network packet and new process goes through one.

- **SRE:** when a program hangs or fails with no useful log, `strace` shows
  exactly what it asked the kernel for, and which call failed (`ENOENT`,
  `EACCES`, a long wait).
- **Observability:** syscalls are the boundary between your application and
  the system. Latency spent in `read`, `write` or `connect` explains many slow
  requests.
- **eBPF:** syscalls are the most common place to attach eBPF programs
  (tracepoints and kprobes). Tools like `opensnoop`, `execsnoop` and security
  tools such as Falco are built on them.

---

## 1. User space and kernel space

```bash
┌───────────────────────────────┐
│ User space                    │
│   your program (node, nginx)  │
│        │  open(), read(), ... │
├────────┼──────────────────────┤  ← system call boundary
│ Kernel space                  │
│   file system, network,       │
│   memory, scheduler           │
├───────────────────────────────┤
│ Hardware                      │
└───────────────────────────────┘
```

- User programs cannot touch hardware or other processes' memory directly.
- The CPU switches to kernel mode for the syscall, the kernel does the work,
  then returns to user mode.

## 2. A syscall step by step

`cat file.txt` does roughly:

```bash
openat("file.txt")    -> returns file descriptor 3
read(3, buf, 4096)    -> data copied to the program
write(1, buf, n)      -> data sent to standard output
close(3)
```

Programs usually call a library function (like `printf` or `fopen` from
libc), and the library makes the syscall.

## 3. Common syscalls

| Area | Syscalls |
|------|----------|
| Files | `openat`, `read`, `write`, `close`, `stat` |
| Processes | `clone`, `execve`, `exit_group`, `wait4`, `kill` |
| Memory | `mmap`, `brk`, `munmap` |
| Network | `socket`, `bind`, `listen`, `accept`, `connect`, `sendto`, `recvfrom` |
| Time and waiting | `epoll_wait`, `nanosleep`, `futex` |

Link to earlier lessons: `fork` + `exec` is really `clone` + `execve`, and
`kill` from process management is the `kill` syscall.

## 4. Trace syscalls with strace

```bash
sudo apt install strace
strace ls
```

Each line is one syscall with its arguments and return value:

```text
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF...", 832) = 832
openat(AT_FDCWD, "/nonexistent", O_RDONLY) = -1 ENOENT (No such file or directory)
```

(Example output.) A return value of `-1` with an error name means the call
failed, which is often the reason a program breaks.

Useful options:

```bash
strace -e trace=openat ls              # only file opens
strace -e trace=network curl -s localhost > /dev/null   # only network calls
strace -c ls                           # summary: count and time per syscall
strace -T ls                           # time spent in each call
strace -f -o out.txt <command>         # follow child processes, save to file
sudo strace -p <PID>                   # attach to a running process
```

Try it on the Node app:

```bash
sudo strace -f -p <PID of node server.js> -e trace=network,epoll_wait
curl localhost:8000/server
```

You will see `accept4`, `read` and `write` for the request.

### Find a missing config file

```bash
strace -e trace=openat <program> 2>&1 | grep ENOENT
```

This shows which files the program looked for and did not find.

### Cost of strace

`strace` stops the process on every syscall, so it can slow a program a lot.
Use it for debugging, not on a busy production service. eBPF does the same job
with far less overhead, which is why it is the end goal of this lab.

## 5. File descriptors

Linux treats files, sockets and pipes alike. When a program opens one, the
kernel returns a small number called a **file descriptor (fd)**.

| fd | Name |
|----|------|
| 0 | stdin |
| 1 | stdout |
| 2 | stderr |
| 3, 4, ... | files, sockets, pipes opened by the program |

```bash
ls -l /proc/<PID>/fd           # all fds of a process
lsof -p <PID>                  # same, with more detail
lsof -i :8000                  # which process uses port 8000
ulimit -n                      # max open fds per process
```

This is also how `ss -tulnp` knows which process owns a socket.

Running out of file descriptors causes errors like `Too many open files`, a
classic outage. Check the count against the limit:

```bash
ls /proc/<PID>/fd | wc -l
grep 'open files' /proc/<PID>/limits
```

Redirection works at this level too: `command > out.txt` makes fd 1 point to
`out.txt`.

## 6. Connection to eBPF

Every syscall has a tracepoint in the kernel. eBPF can attach to it and run a
small program each time the call happens, without changing the application:

```bash
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
```

That one line prints every file opened on the system, with the process name.
The eBPF section covers it in detail.

## Try it

1. Run `strace -c ls` and note which syscalls are called most.
2. Run `strace -e trace=openat cat /etc/hostname` and find the file open.
3. Start `sleep 1000 &`, then run `ls -l /proc/$!/fd` and compare with
   `lsof -p $!`.

[Next lesson: CPU scheduling →](../4-scheduling/README.md)
