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
* **Be root(if you lack read permission) and use pager(less) when viewing log files**:
<pre># <strong>less /var/log/messages</strong>
Jun  4 18:22:48 debian liblogging-stdlog:  [origin software="rsyslogd" swVersion="8.24.0" x-pid="285" x-info="http://www.rsyslog.com"] rsyslogd was HUPed
Jun 29 16:57:10 debian kernel: [    0.000000] Linux version 4.9.0-8-amd64 (debian-kernel@lists.debian.org) (gcc version 6.3.0 20170516 (Debian 6.3.0-18+deb9u1) ) #1 SMP Debian 4.9.130-2 (2018-10-27)
Jun 29 16:57:10 debian kernel: [    0.000000] Command line: BOOT_IMAGE=/boot/vmlinuz-4.9.0-8-amd64 root=/dev/sda1 ro quiet</pre>
* **Use tail with -f switch to read most recent file messages and dynamically display new lines as they are added**:
<pre># <strong>tail -f /var/log/messages</strong>
Jul  9 18:39:37 debian kernel: [    2.350572] RAPL PMU: hw unit of domain psys 2^-0 Joules
Jul  9 18:39:37 debian kernel: [    2.512802] input: VirtualBox USB Tablet as /devices/pci0000:00/0000:00:06.0/usb1/1-1/1-1:1.0/0003:80EE:0021.0001/input/input7
Jul  9 18:39:37 debian kernel: [    2.513861] Adding 1046524k swap on /dev/sda5.  Priority:-1 extents:1 across:1046524k FS
Jul  9 18:39:37 debian kernel: [    2.519301] hid-generic 0003:80EE:0021.0001: input,hidraw0: USB HID v1.10 Mouse [VirtualBox USB Tablet] on usb-0000:00:06.0-1/input0
Jul  9 18:39:37 debian kernel: [    2.623947] snd_intel8x0 0000:00:05.0: white list rate for 1028:0177 is 48000
Jul  9 18:39:37 debian kernel: [    2.914805] IPv6: ADDRCONF(NETDEV_UP): enp0s3: link is not ready
Jul  9 18:39:39 debian kernel: [    4.937283] e1000: enp0s3 NIC Link is Up 1000 Mbps Full Duplex, Flow Control: RX
Jul  9 18:39:39 debian kernel: [    4.938493] IPv6: ADDRCONF(NETDEV_CHANGE): enp0s3: link becomes ready
Jul  9 18:39:40 debian kernel: [    5.315603] random: crng init done
Jul  9 18:39:40 debian kernel: [    5.315608] random: 7 urandom warning(s) missed due to ratelimiting</pre>
* Find output in format below:
  * Timestamp
  * Hostname of message source
  * Name of program/service that made message
  * PID of program that made message
  * Description of action that happened.
* **Log files** normally written in **plain text**. **Few** have **binary data**.
* **/var/log/wtmp**-keeps **successful login data**.
* * Use file command to gain insight on /var/log/wtmp:
<pre>$ <strong>file /var/log/wtmp</strong>
/var/log/wtmp: dBase III DBT, version number 0, next free block index 8</pre>
* Files read with special commands. **last** used to interpret data in /var/log/wtmp:
<pre>$ <strong>last</strong>
carol    tty2         :0               Thu May 30 10:53   still logged in
reboot   system boot  4.9.0-9-amd64    Thu May 30 10:52   still running
carol    tty2         :0               Thu May 30 10:47 - crash  (00:05)
reboot   system boot  4.9.0-9-amd64    Thu May 30 09:11   still running
carol    tty2         :0               Tue May 28 08:28 - 14:11  (05:42)
reboot   system boot  4.9.0-9-amd64    Tue May 28 08:27 - 14:11  (05:43)
carol    tty2         :0               Mon May 27 19:40 - 19:52  (00:11)
reboot   system boot  4.9.0-9-amd64    Mon May 27 19:38 - 19:52  (00:13)
carol    tty2         :0               Mon May 27 19:35 - down   (00:03)
reboot   system boot  4.9.0-9-amd64    Mon May 27 19:34 - 19:38  (00:04)</pre>
### Log Rotation
* logrotate utility applies log rotation or cycling.
* Implies actions like moving files to new name, archiving/compressing them, emailing them to system administration, and deleting old ones.
* Naming conventions vary. **Including suffix with integer is common**:
<pre># <strong>ls /var/log/apache2/</strong>
access.log  error.log  error.log.1  error.log.2.gz  other_vhosts_access.log</pre>
* error.log.2.gz already compressed with gunzip(.gz suffix).
***
## Kernel Ring Buffer
* Fixed-sized data structure records kernel boot messages and live kernel messages.
* **Buffer logs** every kernel message created on boot when **syslog not available**.
* **dmesg** command **prints** kernel ring buffer(was also stored in /var/log/dmesg).
* dmesg typically used with grep or pager like less. **Look for boot messages**:
<pre>$ <strong>dmesg | grep boot</strong>
[    0.000000] Command line: BOOT_IMAGE=/boot/vmlinuz-4.9.0-9-amd64 root=UUID=5216e1e4-ae0e-441f-b8f5-8061c0034c74 ro quiet
[    0.000000] smpboot: Allowing 1 CPUs, 0 hotplug CPUs
[    0.000000] Kernel command line: BOOT_IMAGE=/boot/vmlinuz-4.9.0-9-amd64 root=UUID=5216e1e4-ae0e-441f-b8f5-8061c0034c74 ro quiet
[    0.144986] AppArmor: AppArmor disabled by boot time parameter
(...)</pre>
***
## System Journal: systemd-journald
* systemmd replaced SysV Init in majority of Linux distributions.
* journal daemon has become standard logging component, replacing syslog in most cases.
* **Data** kept in **binary form**.
* **journalctl** utility in **needed** to **read logs**.
* **journald** is **syslog compatible** and able to integrate with syslog.
* journalctl reads and queries systemd's journal database.
* **journalctl w/out options prints complete journal**:
<pre># <strong>journalctl</strong>
-- Logs begin at Tue 2019-06-04 17:49:40 CEST, end at Tue 2019-06-04 18:13:10 CEST. --
jun 04 17:49:40 debian systemd-journald[339]: Runtime journal (/run/log/journal/) is 8.0M, max 159.6M, 151.6M free.
jun 04 17:49:40 debian kernel: microcode: microcode updated early to revision 0xcc, date = 2019-04-01
Jun 04 17:49:40 debian kernel: Linux version 4.9.0-8-amd64 (debian-kernel@lists.debian.org) (gcc version 6.3.0 20170516 (Debian 6.3.0-18+deb9u1) )
Jun 04 17:49:40 debian kernel: Command line: BOOT_IMAGE=/boot/vmlinuz-4.9.0-8-amd64 root=/dev/sda1 ro quiet
(...)</pre>
* **Adding -k or --dmesg switches is equal to using dmesg**:
<pre># <strong>journalctl -k</strong>
[    0.000000] Linux version 4.9.0-9-amd64 (debian-kernel@lists.debian.org) (gcc version 6.3.0 20170516 (Debian 6.3.0-18+deb9u1) ) #1 SMP Debian 4.9.168-1+deb9u2 (2019-05-13)
[    0.000000] Command line: BOOT_IMAGE=/boot/vmlinuz-4.9.0-9-amd64 root=UUID=5216e1e4-ae0e-441f-b8f5-8061c0034c74 ro quiet
(...)</pre>
* **Options for journalctl below**:
* **-b, --boot** display boot info
* **-u** display messages on specified unit. Unit defined as resource handled by systemd. journalctl -u apache2.service applied to read messages related to apache2 web server.
* **-f** displays most recent messages and prints new entries as they're added to journal- like tail -f.
***
## Check for Understanding Questions
1. Look at top listings to answer questions:
<pre>bob@debian:~$ <strong>top</strong>

top - 13:39:16 up 31 min,  1 user,  load average: 0.12, 0.15, 0.10
Tasks:  73 total,   2 running,  71 sleeping,   0 stopped,   0 zombie
%Cpu(s):  1.1 us,  0.4 sy,  0.0 ni, 98.6 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :  1020332 total,   698700 free,   170664 used,   150968 buff/cache
KiB Swap:  1046524 total,  1046524 free,        0 used.   710956 avail Mem

  PID USER      PR  NI    VIRT    RES    SHR S %CPU %MEM     TIME+ COMMAND
  605 nobody    20   0 1137620 132424  34256 S  6.3 13.0   1:47.24 ntopng
  444 www-data  20   0  364780   4132   2572 S  0.3  0.4   0:00.44 apache2
  734 root      20   0   95212   7004   6036 S  0.3  0.7   0:00.36 sshd
  887 bob       20   0   46608   3680   3104 R  0.3  0.4   0:00.03 top
    1 root      20   0   56988   6688   5240 S  0.0  0.7   0:00.42 systemd
    2 root      20   0       0      0      0 S  0.0  0.0   0:00.00 kthreadd
    3 root      20   0       0      0      0 S  0.0  0.0   0:00.09 ksoftirqd/0
    4 root      20   0       0      0      0 S  0.0  0.0   0:00.87 kworker/0:0
(...)</pre>
* Name processes started by user bob.
* To look for data about top command which virtual directory of /proc should you visit?
* What was the first process? How do you know?
* Tell if the info is found in Summary or Task area of top output.
* Memory-      Swap-        PID-       CPU time-            Commands-
2. Name command for reading binary files below:
* /var/log/wtmp-
* /var/log/btmp
* /run/log/journal/2a7d9730cd3142f4b15e20d6be631836/system.journal- 
3. Which commands in combo with grep would you use to get info below on Linux system?
* Last system reboot(wtmp)-
* Hard disk installed(kern.log)-
* Last login(auth.log)-
4. List two commands to show kernel ring buffer.
5. Tell where log messages below belong:
* Jul 10 13:37:39 debian dbus[303]: [system] Successfully activated service 'org.freedesktop.nm_dispatcher'
* Jul 10 11:23:58 debian kernel: [ 1.923349] usbhid: USB HID core driver
* Jul 10 14:02:53 debian sudo: pam_unix(sudo:session): session opened for user root by bob(uid=0)
* Jul 10 11:23:58 debian NetworkManager[322]: <info> [1562750638.8672] NetworkManager (version 1.6.2) is starting…​
6. Use journalctl to query info about units below:
* ssh
* networking
* rsyslog
* cron
***
## Exploring Exercises
1. Think about top output from previous questions to answer questions below:
* List two steps to kill apache web server.
* Show info about physical memory and swap using progress bars.
* Order processes by memory usuage:
* Save configurations to be default on next use of top:
* Which file keeps configuration settings for top? Where does it reside? What way can you see if settings exist?
2. Look at exec command in Bash. Start a Bash session, find Bash process with ps, run exec /bin/sh, and look for process with same PID again.
3. Use steps to investigate kernel events and udev's dynamic management of devices:
* Hotplug USB into computer. Run dmesg and read last lines. List most recent line.
* Run ls /dev/sd* and confirm USB drive is listed. What's the output?
* Remove USB and run dmesg once more. What is the most recent line?
* Type ls /dev/sd* and run again. Confirm device isn't listed. What's the output?
***
## Check for Understanding Answers
1. Look at top listings to answer questions:
<pre>bob@debian:~$ <strong>top</strong>

top - 13:39:16 up 31 min,  1 user,  load average: 0.12, 0.15, 0.10
Tasks:  73 total,   2 running,  71 sleeping,   0 stopped,   0 zombie
%Cpu(s):  1.1 us,  0.4 sy,  0.0 ni, 98.6 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :  1020332 total,   698700 free,   170664 used,   150968 buff/cache
KiB Swap:  1046524 total,  1046524 free,        0 used.   710956 avail Mem

  PID USER      PR  NI    VIRT    RES    SHR S %CPU %MEM     TIME+ COMMAND
  605 nobody    20   0 1137620 132424  34256 S  6.3 13.0   1:47.24 ntopng
  444 www-data  20   0  364780   4132   2572 S  0.3  0.4   0:00.44 apache2
  734 root      20   0   95212   7004   6036 S  0.3  0.7   0:00.36 sshd
  887 bob       20   0   46608   3680   3104 R  0.3  0.4   0:00.03 top
    1 root      20   0   56988   6688   5240 S  0.0  0.7   0:00.42 systemd
    2 root      20   0       0      0      0 S  0.0  0.0   0:00.00 kthreadd
    3 root      20   0       0      0      0 S  0.0  0.0   0:00.09 ksoftirqd/0
    4 root      20   0       0      0      0 S  0.0  0.0   0:00.87 kworker/0:0
(...)</pre>
* Name processes started by user bob.  top
* To look for data about top command which virtual directory of /proc should you visit?  /proc/887
* What was the first process? How do you know?  systemd  has PID #1
* Tell if the info is found in Summary or Task area of top output.
* Memory- Summary,Task     Swap- Summary       PID- Task      CPU time- Summary,Task       Commands- Task
2. Name command for reading binary files below:
* /var/log/wtmp- last
* /var/log/btmp- lastb
* /run/log/journal/2a7d9730cd3142f4b15e20d6be631836/system.journal- journalctl
3. Which commands in **combo with grep** would you use to get info below on Linux system?
* **Last system reboot(wtmp)- last**
*** Hard disk installed(kern.log)- less /var/log/kern.log**
* **Last login(auth.log)- less /var/log/auth.log**
4. List two commands to s**how kernel ring buffer**.  **dmesg  journalctl -k (journalctl --dmesg)**
5. Tell where log messages below belong:
* Jul 10 13:37:39 debian dbus[303]: [system] Successfully activated service 'org.freedesktop.nm_dispatcher'
* /var/log/syslog
* Jul 10 11:23:58 debian kernel: [ 1.923349] usbhid: USB HID core driver
* /var/log/kern.log  /var/log/messages
* Jul 10 14:02:53 debian sudo: pam_unix(sudo:session): session opened for user root by bob(uid=0)
* /var/log/auth.log
* Jul 10 11:23:58 debian NetworkManager[322]: <info> [1562750638.8672] NetworkManager (version 1.6.2) is starting…​
* /var/log/message
6. Use **journalctl to query info** about units below:
* ssh- journalctl -u ssh.services
* networking- journalctl -u networking.services
* rsyslog- journalctl -u rsyslog.services
* cron- journalctl -u cron.services
***
## Exploring Answers
1. Think about top output from previous questions to answer questions below:
* List two steps to kill apache web server.  Push k  and give kill value
* Show info about physical memory and swap using progress bars.  Push m one or two times
* Order processes by memory usuage: M
* Save configurations to be default on next use of top: W
* Which file keeps configuration settings for top? Where does it reside? What way can you see if settings exist?
* ~/.config/props/toprc is found in user's home directory as hidden file. Use ls -a to check. Create file using kbd:[Shift+W] while in top.
2. Look at exec command in Bash. Start a Bash session, find Bash process with ps, run exec /bin/sh, and look for process with same PID again.
* Another command takes place of process with exec. Bash process replaced by /bin/sh below:
<pre>$ <strong>echo $$</strong>
19877
$ <strong>ps auxf | grep 19877 | head -1</strong>
carol  19877  0.0  0.0   7448  3984 pts/25   Ss   21:17   0:00  \_ bash
$ <strong>exec /bin/sh</strong>
sh-5.0$ <strong>ps auxf | grep 19877 | head -1</strong>
carol  19877  0.0  0.0   7448  3896 pts/25   Ss   21:17   0:00  \_ /bin/sh</pre>
3. Use steps to investigate kernel events and udev's dynamic management of devices:
* Hotplug USB into computer. Run dmesg and read last lines. List most recent line.
* Result looks like [ 1967.700468] sd 6:0:0:0: [sdb] Attached SCSI removable disk.
* Run ls /dev/sd* and confirm USB drive is listed. What's the output?
* Result looks like /dev/sda /dev/sda1 /dev/sdb  /dev/sdb1 /dev/sdb2. In sample case USB(/dev/sdb) and partitions(/dev/sdb1 /dev/sdb2).
* Remove USB and run dmesg once more. What is the most recent line?
* Result looks like [ 2458.881695] usb 1-9: USB disconnect, device number 6.
* Type ls /dev/sd* and run again. Confirm device isn't listed. What's the output?
* Sample case /dev/sda /dev/sda1