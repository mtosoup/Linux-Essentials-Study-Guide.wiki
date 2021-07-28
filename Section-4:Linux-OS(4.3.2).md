# [Data Storage](https://learning.lpi.org/en/learning-materials/010-160/4/4.3/4.3_02/

## Intro
* Commands executed as processes.
***
## Processes
* **Command issued** = **program runs** and **process created**.
* Processes have hierarchy.
* Kernel loads in memory and processes begin like a row of dominoes falling.
* Processes have **unique identifier (PID)** and **parent process identifier (PPID)**.
* **Identifiers**=**positive integers** **assigned** **sequentially**.
***
## Explore Processes Dynamically: top
* **Dynamic list of running process with top**:
<pre>$ <strong>top</strong>

top - 11:10:29 up  2:21,  1 user,  load average: 0,11, 0,20, 0,14
Tasks:  73 total,   1 running,  72 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0,0 us,  0,3 sy,  0,0 ni, 99,7 id,  0,0 wa,  0,0 hi,  0,0 si,  0,0 st
KiB Mem :  1020332 total,   909492 free,    38796 used,    72044 buff/cache
KiB Swap:  1046524 total,  1046524 free,        0 used.   873264 avail Mem

   PID USER      PR  NI    VIRT    RES    SHR S %CPU %MEM     TIME+ COMMAND
   436 carol     20   0   42696   3624   3060 R  0,7  0,4   0:00.30 top
     4 root      20   0       0      0      0 S  0,3  0,0   0:00.12 kworker/0:0
   399 root      20   0   95204   6748   5780 S  0,3  0,7   0:00.22 sshd
     1 root      20   0   56872   6596   5208 S  0,0  0,6   0:01.29 systemd
     2 root      20   0       0      0      0 S  0,0  0,0   0:00.00 kthreadd
     3 root      20   0       0      0      0 S  0,0  0,0   0:00.02 ksoftirqd/0
     5 root       0 -20       0      0      0 S  0,0  0,0   0:00.00 kworker/0:0H
     6 root      20   0       0      0      0 S  0,0  0,0   0:00.00 kworker/u2:0
     7 root      20   0       0      0      0 S  0,0  0,0   0:00.08 rcu_sched
     8 root      20   0       0      0      0 S  0,0  0,0   0:00.00 rcu_bh
     9 root      rt   0       0      0      0 S  0,0  0,0   0:00.00 migration/0
    10 root       0 -20       0      0      0 S  0,0  0,0   0:00.00 lru-add-drain
    (...)</pre>
* Provides info about memory and CPU consumption of system and every process.
* Output organized in descending order by percentage of CPU time of each .
* **Change default setting by using keys in top**:
* **M**-arrange by memory usage  **N**-arrange by process ID number 
* **T**-arrange by running time **P**-arrange by percentage of CPU usage
* **R**-switch between descending/ascending
* htop and atop other options for top
***
## Snapshot of Processes: ps
* 
***
## Process Info in the /proc Directory
* 
***
## System Load
* 
***
## System Logging and Messaging
* 
***
## Logging with syslog Daemon
* 
***
## Accessing Log Files
* 
***
## Kernel Ring Buffer
* 
***
## System Journal: systemd-journald
* 
***
## Check for Understanding Questions
1. 
3. 
4. 
5. 
6. 
***
## Exploring Exercises
1. 
2. 
3. 
***