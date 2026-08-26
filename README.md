# Lottery Scheduler in xv6

This project implements a **lottery-based CPU scheduler** in the
[xv6](https://github.com/mit-pdos/xv6-public) operating system.

Instead of xv6's default round-robin scheduling, each process is assigned
a number of **tickets**. At every scheduling decision, a random ticket is
selected and the corresponding process is scheduled. Processes with more
tickets therefore receive a proportionally larger share of CPU time.

---

## Key Features

- Implemented **lottery scheduling** in `proc.c`
- Added **per-process ticket allocation**
- Added **LFSR-based pseudo-random number generation**
- Added `assign-tickets` system call to modify process tickets
- Added a system call to retrieve **process scheduling information**
- Added `ps` utility to display **PID, tickets, and scheduling ticks**
- Added **manual and automated scheduler testing**
- Added **scheduling-order tracing** for testing

---

## How Lottery Scheduling Works

The scheduler follows these steps:

1. Finds all processes in the `RUNNABLE` state.
2. Calculates the total number of tickets held by runnable processes.
3. Generates a pseudo-random winning ticket.
4. Traverses the runnable processes while maintaining a cumulative
   ticket count.
5. Selects the first process whose cumulative ticket count exceeds the
   winning ticket.
6. Performs a context switch to the selected process.

For example, if three runnable processes have:

| Process | Tickets | Scheduling Probability  |
|---------|---------|-------------------------|
| P1      | 10      | 16.7%                   |
| P2      | 20      | 33.3%                   |
| P3      | 30      | 50.0%                   |

Thus, over a sufficiently long execution, a process with more tickets
receives a proportionally larger share of CPU time.

---

## Code Files

1. **`assign-tickets.c`** — User program that allows users to change the number of tickets assigned to a process.

2. **`defs.h`** — Contains declarations for kernel functions.

3. **`param.h`** — Contains kernel-level configuration parameters.

4. **`proc.c`** — Contains process creation, termination, and the lottery scheduling implementation.

5. **`proc.h`** — Defines the CPU structure, process structure, and process states.

6. **`ps.c`** — User program that displays process information such as PID, tickets, and scheduling ticks.

7. **`rand.c`** — Implements the LFSR-based pseudo-random number generator used by the scheduler.

8. **`scheduler-test.c`** — Contains the manual and automatic tests used to evaluate the lottery scheduler.

9. **`sched_test_utils.c` / `sched_test_utils.h`** — Provides utility functions used by the scheduler testing framework.

10. **`sleep.c`** — User program that allows a process to sleep for a specified number of timer ticks.

11. **`syscall.c` / `syscall.h`** — Defines and dispatches system calls used by the scheduler-related functionality.

12. **`sysproc.c`** — Implements scheduler-related system calls, including ticket assignment and process information retrieval.

13. **`types.h`** — Defines data types and structures used by xv6 and the scheduler.

14. **`user.h`** — Contains user-level function and system call declarations.

15. **`usys.S`** — Assembly wrappers that provide the transition from user mode to kernel mode for system calls.

---

## Build and Run

The project uses the original **xv6 x86 (32-bit)** architecture and runs using **QEMU**.

### 1. Install Dependencies

On Ubuntu/WSL, install the required tools:

```bash
sudo apt update
sudo apt install gcc qemu-system-x86 git
```

Verify the installations:

```bash
gcc --version
qemu-system-i386 --version
git --version
```

### 2. Copy Scheduler Files

From the project root, run:

```bash
./copy_files.sh
```

This copies the modified and newly added scheduler files into the `xv6/` directory.

### 3. Build xv6

Move into the xv6 directory:

```bash
cd xv6
```

Build the operating system:

```bash
make
```

### 4. Run xv6

Run xv6 in the current terminal using QEMU:

```bash
make qemu-nox
```

Alternatively, run QEMU in a separate window:

```bash
make qemu
```

Once xv6 boots, the xv6 shell will be available.

To exit QEMU:

```text
Ctrl-A, then X
```

### 5. Clean Build Files

To remove generated build files:

```bash
make clean
```

---

## Testing

The project supports both **manual** and **automatic** testing modes to evaluate the behaviour of the lottery scheduler.

### Enable Scheduler Testing

Build xv6 with the scheduler testing flag enabled:

```bash
make qemu-nox TEST_FLAG=SCHED_TEST
```

This enables additional scheduler testing and scheduling-order tracing.

### Manual Testing

Inside the xv6 shell, run:

```text
scheduler-test
```

The program takes the following inputs:

1. Sleep duration in timer ticks.
2. Tickets assigned to the parent process.
3. Tickets assigned to the child processes.

The test then creates the required processes, assigns tickets, allows them to run, and compares their scheduling ticks before and after execution.

### Automatic Testing

Inside the xv6 shell, run:

```text
scheduler-test auto
```

The automatic test creates processes, assigns predefined ticket values, runs them for a specified duration, and reports their scheduling statistics.

The automatic test configuration can be modified using the `AUTO-TEST` macros in `scheduler-test.c`.

### Test Cases

The test program contains six process-creation patterns:

1. **Test Case 1:** Parent directly forks multiple child processes.
2. **Test Case 2:** Parent forks two processes which create the remaining processes.
3. **Test Case 3:** Parent forks three processes which create the remaining processes.
4. **Test Case 4:** Nested process creation in a single chain.
5. **Test Case 5:** Multiple processes create nested child processes.
6. **Test Case 6:** Hybrid process tree combining nested and multiple child creation.

The process structures for the test cases are shown below.

![Testcase 1, 2, 3](./diagram1.png)

![Testcase 4, 5, 6](./diagram2.png)

### Scheduling Order

The scheduling order can be printed by enabling the `PRINT_SCHED_ORDER` macro in `scheduler-test.c`.

The output shows the sequence of process IDs and the number of consecutive ticks for which each process was scheduled.

### Results

The tests demonstrate that:

- Processes with **more tickets receive more CPU time on average**.
- The scheduling order is random, while higher-ticket processes have a higher probability of being selected.
- Results may vary slightly between runs due to the random nature of the scheduler.
- Longer test durations generally produce results closer to the expected ticket proportions.

Test screenshots are available in the [`test_screenshots`](./test_screenshots/) directory.

---

## Understanding the Results

The lottery scheduler provides CPU time to processes in proportion to their ticket allocation.

For example, if three runnable processes have:

| Process | Tickets | Expected CPU Share |
|---------|---------|--------------------|
| P1      | 10      | 16.7%              |
| P2      | 20      | 33.3%              |
| P3      | 30      | 50.0%              |

The total number of tickets is:

```text
10 + 20 + 30 = 60
```

Therefore, the expected CPU shares are:

```text
P1 → 10/60 = 16.7%
P2 → 20/60 = 33.3%
P3 → 30/60 = 50.0%
```

These are **long-term probabilities**, so individual runs may differ because the scheduler uses pseudo-random selection.

---

## Supporting Information

### Timer Ticks

The global `ticks` variable is incremented at every timer interrupt and is used to measure how much CPU time a process receives.

The timer interrupt is approximately **10 ms**, although the exact interval depends on the CPU and timer configuration.

The timer configuration can be adjusted through the APIC timer settings in `lapic.c`.

### Process Information

The project tracks:

- **PID** — Process ID
- **Tickets** — Number of tickets assigned to the process
- **Ticks** — Number of timer ticks for which the process was scheduled

Process information can be displayed inside xv6 using:

```text
ps
```

---

## Important Notes

### Increasing the Number of Child Processes

To create more child processes during testing, increase:

```c
MAX_CHILD_PROCESS
```

in `scheduler-test.c`.

### `too many arguments` Error

If the xv6 shell reports:

```text
too many arguments
```

increase the value of:

```c
MAXARGS
```

in `sh.c`.

### Pipe Creation Errors

Test cases involving nested processes (Test Cases 4–6) create multiple pipes.

If pipe creation fails, increase:

```c
NOFILE
```

in `param.h`.

### Test Duration

When testing a large number of processes, use a sufficiently large number of sleep ticks. With very short runs, the observed CPU shares may differ noticeably from the expected ticket proportions due to randomness.

---

## License

This project is based on **xv6**, developed by MIT.

The original xv6 source code is distributed under the license included in the [`xv6/LICENSE`](./xv6/LICENSE) file.
