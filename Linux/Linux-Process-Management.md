# Linux Process Management

## Introduction

A process is a program that is currently running in a Linux operating system. Linux provides different commands to monitor and manage running processes.

## 1. ps Command

The "ps" command displays information about currently running processes.

Command:

ps

Purpose: Displays processes running in the current terminal.

## 2. ps aux Command

The "ps aux" command displays detailed information about processes running on the system.

Command:

ps aux

### Important Columns

- USER: Owner of the process.
- PID: Process ID.
- %CPU: CPU usage.
- %MEM: Memory usage.
- STAT: Process status.
- COMMAND: Command being executed.

## 3. top Command

The "top" command displays real-time information about running processes, CPU usage and memory usage.

Command:

top

Press "q" to exit.

## 4. htop Command

The "htop" command provides an interactive and user-friendly view of running processes.

Command:

htop

Press "q" to exit.

## 5. pgrep Command

The "pgrep" command finds the Process ID (PID) using a process name.

Command:

pgrep zsh

## 6. pidof Command

The "pidof" command displays the PID of a running program when it can identify that program.

Command:

pidof zsh

## 7. pgrep -a Command

Displays the PID along with the matching command name or path.

Command:

pgrep -a zsh

## 8. ps -p Command

Displays information about a specific process using its PID.

Command:

ps -p 77340

## 9. Process Information Using ps -o

Displays selected process details such as PID, PPID, STAT and CMD.

Command:

ps -o pid,ppid,stat,cmd -p 77340

## Important Concepts

- Process: A program currently running.
- PID: Process Identification Number.
- PPID: Parent Process Identification Number.
- CPU: Central Processing Unit.
- RAM: Random Access Memory.
- TTY: Terminal associated with a process.

## Learning Outcome

Through this practical, I learned how to view, monitor and identify running processes in Linux using different process management commands.
