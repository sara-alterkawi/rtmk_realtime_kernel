# RTMK – real-time microkernel in C

A small real-time kernel for the Arduino Due (SAM3X8E, ARM Cortex-M3), written in C.
Built in a group of two in the course *Computer Systems Engineering II* at Halmstad University.

## What it does

- **Scheduling by deadline.** Every task has a deadline. The ready list is sorted so the task with the earliest deadline runs first. An idle task runs when there is nothing else to do.
- **Task administration.** `init_kernel`, `create_task`, `run` and `terminate`. Each task has a control block (TCB) with its own stack, saved registers and deadline.
- **Communication between tasks.** Mailboxes with first-in-first-out messages, in blocking versions (`send_wait`, `receive_wait`) and non-blocking versions (`send_no_wait`, `receive_no_wait`).
- **Timing.** `wait`, `set_ticks`, `ticks`, `deadline` and `set_deadline`. A tick interrupt wakes tasks whose waiting time or deadline has passed.

The kernel uses three linked lists: ready, waiting and timer.

## Files

| File | Content |
|---|---|
| `kernel_functions.c` / `.h` | lists, task creation, start and termination |
| `mailbox_functins.c` | mailboxes and messages |
| `timing_functions.c` | waiting, deadlines and the tick handler |
| `context_switching_functions_march_2019.s` | context switch in assembly (provided by the course) |
| `main.c`, `SaRa_test.c` | test tasks for the kernel |
| [`RTMK_GR16.pdf`](Project_SaRa/RTMK_GR16.pdf) | project report with flow charts |

The code is in [`Project_SaRa/RTMK_GR16`](Project_SaRa/RTMK_GR16).

## Build and run

Open `RTMK_GR16.eww` in IAR Embedded Workbench for ARM, build, and download to an Arduino Due with a J-Link debugger.

## Tests

The test tasks call the kernel functions with known values and set a flag when the result is the expected one. They cover the mailboxes (empty mailbox, sending, reading in order) and `wait`, including a wait that passes the deadline. The report describes them in section 4.
