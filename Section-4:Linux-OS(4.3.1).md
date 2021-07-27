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
## Kernel Storage
* 
***
## /proc Directory
* 
***
## /proc/sys Directory
* 
***
## Hardware Devices
* 
***
## /dev Directory
* 
***
## /sys Directory
* 
***
## Memory/Memory Types
* 
***
## Check for Understanding Questions
1. 
1. 
1. 
1. 
***
## Exploring Exercises
1. 
1. 
***