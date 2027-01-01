# Linux Architecture, Processes, and systemd

## The core components of Linux (kernel, user space, init/systemd)
Linux consists of ASK architecture.
### A- Application (Users are at the uppermost layer they interact with the kernel through shell)
### S- Shell (Shell is the mediator between the application and the kernel layer)
### K- Kernel (Kernel is the layer that interacts with the hardware based on the user's commands that comes through the shell layer)

 user space interacts with the kernel using system calls, shells (bash), package managers.
 
 kernel is responsible for process management, scheduling, networking.
 
 systemd is the system manager that handles parallel service setup, aggressive caching and event based tracking.
 
 init is the very first process that starts when the system boots.


## How processes are created and managed
A process is a running program with its own PID.
A process is created in two steps.
Step1: the parent creates a copy of its own using fork().
Step2: the child is the cloned process with its own PID, then the child replaces its copied program with the new one that it needs to run using exec() system call.

#### The processes are managed through kernel. A process goes through several states in its lifetime.
created - the process is launched.
ready - the process is waiting for its turn in cpu.
running - the process is actively being executed.
waiting/ sleeping - the process is waiting for an input or resource.
zombie - the process is done, but its parent has not read its exit status, so basically its dead but still occupies an entry in the table.
stopped - the process is stopped by the user.
orphan - the process whose parent is dead but its still running.
terminated - the process that is completely finished.

## What systemd does and why it matters
#### systemd is the first process that starts when we boot the system. It is a service manager that manages the services, boots the system, runs parallel services, collects the logs, restarts failed services and limits resources too.

## Explain process states (running, sleeping, zombie, etc.)
#### A process goes through several states in its lifetime.
created - the process is launched.
ready - the process is waiting for its turn in cpu.
running - the process is actively being executed.
waiting/ sleeping - the process is waiting for an input or resource.
zombie - the process is done, but its parent has not read its exit status, so basically its dead but still occupies an entry in the table.
stopped - the process is stopped by the user.
orphan - the process whose parent is dead but its still running.
terminated - the process that is completely finished.

## List 5 commands you would use daily
1. mkdir - to make directory
2. cp/mv - to copy or move the files
3. ping - to ping the server
4. ps aux/top - to check the active processes
5. ls - to list all files

