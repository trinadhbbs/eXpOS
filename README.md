# eXpOS — eXperimental Operating System

An operating system built entirely from scratch on **XSM (eXperimental String Machine)**, a simulated hardware platform with its own CPU, memory, disk, and I/O devices. The project implements core OS subsystems — process management, virtual memory, a file system, interrupt-driven I/O, and inter-process synchronization — all running on the simulated machine.

---

## Overview

eXpOS is a multiprogramming OS kernel that manages up to 16 concurrent processes on the XSM virtual machine. The kernel is written in **SPL (System Programmer's Language)** and user programs are written in **ExpL (Experimental Language)**, both of which compile down to XSM machine instructions.

The OS is developed incrementally across 18 stages, each introducing a new subsystem or feature, culminating in a fully functional kernel with a file system, process lifecycle management, and synchronization primitives.

---

## Features Implemented

### Process Management
- **Process Table (PCB)** with support for 16 processes, tracking PID, state, page table, stack pointers, and resource ownership
- **Process states**: CREATED, READY, RUNNING, TERMINATED, and multiple WAIT states (terminal, disk, semaphore, process, file)
- **Fork** system call — creates a child process that shares library, heap, and code pages with the parent (with reference counting) and gets independent stack pages
- **Exec** system call — replaces the current process image with a new program loaded from disk
- **Exit** with full cleanup — releases memory pages, frees resources, wakes waiting processes
- **Getpid, Getppid, Wait, Signal** for process identification and parent-child synchronization

### Scheduling
- **Round-Robin scheduler** implemented as a reusable kernel module (Module 5)
- **Timer interrupt handler** triggers context switching at regular intervals
- Full **context save/restore** — registers, stack pointer, page table base, kernel stack offset

### Virtual Memory
- **Paging** with per-process page tables (10-page logical address space per process)
- Logical address space divided into Library, Heap, Code, and Stack regions
- Hardware-assisted address translation via **PTBR/PTLR** registers
- **Demand paging** — heap and code pages allocated lazily on first access via the exception handler

### System Calls & Interrupts
- **15 software interrupt handlers** (INT 4–15) implementing system calls for process control, file operations, synchronization, and shutdown
- **3 hardware interrupt handlers** — Timer (scheduling), Disk (async I/O completion), Console (input ready)
- **Exception handler** for page faults (demand paging) and illegal operations
- Proper **user-to-kernel mode transition** with stack switching and manual address translation

### File System
- **Inode-based file system** with inode table, root file table, and disk free list
- **Create** and **Delete** with permission checks and inode locking
- **Open, Close, Read, Write** for file I/O with open file table and per-process resource tracking
- Disk data persisted across sessions via the **Shutdown** system call

### Synchronization
- **Semaphores** — SemLock/SemUnlock with blocking (WAIT_SEMAPHORE) and wakeup
- **Terminal and Disk mutual exclusion** — processes block and yield CPU when resources are busy
- **Inode locking** for safe concurrent file operations

### I/O Management
- **Interrupt-driven terminal I/O** — read triggers a hardware read, process blocks until console interrupt delivers input
- **Asynchronous disk I/O** — disk load/store starts DMA, process blocks until disk interrupt signals completion
- **Buffer cache** (4 buffers) for disk block caching

---

## Architecture

```
┌──────────────────────────────────────────────────┐
│           User Programs (ExpL)                    │
│     shell, fork-test, merge-sort, file-ops        │
├──────────────────────────────────────────────────┤
│           eXpOS Kernel (SPL)                      │
│  ┌────────────┬──────────────┬─────────────────┐ │
│  │ Boot       │ Interrupt    │ Kernel Modules   │ │
│  │ Module     │ Handlers     │                  │ │
│  │            │ (INT 4-15)   │ Mod 0: Resources │ │
│  │            │ Timer ISR    │ Mod 1: Process   │ │
│  │            │ Disk ISR     │ Mod 2: Memory    │ │
│  │            │ Console ISR  │ Mod 4: Device    │ │
│  │            │ Exception    │ Mod 5: Scheduler │ │
│  └────────────┴──────────────┴─────────────────┘ │
├──────────────────────────────────────────────────┤
│           XSM Hardware Simulator                  │
│  CPU: R0-R19, SP, BP, IP, PTBR, PTLR            │
│  Memory: 128 pages × 512 words                   │
│  Disk: 512 blocks × 512 words                    │
│  Devices: Timer, Console, Disk Controller         │
└──────────────────────────────────────────────────┘
```

---

## Project Structure

```
eXpOS/
├── spl/                    # SPL compiler (kernel language)
│   └── spl_progs/          # Kernel source code (organized by stage)
│       ├── stage6/          #   OS startup, first user program
│       ├── stage10/         #   Write system call
│       ├── stage14/         #   Scheduler module, Exit, Exec
│       ├── stage20/         #   Fork system call
│       ├── stage22/         #   Semaphores, file I/O
│       └── stage23/         #   File create/delete, shutdown (final stage)
├── expl/                   # ExpL compiler (user program language)
│   └── expl_progs/         # User programs
│       ├── stage17/shell.expl        # Command shell
│       ├── stage19/llist.expl        # Linked list with dynamic memory
│       ├── stage22/3con.expl         # Concurrent merge sort (fork + semaphores)
│       └── stage23/create.expl       # File creation test
├── xsm/                   # XSM hardware simulator
├── xfs-interface/          # Virtual disk management tool
├── Makefile                # Build all components
└── PROJECT_DETAILED_REPORT.md  # In-depth technical report
```

---

## Kernel Modules

| Module | Name | Responsibility |
|--------|------|---------------|
| Module 0 | Resource Manager | Acquire/release terminal, disk, semaphores, inode locks |
| Module 1 | Process Manager | PCB allocation, process exit, page table cleanup |
| Module 2 | Memory Manager | Physical page allocation/release, disk block management |
| Module 4 | Device Manager | Terminal read/write, disk load/store (all with blocking I/O) |
| Module 5 | Scheduler | Round-robin context switching between processes |

---

## How to Build and Run

```bash
# Build all components (SPL compiler, ExpL compiler, XSM simulator, XFS interface)
make

# Compile a kernel module (example: boot module)
cd spl
./spl spl_progs/stage23/boot.spl

# Compile a user program
cd expl
./expl expl_progs/stage17/shell.expl

# Load OS components onto virtual disk
cd xfs-interface
./xfs-interface
# Inside the interface:
#   load --os <startup.xsm>
#   load --init <init.xsm>
#   load --int=7 <int7.xsm>
#   load --exec <program.xsm>
#   exit

# Run the OS
cd xsm
./xsm
```

---

## Technologies

- **SPL** — System Programmer's Language (kernel development)
- **ExpL** — Experimental Language (user program development)
- **XSM** — eXperimental String Machine (hardware simulator, written in C)
- **XFS** — eXperimental File System (virtual disk format)
- **C** — Compilers and simulator implementation
- **Lex/Yacc** — Compiler construction (lexer and parser generation)

---

## References

- [eXpOS NITC Documentation](https://exposnitc.github.io/)
- [XSM Architecture Specification](https://exposnitc.github.io/expos-docs/arch-spec/)
- [SPL Language Specification](https://exposnitc.github.io/expos-docs/support-tools/spl/)
- [ExpL Language Specification](https://exposnitc.github.io/expos-docs/support-tools/expl/)
