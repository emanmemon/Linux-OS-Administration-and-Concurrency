# Linux-OS-Administration-and-Concurrency

![Linux](https://img.shields.io/badge/OS-Ubuntu%20Linux-E95420?style=flat&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Shell-Bash%20Scripting-4EAA25?style=flat&logo=gnu-bash&logoColor=white)
![C](https://img.shields.io/badge/Concurrency-C%20%7C%20Pthreads%20Mutex-00599C?style=flat&logo=c&logoColor=white)
![Status](https://img.shields.io/badge/Assignment-Completed%20(100%2F100)-brightgreen?style=flat)

A comprehensive **Operating Systems Lab (Assignment 2)** repository covering Linux system administration, user/group security, file permissions, process control, APT package management, Bash shell scripting, cron scheduling, disk/system monitoring, and a C `pthreads` critical-section mutex prototype.

---

## Student Information

| Field | Details |
| :--- | :--- |
| **Student Name** | Eman Habib |
| **Registration Number** | `242201039` |
| **Course** | Operating Systems (Lab) |
| **CLO / PLO Mapping** | `CLO-3 (PLO-03)` & `CLO-4 (PLO-05)` |

---

## Repository Structure

```text
├── README.md                                                  # Repository overview & documentation
├── Assignment2_OS_Lab_Complete_Eman_Habib_242201039.pdf       # Final compiled PDF report with screenshots
├── scripts/                                                   # Task 7 Bash automation scripts
│   ├── sys_info.sh
│   ├── marks_calc.sh
│   ├── even_odd.sh
│   ├── file_check.sh
│   └── mult_table.sh
└── src/                                                       # Task 10 C synchronization prototype
    ├── race_condition.c
    └── mutex_sync.c
```

---

## Tasks Summary

### Part 1: Linux Operating System Administration (`CLO-4 | PLO-05`)

| Task | Topic | Key Commands & Concepts Covered |
| :---: | :--- | :--- |
| **1** | **Linux Environment & Basic Commands** | Kernel vs. Distro, CLI, Root vs. Normal user, `pwd`, `ls -la`, `cd`, `mkdir`, `rmdir`, `whoami`, `uname -a`, `date` |
| **2** | **File & Directory Management** | Built `University/` hierarchy (`Students`, `Teachers`, `Courses`, `Examinations`), `touch`, `cat`, `echo`, `cp`, `mv`, `rm`, `find`, `grep`, `head`, `tail` |
| **3** | **User & Group Management** | Department groups (`Development`, `Testing`, `Administration`), `useradd`, `usermod`, `passwd`, account lock/unlock (`-L`/`-U`), `/etc/passwd`, `/etc/shadow`, `/etc/group` |
| **4** | **File Permissions & Ownership** | Symbolic vs. octal modes (`755`, `644`, `700`), `chmod`, `chown`, `chgrp`, `ls -l` |
| **5** | **Process Management** | Foreground vs. background jobs, `PID`/`PPID`, `ps -ef`, `ps aux`, `jobs`, `nice`, `renice`, `kill`, `killall` |
| **6** | **Package Management (APT)** | Repositories vs. package managers, `apt update`, `apt upgrade`, `apt install`, `apt remove`, `apt search`, `apt show` |
| **7** | **Bash Shell Scripting** | 5 automated scripts using variables, `read`, `if-else`, arithmetic `$((...))`, file test operators (`-e`, `-f`, `-d`, `-r`, `-w`), and `for` loops |
| **8** | **Scheduling & Automation** | 5-field `cron` syntax (`min hour dom mon dow`), `crontab -l`, `crontab -e`, automated daily backup scheduling |
| **9** | **System & Disk Monitoring** | `df -hT`, `du -sh`, `free -h`, `lscpu`, `lsblk`, `mount`, `umount`, `ext4` vs. `NTFS` |

---

### Part 2: Critical Section & Process Synchronization (`CLO-3 | PLO-03`)

* **Task 10 (`race_condition.c` vs. `mutex_sync.c`):**
  * Demonstrates a **race condition** where two POSIX threads (`pthreads`) concurrently increment a shared `account_balance` variable 1,000,000 times each without synchronization, causing lost updates (`Actual < 2000000`).
  * Resolves the critical section conflict using `pthread_mutex_lock()` and `pthread_mutex_unlock()`, guaranteeing mutual exclusion and the exact expected balance of `2000000`.

---

## Quick Start: Compile & Run Task 10

```bash
# 1. Unsynchronized version (demonstrates race condition)
gcc src/race_condition.c -o race_condition -lpthread
./race_condition

# 2. Synchronized version (protected with pthread_mutex_t)
gcc src/mutex_sync.c -o mutex_sync -lpthread
./mutex_sync
```

---

## Author
**Eman Habib** (`242201039`)
