# [Data Storage](https://learning.lpi.org/en/learning-materials/010-160/4/4.3/4.3_01/)

## Intro
* Everything is a file in Linux.
* Directory structure top level is root(/).
* Root is file collection of data.
***
## Programs and Configuration
* **Programs** = **executable files**.  **Configuration files** = normally **text documents** managing **program operations**.
* **Executable files** are **binary** or **text**. **Executable text files** = **scripts**.  
* Configuration data is stored in text files.
***
## Binary File Storage
* **Programs distributed** in **three-tier structure**:
1. **First** tier is **/**. Contains necessary programs in * single-user mode.
2. **Second** tier is **/usr**. Includes majority of **multi-user programs**.
3. **Third **tier is **/usr/local**. * Software storage * compiled locally.
* **Locations for programs**:
* **/sbin** necessary **binaries** for **system administration** (parted or ip)
* **/bin** **necessary binaries** for **everyone**  (ls, mv, mkdir)
* **/usr/sbin** **keeps binaries** for **system administration**  (deluser, groupadd)
* **/usr/bin** has **most executable files accessible** to **all users**  (free, pstree, sudo, man)
* **/usr/local/sbin** has **locally installed programs** for **system administration** **not handled by package manager**
* **/usr/local/bin** has **locally installed programs** for **regular user** **not handled by package manager **
* **/bin and /sbin** are being **substituted** with **symbolic links** to **/usr/bin** or **/usr/sbin**
* **Regular users** can have **programs in** **/home/$USER/bin** or **/home/$USER/.local/bin**
* **Find program locations with which**:
<pre>$ <strong>which git</strong>
/usr/bin/git</pre>
***
## Configuration File Storage
### /etc Directory
* **Early Unix** had **folder** for **every data type**. (/bin = binaries, /boot = kernel(s)
* **/etc**(et cetera) * developed to * keep files, mainly configuration, **not belonging** to **other categories**. 
* /etc now main folder for configuration files.
* **Various patterns for configuration files names**:
1. **ad hoc extension or no extension**:
   * **group**-system group database
   * **hostname**-host computer name
   * **hosts**-list of IP addresses and hostname translations
   * **passwd**-system user database(seven fields divided with : giving info on user
   * **profile**-configuration file for Bash system-wide 
   * **shadow**-encrypted file user passwords.
2. **Initialization files ending in rc**:
   * **bash.bashrc**-.bashrc file for interactive shell system-wide
   * **nanorc**-sample file for GNU nano
3. **Ending in .conf**:
   * **resolv.conf**-configuration file for resolver(gives access to DNS)
   * **sysctl.conf**-configuration file sets system variables for kernel
4. **Directories with .d suffix**:
   * Unique .conf evolved to .d directory to build modular/robust configurations. Example: logrotate.conf and logrotate.d directories.
   * Web server package with logrotate configuration placed in logrotate.d directory.
   * File updated by webserver package w/out intefering with logrotate configuration.
   * Packages add specific tasks placing files in /etc/cron.d instead of changing /etc/crontab.
   * Debian uses this for apt tool. Has /etc/apt/sources.lst and **/etc/apt/sources.list.d directory**:
<pre>$ <strong>ls /etc/apt/sources</strong>*
/etc/apt/sources.list
/etc/apt/sources.list.d:</pre>
### Config Files in HOME (.)
* Programs keep configuration/setting hidden from user by default. Hidden files begin with a dot.
* Dotfiles can be **Bash scripts for customizing user's shell session and sourced on user login**:
  1. .bash_history-keeps command line history
  2. .bash_logout- has commands to execute when exiting login shell
  3. .bashrc-Bash's initialization script for non-login shells
  4. .profile-Bash's initialization script for login shells
* Some **configuration files are sourced after their programs start**. (.gitconfig, .emacs.d, .ssh, etc)
***
## Linux Kernel
* **Kernel** has to be **loaded into protected area of memory** before processes can run.
* Next PID 1(**systemd** now) **starts chain of processes**.   /sbin/init used before systemd. You can /sbin/init linked to /lib/systemd/systemd.
* After processes are active, the **kernel allocates resources** to them(keyboard,mouse,disk,memory,network interfaces,etc).
***
## Kernel Storage /boot
* Kernel lives in /boot with other boot files. 
* Most files have kernel version number components in names(kernel version, major revision, minor revision/patch number).
* **/boot directory has following file types, with names related to kernel version**:
* config-4.9.0-9-amd64-config settings for kernel like options and modules compiled with kernel
* initrd.img-4.9.0-9-amd-intial RAM disk image helps startup process by loading temporary root filesystem in memory
* System-map-4.9.0-9-amd64-has memory address locations for kernel symbol names. File's contents change on kernel rebuild as memory locations could be different. Kernel uses file to find memory address locations for certain kernel symbol or vice-versa.
* vmlinuz-4.9.0-9-amd64-kernel proper in self-extracting,space-saving, compressed format(z=compressed, vm=virtual memory).
* grub-config directory for grub2 bootloader
***
## /proc Directory
* **Virtual or pseudo filesystem**=contents **not written** to disk but **loaded in memory**.
* Dynamically populated on each computer boot up and reflects current state of system.
* Has info about running processes, kernel config, and system hardware
* **/proc/cpuinfo-keeps info on system's CPU**:
<pre>$ <strong>cat /proc/cpuinfo</strong>
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 158
model name	: Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz
stepping	: 10
cpu MHz		: 3696.000
cache size	: 12288 KB
(...)</pre>
* **/proc/cmdline-keeps strings passed to kernel on boot**:
<pre>$ <strong>cat /proc/cmdline</strong>
BOOT_IMAGE=/boot/vmlinuz-4.9.0-9-amd64 root=UUID=5216e1e4-ae0e-441f-b8f5-8061c0034c74 ro quiet</pre>
* **/proc/modules-displays modules list loaded into kernel**:
<pre>$ <strong>cat /proc/modules</strong>
nls_utf8 16384 1 - Live 0xffffffffc0644000
isofs 40960 1 - Live 0xffffffffc0635000
udf 90112 0 - Live 0xffffffffc061e000
crc_itu_t 16384 1 udf, Live 0xffffffffc04be000
fuse 98304 3 - Live 0xffffffffc0605000
vboxsf 45056 0 - Live 0xffffffffc05f9000 (O)
joydev 20480 0 - Live 0xffffffffc056e000
vboxguest 327680 5 vboxsf, Live 0xffffffffc05a8000 (O)
hid_generic 16384 0 - Live 0xffffffffc0569000
(...)</pre>
***
## /proc/sys Directory
* **Contains kernel config settings in files classified in categories by subdirectory**:
<pre>$ <strong>ls /proc/sys</strong>
abi  debug  dev  fs  kernel  net  user  vm</pre>
* Majority of files are similar to a switch with two possible values: 0 or 1 (on or off).
* Example: **/proc/sys/net/ipv4/ip_forward-values enable/disable machine to act as router(able to foward packets)**:
<pre>$ <strong>cat /proc/sys/net/ipv4/ip_forward</strong>
0</pre>
* **Execptions: /proc/sys/kernel/pid_max-maximum PID allowed**:
<pre>$ <strong>cat /proc/sys/kernel/pid_max</strong>
32768</pre>
***
## Hardware Devices
* Device information and kernel's configuration settings all stored in special files inside virtual directories.
***
## /dev Directory
* Device directory has device files(or nodes) for connected hardware devices. 
* Files used as interface for devices and processes using them.
* **Files fall into two categories**:
1. **Block devices**-data read/written in blocks which can be addressed individually.(Hard disk(/dev/sda), USB flash drives, CDs, DVDS,etc.)
2. **Character devices**-data read/written sequentially one character at a time. (Keyboards, text console(/dev/console), serial ports(/dev/ttyS0),etc)
* Use **ls -l** to tell difference between device files. **Checking for hard disk and partitions**:
<pre># <strong>ls -l /dev/sd</strong>*
brw-rw---- 1 root disk 8, 0 may 25 17:02 /dev/sda
brw-rw---- 1 root disk 8, 1 may 25 17:02 /dev/sda1
brw-rw---- 1 root disk 8, 2 may 25 17:02 /dev/sda2
(...)</pre>
* **Serial terminals (TeleTYpewriter)**:
<pre># <strong>ls -l /dev/tty</strong>*
crw-rw-rw- 1 root tty     5,  0 may 25 17:26 /dev/tty
crw--w---- 1 root tty     4,  0 may 25 17:26 /dev/tty0
crw--w---- 1 root tty     4,  1 may 25 17:26 /dev/tty1
(...)</pre>
* First character is b for block and c for character.
* **/dev has special files for various programming purposes**:
* **/dev/zero**-gives all null characters requested
* **/dev/null(bit bucket)**-gets rid of all info sent to it.
* **/dev/urandom**-creates pseudo-random numbers
***
## /sys Directory
* sys filesystem (sysfs) mounted on /sys. Introduced with kernel 2.6 and improved /proc/sys.
* Directory for kernel with info about hardware devices.
* Directory's data is organized in categories.
* **Check MAC address of network card (enp0s3)**:
<pre>$ <strong>cat /sys/class/net/enp0s3/address</strong>
08:00:27:02:b2:74</pre>
***
## Memory/Memory Types
1. On Linux systems, two main memory types:
* **Physical Memory(RAM)**-chips made of integrated circuits with millions of transistors and capacitors. 
* Circuits form memory cells(building blocks of computer memory).
* Every cell includes a hexadecimal code(memory address) in order to be referenced.
2.** Swap(swap space)**-part of virtual memory on hard disk used when no more RAM available. 
* Concept of virtual memory that's an abstraction of total amount of usable, addressing memory(RAM and disk space) seen by apps.
* **free parses /roc/meminfo and shows amount of free/used memory in system**:
<pre>$ <strong>free</strong>
              total        used        free      shared  buff/cache   available
Mem:        4050960     1474960     1482260       96900     1093740     2246372
Swap:       4192252           0     4192252</pre>
* **total**=total amount physical and swap installed
* **used**=amount of physical and swap currently in use
* **free**=amount of physical and swap not in use
* **shared**=amount of physical memory used(mainly tmpfs)
* **buff/cache**=amount of physical memory in use by kernel buffers and page cache and slabs
* **available**=estimate of physical memory available for new processes
* free displays **values in kibibytes** but * allows for various switches to show results in **different measurement units**. **Options below**:
* -b=bytes -m=mebibytes -g=gibibytes -h=Human-readable
* **-h always easy to read**:
<pre>$ <strong>free -h</strong>
              total        used        free      shared  buff/cache   available
Mem:           3,9G        1,4G        1,5G         75M        1,0G        2,2G
Swap:          4,0G          0B        4,0G</pre>

***
## Check for Understanding Questions
1. Find out location of programs with which command:
* Program               which command                     Path to Executable(output)                  Root privileges?
* swapon
* kill
* cut
* usermod
* cron
* ps
2. Are the files found in /etc or ~?
* .bashrc-    bash.bashrc-     passwd-     .profile-    resolv.conf-     sysctl.conf-
3. Give meaning of number elements for kernel file vmlinuz-4.15.0-50-generic in /boot:
* 4-          15-             0-               50-
4. Name command to list all hard drives and partitions in /dev. 
***
## Exploring Exercises
1. Device files for hard drives named based on controllers used. /dev/sd* for SCSI(Small Computer System Integration)/SATA
* How was IDE(Integrated Drive Electronics) drive represented?
* How is modern NVMe(Non-Volatile Memory Express) drive represented?
2. Match field in output of free with key from /proc/meminfo:
* total-            free-              shared-                 buff/cache-             available-       
***
## Check for Understanding Answers
1. Find out location of programs with which command:
* Program               which command                     Path to Executable(output)                 Root privileges?
* swapon              which swapon                          /sbin/swapon                             Yes
* kill                which kill                           /bin/kill                                 No
* cut                 which cut                           /usr/bin/cut                               No
* usermod             which usermod                       /usr/sbin/usermod                          Yes
* cron                which cron                         /usr/sbin/cron                              Yes
* ps                  which ps                           /bin/ps                                     No
2. Are the files found in /etc or ~?
* .bashrc- ~   bash.bashrc- /etc     passwd- /etc     .profile- ~    resolv.conf- /etc     sysctl.conf- /etc
3. Give meaning of number elements for kernel file vmlinuz-4.15.0-50-generic in /boot:
* 4-Kernel version          15-Major revesion             0-Minor revision               50-Patch number
4. Name command to list all hard drives and partitions in /dev.  ls /dev/sd*
***
## Exploring Answers
1. Device files for hard drives named based on controllers used. /dev/sd* for SCSI(Small Computer System Integration)/SATA
* How was IDE(Integrated Drive Electronics) drive represented? /dev/hd*
* How is modern NVMe(Non-Volatile Memory Express) drive represented? /dev/nvme*
2. Match field in output of free with key from /proc/meminfo:
* total-MemTotal / SwapTotal   free-MemFree / SwapFree     shared-Shmem   buff/cache-Buffers, Cached and SReclaimable    available-MemAvailable    