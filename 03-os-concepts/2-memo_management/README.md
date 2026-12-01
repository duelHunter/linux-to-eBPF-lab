# Memory management

### The Motivation

Memory problems are among the most common causes of production incidents:
slow servers, swapping, and processes killed by the kernel.

- **SRE:** you need to answer "is this machine out of memory, or does it only
  look full?" and "which process is using it?".
- **Observability:** memory is the saturation signal for many services.
  Metrics such as `node_memory_MemAvailable_bytes` and
  `process_resident_memory_bytes` come from the files in this lesson.
- **eBPF:** tools can trace page faults, allocations (`memleak`) and the OOM
  killer, which are invisible in normal application logs.

---

## 1. Physical and virtual memory

A process does not see RAM directly. The kernel gives each process its own
**virtual address space**, and the CPU (the MMU) translates virtual addresses
to physical RAM.

```bash
Process A: address 0x1000 ──┐
                            ├──► page tables ──► RAM
Process B: address 0x1000 ──┘    (one set per process, different frames)
```

Why virtual memory?

- **Isolation:** one process cannot read another process's memory.
- **Simplicity:** every program sees its own continuous address space.
- **Flexibility:** pages can be loaded only when used, shared between
  processes, or moved to disk (swap).

Memory is handled in fixed-size blocks called **pages** (usually 4 KB).

```bash
getconf PAGESIZE
```

## 2. What a process address space looks like

```bash
high addresses
┌──────────────┐
│ stack        │  local variables, grows down
│      ↓       │
│              │
│      ↑       │
│ heap         │  malloc(), grows up
│ data / bss   │  global variables
│ code (text)  │  the program instructions
└──────────────┘
low addresses
```

See the real mapping of a running process:

```bash
cat /proc/<PID>/maps
```

Each line is a region: address range, permissions (`r-xp` = read, execute,
private), and what backs it (a file, `[heap]`, `[stack]`).

## 3. Look at the system memory

```bash
free -h
```

```text
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       1.2Gi       5.9Gi        10Mi       0.6Gi       6.2Gi
Swap:          2.0Gi          0B       2.0Gi
```

(Example values. Yours will differ.)

| Column | Meaning |
|--------|---------|
| total | installed RAM |
| used | memory used by programs |
| free | completely unused memory |
| buff/cache | memory used for the file cache, can be reclaimed |
| available | **memory that programs can still get**, the number to watch |

A small `free` value is not a problem by itself. Linux uses spare RAM as a
file cache and gives it back when programs need it. Look at **available**.

```bash
cat /proc/meminfo              # the raw source of free
vmstat 1 5                     # memory, swap and CPU every second, 5 times
```

In `vmstat`, `si` and `so` are swap in and swap out. If they stay above zero
for long, the machine is short of memory.

## 4. Memory of one process

```bash
ps -o pid,vsz,rss,cmd -p <PID>
grep -E 'VmSize|VmRSS' /proc/<PID>/status
```

| Field | Meaning |
|-------|---------|
| VSZ / VmSize | virtual memory the process has reserved |
| RSS / VmRSS | memory actually in RAM right now |

VSZ is often much larger than RSS, because reserved memory is not used until
it is touched. For "how much RAM does it use", look at **RSS**.

## 5. Page faults

A page fault happens when a process touches a page that is not mapped yet.

| Type | Meaning | Cost |
|------|---------|------|
| Minor | the page is already in RAM, only the mapping is missing | small |
| Major | the page must be read from disk | slow |

```bash
ps -o pid,min_flt,maj_flt,cmd -p <PID>
/usr/bin/time -v ls 2>&1 | grep -i fault
```

Many major faults mean the system is reading from disk instead of RAM, which
shows up as latency.

## 6. Swap

Swap is disk space used as an extension of RAM. The kernel moves rarely used
pages there to free RAM.

```bash
swapon --show
cat /proc/sys/vm/swappiness
```

Swap keeps the system alive, but a disk is far slower than RAM. Constant
swapping ("thrashing") makes everything slow.

## 7. The OOM killer

When RAM and swap are used up and nothing can be reclaimed, the kernel kills a
process to survive. This is the **Out Of Memory (OOM) killer**.

```bash
dmesg -T | grep -i -E 'out of memory|killed process'
journalctl -k | grep -i oom
cat /proc/<PID>/oom_score      # higher = more likely to be killed
```

The kill is a `SIGKILL`, so the process cannot clean up (see signals in
process management). In containers the same happens when a process goes over
its cgroup memory limit, so a container can be killed while the host still has
free memory.

## Try it

Watch memory while a program holds about 500 MB (needs `python3`):

```bash
# terminal 1
watch -n1 free -h

# terminal 2: allocate about 500 MB and hold it for 30 seconds
python3 -c "x = bytearray(500*1024*1024); import time; time.sleep(30)"
```

`used` should go up by about 500 MB and `available` go down, then return when
the program ends.

[Next lesson: System calls →](../3-system_calls/README.md)
