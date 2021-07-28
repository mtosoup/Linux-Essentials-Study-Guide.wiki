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
* Provides static info on processes.
*** Discreet w/out options and only gives processes connected to current shell**:
<pre>$ <strong>ps</strong>
  PID TTY          TIME CMD
 2318 pts/0    00:00:00 bash
 2443 pts/0    00:00:00 ps</pre>
* Info shown is process identifier(PID), terminal where process runs(TTY), CPU time taken(TIME), and command that began process(CMD).
* Combo with other switches, -**f displays connection between parent/child processes**:
<pre>$ <strong>ps -uf</strong>
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
carol       2318  0.0  0.1  21336  5140 pts/1    Ss   08:38   0:00 bash
carol       2492  0.0  0.0  38304  3332 pts/1    R+   08:51   0:00  \_ ps -uf
carol       1780  0.0  0.1  21440  5412 pts/0    Ss   08:28   0:00 bash
carol       2291  0.0  0.7 305352 28736 pts/0    Sl+  08:35   0:00  \_ emacs index.en.adoc -nw
(...)</pre>
* ps can **display percentage of memory used with -v switch**:
<pre>$ <strong>ps -v</strong>
  PID TTY      STAT   TIME  MAJFL   TRS   DRS   RSS %MEM COMMAND
 1163 tty2     Ssl+   0:00      1    67 201224 5576  0.1 /usr/lib/gdm3/gdm-x-session (...)
 (...)</pre>
***
## Process Info in the /proc Directory
* /proc has numbered subdirectory for all running processes(number is PID of process):
<pre>bob@debian:~# <strong>ls /proc</strong>
1    108  13   17   21   27   354  41   665  8    9
10   109  14   173  22   28   355  42   7    804  915
103  11   140  18   23   29   356  428  749  810  918
104  111  148  181  24   3    367  432  75   811
105  112  149  19   244  349  370  433  768  83
106  115  15   195  25   350  371  5    797  838
107  12   16   2    26   353  404  507  798  899
(...)</pre>
* **Info** about **process** **included** in **its directory**.
* List contents of first process(PID 1) shortened:
<pre># <strong>ls /proc/1/</strong>
attr        cmdline          environ  io        mem	      ns
autogroup   comm             exe      limits    mountinfo numa_maps
auxv        coredump_filter  fd       loginuid  mounts    oom_adj
...</pre>
* **Check process executable**:
<pre># <strong>cat /proc/1/cmdline; echo</strong>
/sbin/init</pre>
* Binary which began hierarchy of processes /sbin/init.
***
## System Load
* **Tries** to **cluster** **load of system **into **single numeric indicator**.
* Use **uptime** to see **current load**:
<pre>$ <strong>uptime</strong>
 22:12:54 up 13 days, 20:26,  1 user,  load average: 2.91, 1.59, 0.39</pre>
* Final three digits show load average for last mins,last five mins,last fifteen mins.
* Each numbers tells number of processes that were waiting for CPU resources or input/output operations to complete.
* Processes were ready to run if resources had been received.
***
## System Logging and Messaging
* **Kernel** and **processes** produce info. Majority sent to files called **logs**.
* W/out logging finding events on server would be difficult.
* Logs are determinant and telling for troubleshooting, security, and reliable data sources for comprehending system stats and predicting trends.
***
## Logging with syslog Daemon
* Traditionally messages managed by syslog, syslog-ng, or rsyslog.
* Logging daemon gathers messages from services and programs and keeps them in log files usually under /var/log.
* Some services have own logs(example:Apache HTTPD web server).
* Kernel uses in-memory ring buffer to store log messages.
### Log Files in /var/log
* **Names of logs are normally self-explanatory**:
* /var/log/auth.log-keeps info on authentication
* /var/log/kern.log-keeps kernel info
* /var/log/syslog-keeps system info
* /var/log/messages-keeps system and app data.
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