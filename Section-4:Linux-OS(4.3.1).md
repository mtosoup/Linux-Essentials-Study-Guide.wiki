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
* 
***
## Linux Kernel
* 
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