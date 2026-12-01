# CPU scheduling

### The Motivation

There are usually more runnable tasks than CPU cores. The **scheduler** is the
part of the kernel that decides which task runs on which core, and for how
long.

- **SRE:** "the server is slow" is often CPU saturation. You need to tell the
  difference between busy CPUs, a long run queue, and processes that are
  waiting on I/O.
- **Observability:** load average, CPU utilization, run queue length and
  context switches are standard metrics. Latency can grow even when CPU % looks
  fine, because tasks wait in a queue before they run.
- **eBPF:** scheduler events (`sched_switch`, `sched_wakeup`) can be traced to
  measure run queue latency and find who is hogging the CPU. `runqlat` is a
  tool for exactly this.

---

## 1. Why a scheduler?

```bash
4 cores, 200 tasks
   │
   ▼
Scheduler: pick the next task for each core, switch often
```

Tasks are switched so quickly that everything looks like it runs at the same
time.

## 2. Task states

You saw these in process management and the process lifecycle:

```bash
Running / Runnable (R)  ── on a CPU, or waiting in the run queue for one
Sleeping (S, D)         ── waiting for I/O, a timer, a lock
```

Only **runnable** tasks compete for the CPU. Each core has its own **run
queue** of tasks that are ready.

## 3. Context switch

When the scheduler moves a core from one task to another, the kernel saves the
state of the old task (registers, stack pointer) and restores the new one.

| Type | Why it happens |
|------|----------------|
| Voluntary | the task waits on something (I/O, sleep, lock) and gives up the CPU |
| Involuntary | the task used its time slice, or a higher-priority task became ready |

```bash
grep ctxt_switches /proc/<PID>/status
vmstat 1 5                    # 'cs' column = context switches per second
pidstat -w 1 5                # per process (sudo apt install sysstat)
```

Context switches cost time. A very high rate, or many involuntary switches,
means too many tasks are competing for the CPU.

## 4. How Linux schedules (normal tasks)

Linux uses a "fair" scheduler for normal processes. The idea: give every task
a fair share of CPU time, and favour tasks that have run less so far.

- Older kernels use **CFS** (Completely Fair Scheduler).
- Kernel 6.6 and newer use **EEVDF**, a refinement of the same fair-share idea
  that also takes latency into account.

You do not need the internal details yet. What matters is what you can
observe and tune.

Other policies exist for special cases:

| Policy | Use |
|--------|-----|
| Normal (`SCHED_OTHER`) | default for almost everything |
| Real-time (`SCHED_FIFO`, `SCHED_RR`) | time-critical tasks, run before normal ones |
| `SCHED_BATCH`, `SCHED_IDLE` | background work |

```bash
chrt -p <PID>                 # show the policy of a process
```

## 5. Priority and nice

Normal tasks have a **nice** value from -20 (highest priority) to 19 (lowest).
The default is 0. A "nicer" process gives CPU away to others.

```bash
nice -n 10 sleep 1000 &       # start with lower priority
ps -o pid,ni,cmd -p $!        # NI column = nice value
renice -n 5 -p <PID>          # change it while running
```

Lowering nice (below 0) needs `sudo`. The `NI` and `PR` columns are also
visible in `top` and `htop`.

## 6. Load average

```bash
uptime
cat /proc/loadavg
```

```text
 10:42:01 up 3 days,  load average: 0.52, 0.80, 1.10
```

The three numbers are the average over the last 1, 5 and 15 minutes. On Linux
it counts tasks that are **running, waiting to run, or in uninterruptible
sleep (`D`)**.

How to read it: compare with the number of cores.

```bash
nproc                         # number of CPU cores
```

| Load vs cores | Meaning |
|---------------|---------|
| well below the cores | idle capacity |
| about equal | fully used |
| well above | tasks are queueing, or many are stuck in `D` state |

Look at the three values together: `5.0, 2.0, 1.0` means load is rising,
`1.0, 2.0, 5.0` means it is falling.

## 7. CPU usage breakdown

```bash
vmstat 1 5
top
```

| Field | Meaning |
|-------|---------|
| `us` | time running user code |
| `sy` | time in the kernel (syscalls, interrupts) |
| `id` | idle |
| `wa` | idle while waiting for disk I/O |
| `st` | stolen by the hypervisor (virtual machines) |

In `vmstat`, `r` is the number of runnable tasks and `b` is the number blocked
on I/O. If `r` is often higher than the core count, the CPU is saturated.

Example readings:

- High `us`: the application is computing a lot.
- High `sy`: too many syscalls or context switches.
- High `wa`: the disk is the bottleneck, not the CPU.
- High `st`: the VM is competing with others on the host.

## 8. Scheduling and containers

Containers share the same kernel scheduler. **cgroups** limit their CPU:

```bash
docker run --cpus=0.5 nginx
```

If a container uses its whole quota, the kernel pauses it until the next
period (**throttling**), even when the host is idle. This is a common cause of
mysterious latency in containers, and a metric worth watching.

## Try it

Create CPU load, then watch the scheduler react:

```bash
# terminal 1: start one busy loop per core
for i in $(seq $(nproc)); do (while :; do :; done) & done

# terminal 2
uptime
vmstat 1 5
top
```

You should see `us` near 100% and the load average climb toward the core
count. Then lower the priority of one loop and watch its `%CPU` drop:

```bash
renice -n 19 -p <PID of one loop>
```

Stop the loops when done:

```bash
kill $(jobs -p)
```

(Run `kill` in the same terminal that started them.)

## Why this matters, in short

- Load average and run queue are among the first numbers an SRE checks.
- High CPU % and high latency are not the same problem. Waiting in the run
  queue adds latency without using CPU.
- eBPF can measure that waiting time directly, which no `top` view shows.

[Next module: Networking →](../../04-networking/1-tcp_ip_model/README.md)
