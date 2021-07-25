# [Choosing an OS](https://learning.lpi.org/en/learning-materials/010-160/4/4.1/4.1_01/)

## Intro
* Examine and have knowledge of operating systems before choosing one for a business or yourself.
***
## Operating System
* OS **lets apps run in** and **on top of it**.
* **Has drivers **to **access hardware**(disk/partitions, screens, keyboards, network cards, and more).
* **Linux-based** Operating Systems = **Enterprise and Consumer**
* **Unix**
* **macOS**
* **Windows-Based** Operating Systems = **Windows Server and Windows Desktop**
***
## Kernel and Distributions
* **Linux = kernel = core** of each Linux distribution.
* The Linux Foundation works on kernel.
* **Distribution** = **kernel + environment** that makes kernel **usable for interaction**.
* Distribution needs a minimum of command line shell(Bash) and basic commands to access and control system.
* See kernel version: **$ uname -r**
***
## Types of Distributions
* **Distributions categorized** in **three sets**:
1. **Enterprise Grade** = Red Hat Enterprise Linux, CentOS, SUSE Linux Enterprise Server, Debain GNU/Linux, Ubuntu LTS
2. **Consumer Grade** = Fedora, Ubuntu non-LTS, openSUSE
3. **Experimental/Hacker** = Arch, Gentoo, Kali
### Enterprise Grade 
1. Designed to be used in **large organizations** using enterprise hardware.
2.  Enterprise users **need stability** of their hardware and software.
3.  Distros usually have **older releases of kernel** and other software for reliability.
4.  **Frequently security fixes** are ported back to these stable versions.
5.  Distro could **lack support for newest** consumer **hardware** and supply **older software package** versions.
6.  Often choose **established hardware components** and build services on stable software.
### Consumer Grade
1.  Targeted toward **small business, home, or hobbyist**.
2.  Probably uses **latest hardware** found on consumer systems.
3.  Systems **require newest drivers** to best use the newest hardware.
4.  The **uncertainty of the new software/hardware** makes **large enterprises avoid** these distros.
5.  Newer kernel, latest drivers, and lastest hardware is **important** in **gaming market** of Linux.
### Experimental/Hacker 
1. Have **most updated versions** of software(**bugs/untested features**). 
2. Use **rolling release model**(updates any time) 
3. Meant for advanced users.
* Using **enterprise grade** hardware on **server or desktop** = use **enterprise grade** or **consumer grade Linux**.
* Using **consumer grade hardware** and want **latest hardware innovations** = Linux distro **match needs** of **hardware**.
* **Ubuntu** based on **Debian** = same packaging(**DPKG**). **Fedora** = **testing RHEL** potential features.
* People can create their own version on a Linux distro.
***
## Support Lifecycle
* **Enterprise Distros** have **longer support life**. **RHEL** has **10 years** support.
* Consumer offer support through forums. Software updates frequently available for 3 releases.
* Ubuntu LTS editions have 5 year support from original release.
***
## Linux as Desktop
* **Linux as desktop system** likely **more difficult** for **enterprise**. **Desktop support** is **commercial operating system offerings**.
* **Enterprise customers **makes **big investments in software solutions** tied to **specific desktop operating systems**.
* **Linux desktops** used in **large organizations** like Amazon**(Amazon Linux 2**).
* **Amazon Linux 2** used on AWS and **internally for servers and desktops**.
* Smaller business and home use can be great because of all the free and open source software.
* **Common desktop GNOME and KDE**.
***
## Linux on Servers
* **Common in enterprise**. Maintained by Linux engineers. 
* Client apps won't differ between Linux and other operating systems on the backend.
* **Virtualized and containerized apps** in local/remote clouds **probably use Linux** as **embedded system**. 
***
## Linux on Cloud
* Familiarize yourself with Linux by using one in public cloud. Create account with cloud provider to practice using various distros.
***
## Other Operating Systems
* Choices of operating systems not based on Linux kernel.
***
## Unix
* Unix preceded Linux and was sold with hardware. Still commercial Unixes(AIX and HP-UX).
* Family of **BSD operating systems** based on **Unix**.(FreeBSD, NetBSD, OpenBSD)
* Unix was the go to for enterprise but Linux is being employed by enterprises now.
* **Unix operating systems** = AIX, FreeBSD, NetBSD, OpenBSD, Irix, Solaris, HP-UX
***
## MacOS
* **Based on BSD Unix**, using Bash, easy to use if you're familiar with Unix or Linux.
* See reported operating system: **$ uname -s**
***
## Windows
* Most widely used among desktops and laptops.
* OS licenses include with hardware.
***
## Check for Understanding Questions
1. What is the common component of Linux distributions?
2. Which OS is in use for macOS?
3. What is the difference between a distro and Linux kernel?
4. Name a Linux desktop environment.
5. Which component allows hardware access in an OS?
***
## Exploring Exercises
1. Find kernel version of your Linux system using command line.
2. Find cloud providers. Choose one to see available operating system for deployment. 
***
## Check for Understanding Answers
1. What is the common component of Linux distributions? Linux Kernel
2. Which OS is in use for macOS? Darwin
3. What is the difference between a distro and Linux kernel? 
* Kernel part of distro. Distribution uses apps to surround kernel to make it useful.
4. Name a Linux desktop environment. Wayland
5. Which component allows hardware access in an OS? Drivers
***
## Exploring Answers
1. Find kernel version of your Linux system using command line.
<pre>$ <strong>uname -r</strong>
4.15.0-47-generic</pre>
2. Find cloud providers. Choose one to see available operating system for deployment.
* AWS has Debian, Red Hat, SUSE, or Ubuntu even Windows.