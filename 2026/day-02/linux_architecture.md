# Linux Architecture, Processes, and systemd

## The core components of Linux (kernel, user space, init/systemd)
Linux consists of ASK architecture.
### A- Application (Users are at the uppermost layer they interact with the kernel through shell)
### S- Shell (Shell is the mediator between the application and the kernel layer)
### K- Kernel (Kernel is the layer that interacts with the hardware based on the user's commands that comes through the shell layer)

### user space interacts with the kernel using system calls, shells (bash), package managers.
### kernel is responsible for process management, scheduling, networking.
### systemd is the system manager that handles parallel service setup, aggressive caching and event based tracking.
### init is the very first process that starts when the system boots.


## How processes are created and managed

## What systemd does and why it matters

## Explain process states (running, sleeping, zombie, etc.)
## List 5 commands you would use daily
