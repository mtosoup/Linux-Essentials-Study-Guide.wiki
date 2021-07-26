# [Computer Hardware](https://learning.lpi.org/en/learning-materials/010-160/4/4.2/4.2_01/)

## Intro
* Software needs hardware to process.
* Users are focused on performance, capacity, and other factors related to system hardware.
***
## Power Supplies
* **Active components** in **computer** **need electricity**.
* System **hardware** needs **certain voltages** with **tight tolerances**.
* **Power sources** are **standardize** **by power supplies**.
* **Standard voltage requirements** = hardware **components** created for **worldwide use** in systems. 
* **Desktop power supplies** get **electricity** from **wall outlets**.
* **Server power supplies** usually more **critical** = option to **connect to various sources** to maintain operation.
* **Too much heat** = **slow** or **failing** system **components**.
* **Systems** tend to **include** a **fan** for cooling.
* **Some components**, like **processors**, need **more than fans** to keep cool.
* These **components** use **heat sinks** to **dissipate the heat**. **Heat sinks** have **own fan**.
***
## Motherboard
* **Uses standardized connectors** and **form factors** for **hardware interconnections**.
* **Gives aid** to **configuration** and **electric** **needs of connectors**.
* **Enormous amount** of **motherboard configurations** which **support various processors** and **memory systems**.
* Have **distinct combos** of **standardized connectors** and **adjust** to the **different packaging sizes** that contains them.
* **Administrators** view **motherboard configuration** to **identify** certain **devices**.
* **Motherboard specific hardware** has to be **configured** and **initialized** for **system operation**.
* Use **programming stored** in **firmware** for motherboard specific hardware.
* Original form of **firmware** was known as **BIOS**(Basic Input/Output System).
* **BIOS** was **responsible for identifying, loading, transferring operation** **to** an **OS**. 
* **Now firmware**** supports large disks, diagnostics, GUI's, networking**, and **capabilities independent** of **any loaded OS**.
* **Intel** standardized **advance firmware** with **EFI**(Extensible Firmware Interface).
* **Intel** contributed **EFI** to **standards organization** forming **UEFI**(Unified Extensible Firmware Interface).
* Majority of motherboards now use UEFI.
* **Virtualization extensions** of modern CPUs is an **often changed** **firmware setting**.
***
## Memory
* Holds data and program code of running apps.
* **System memory** **referred** to **as RAM**(Random Access Memory).
* DIMM, SIMM, DDR are terms associated with system memory.
* Memory is **most often packaged** on **circuit board modules** **plugged in motherboard**.
* Memory modules are 2 GB to 64 GB. **4 GB** is likely **minimum **system memory for **general purpose apps**.
* **16 GB** enough for **workstations** but limits running gaming, video, or high-end audio apps.
* **128 GB** to **256 GB** for **servers**.
* User don't usually need to be concern with how system memory works in Linux.
* Linux deals with the allocation of system memory for an app.
* If app needs more than available memory, Linux moves **idle apps** in memory into **swap space**.
* Idle apps move from disk swap spaces to memory when they have to run.
* Systems **w/out** dedicated **video hardware** use part of **memory(about 1 GB)** for **video display storage**.
* Dedicated video hardware has memory separate from system memory.
* **Getting info about system memory with command line**:
<pre>$ <strong>free -m</strong>
              total        used        free      shared  buff/cache   available
Mem:            748          37          51          14         660         645
Swap:            99           0          99</pre>
* First line is total memory available, memory being used, and memory that is free.
* Second line is info on swap space.
* shared and buff/cache is used for other system functions. available = use for application if needed.
***
## Processors
* **CPU = processor**  All processors are not CPUs.
* General purpose computer has CPU which processes binary commands specified by software.
* **Modern computers** frequently have other **task specific processors**.
* **Graphical Processing Unit(GPU)** is most recognizable.
* Intel/AMD create processors supporting same instructions but have vendor specific packaging, performance, and power consumption.
* Software distros use designations to point out minimum set of instructions necessary to operate:
1. i386-references 32-bit instruction set(Intel 80386)
2 x86-references 32-bit instruction sets with 80386 successors(80486, 80586, Pentium)
3. x64/x86-64-references processors supporting 32-bit/64-bit instructions of x86 family
4. AMD-reference to x86 support of AMD processors
5. AMD64-reference to x64 support of AMD processor
1. ARM-references Reduced Instruction Set Computer(RISC) CPU not base on x86 instruction set. Frequently used by embedded, mobile, table, and battery operated devices. Version of Linux for ARM used by Raspberry Pi.
* File **/proc/cpuinfo** has **info** on **system's processor**. Use **lscpu** command to get a **basic result**. Output of Raspberry Pi B+ below:
<pre>$ <strong>lscpu</strong>
Architecture:          armv7l
Byte Order:            Little Endian
CPU(s):                4
On-line CPU(s) list:   0-3
Thread(s) per core:    1
Core(s) per socket:    4
Socket(s):             1
Model:                 4
Model name:            ARMv7 Processor rev 4 (v7l)
CPU max MHz:           1400.0000
CPU min MHz:           600.0000
BogoMIPS:              38.40
Flags:                 half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 lpae evtstrm crc32</pre>
* Factors associated with CPUs and processors that should be considered for specific operational environments:
### Bit size
* For CPUs this relates to native size of data manipulated and amount of memory accessible.
* Modern system are 32-bit or 64-bit. 
* Apps needing more than 4 GB = run of 64-bit system. Apps needing 4 GB or less = run on 32-bit system.
* 32-bit apps usually run on 64-bit systems. 64-bit apps can't run on 32-bit.
### Clock Speed
*  Expressed in megahertz(MHz) or gigahertz(GHz). Speed processor processes instructions.
* Active multi-tasking user hardly has CPU active 2 or 3 percent of the time.
* Encryption or video rendering can impact throughput an wait time on CPU speed.
### Cache
* CPU-speed cache memory provides a high-speed buffer between CPUs and system memory.
* Cache separated into many layers(L1, L2, L3, L4).
* More cache is normally better.
### Cores
* Core is individual CPU.
* Hyper-Threading Technology(HTT) lets a physical CPU simultaneously process multiple instructions = virtually multiple CPUs.
* Multiple physical cores are packaged as single physical processor chip.
* Some motherboards support multiple chips.
* More cores does not always equate to better system throughput.
* More cores are good for video frame rendering, web page rending, or multi-user virtual machine environments.
## Storage
* Way to keep programs and data.
* Hard Disk Drives(HDDs)/Sold State Drives(SSDs) are most common storage devices for servers and desktops.
* USB memory sticks and optical devices are normally secondary devices.
* **HDDs have magnetic media** for storage and kept in a sealed package for protection.
*** SSD is like a USB memory stick** with more capacity. Store info in microchips. No moving parts.
* HDD capacity predicated on scaling physical components. SDD capacity related to microchip numbers.
* **SDD is 3 to 10 times more expensive** but access speed is commonly 3 to 5 times faster than HDD.
* HDD must wait for location on disk to rotate to know location to read/write, SDD is random access.
* **SDD consume less power** and more reliable because of no moving parts.
* Large storage capacity is not always better. Failed storage device = no access to info on device.
* **Latency more essential than capacity** for apps reading/writing large amounts of data.
* ** SCSI(Small Computer System Interface)** or **SATA(Serial AT Attachment)** are used for **connecting** with **storage devices**.
* Interfaces supported by connector on motherboard.
* Initial load is from storage device connected to motherboard. Firmware determines order for access.
* **RAID(Redundant Array of Independent Disks)** are storage systems **applied to avoid loss** of info.
* RAID array has several physical devices with duplicate copies of info.
* Different physical RAID configurations are 0, 1, 5, 6, and 10.
* Each configuration has different storage size, performance characteristics, and ways to store redundant data or checksums for recovery.
* **Data** is **read/write** in **blocks of bytes** by storage devices. Use **lsblk** to **list block devices** available.
* Raspberry Pi using SD card as storage below:
<pre>$ <strong>lsblk</strong>
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
mmcblk0     179:0    0 29.7G  0 disk
+-mmcblk0p1 179:1    0 43.9M  0 part /boot
+-mmcblk0p2 179:2    0 29.7G  0 part /</pre>
***
## Partitions
* Storage device = long sequence of storage locations.
* Partitioning tells Linux to look at locations as single sequence or multiple independent sequences.
* Partitions are seen as individual devices.
* Usually created during system configuration.
* Having multiple partitions might be for managing storage, isolating encryption overhead, support multiple file systems, boot various operating systems.
* Raw devices must be formatted for usability. This writes file system to device and prepares partition for file operations.
* Device can't be used for file operations without file system.
* Can't use partitions of one physical device as fault tolerant design.
***
## Peripherals
* Give systems output and access to real world.
* Many motherboards have built-in external connectors and firmware support for legacy peripheral interfaces for devices like keyboards, mouse, sound, video, and network.
* Newer motherboards use Ethernet connector to support networks, HDMI for graphical needs, and one or more USB connectors for almost everything else.
* Different versions of USB ports are found on a single motherboard.
* Expansion slots let users add special circuit boards(expansion cards) to support custom, legacy, and non-standard peripherals.
* Common **expansion cards** are **graphic, sound, and network interfaces**.
* Expansion cards support RAID and special format legacy interfaces with serial/parallel connections.
* System on a Chip(SoC) configurations has power, performance, space, an reliability advantage over motherboard configurations.
* **SoC packages processors, system memory, SSD, and hardware **to manage peripherals as **single integrated circuit package**.
* Peripherals supported by SoC are limited by packaged components.
* **Phones, tablets**, and other **portable devices** are based on **SoC technology**.
* Laptops are like workstations but include default display, keyboard, and mouse.
* All-In-One systems are like laptops but need mouse and keyboard.
* Motherboards or SoC controllers have built-in peripherals for a specific use.
***
## Drives/Device Files
* Drivers accept standard set of requests and translate them into device suitable control activities.
* Drivers allow user and apps users run to read from file /home/bob/stuff w/out thinking where the file is stored(HDD,SSD,etc).
* **Device files** located in **/dev directory**. Identify physical devices, device access, and supported drivers.
* **SCSI and SATA** storage devices **filenames** **start** with prefix **sd** followed by a or b to indicate physical device, then number for partition.
* /dev/sda = entire first storage device. /dev/sda3 = partion 3 in first storage device.
* Device file has naming convention for the device.
* Device files for SD cards normally use mmcblk as prefix:
<pre>$ <strong>ls -l mmcblk</strong>*
brw-rw---- 1 root disk 179, 0 Jun 30 01:17 mmcblk0
brw-rw---- 1 root disk 179, 1 Jun 30 01:17 mmcblk0p1
brw-rw---- 1 root disk 179, 2 Jun 30 01:17 mmcblk0p2</pre>
* **Listing details for device file differ from typical file details**:
* **First letter** of permission is **b** which means blocks are read from and written to device in blocks.
* Size field is two values. First value normally points to a certain driver in kernel. Second value is specific device handled by driver.
* **Filename** has **number** for **physical device** so naming convention adapts by indicating partition suffix as **p** **followed by** a **digit**.
***
## Check for Understanding Questions
1. Explain terms below:
* Processor-
* CPU-
* GPU-
2. Which components and characteristics would have highest impact on system usability when running video editing apps? 
* CPU cores-
* CPU speed-
* Available system memory-
* Storage system-
* GPU-
* Video display-
3. What would be name of device file in /dev for partition 3 of the third SATA drive in a system?
***
## Exploring Exercises
1. After running lsblk, identify parameters. If system not available use lsblk -f for Raspberry Pi system:
<pre>$ <strong>lsblk -f</strong>
NAME        FSTYPE LABEL  UUID                                 MOUNTPOINT
mmcblk0
+-mmcblk0p1 vfat   boot   9304-D9FD                            /boot
+-mmcblk0p2 ext4   rootfs 29075e46-f0d4-44e2-a9e7-55ac02d6e6cc /</pre>
* Type and count of devices
* Partition structure of devices
* File system type and mount for partition
***
## Check for Understanding Answers
1. Explain terms below:
* Processor-applies to any processor
* CPU-Central Processing Unit. Gives support for general purpose computational tasks.
* GPU- Graphical Processing Unit. Optimized for supporting presentation of graphics.
2. Which components and characteristics would have highest impact on system usability when running video editing apps? 
* CPU cores-Yes Multiple cores support simultaneous presentation and rending tasks  
* CPU speed-Yes Requires a large amount of computational activity
* Available system memory-Likely Uncompressed video is large. More memory lets system handle more frames of uncompressed video. 
* Storage system-Yes Overhead of SSD supports efficient transfer.
* GPU-No Mostly impacts presentation of video
* Video display-No Mostly impacts presentation of video
3. What would be name of device file in /dev for partition 3 of the third SATA drive in a system?  sdc3
***
## Exploring Answers
1. After running lsblk, identify parameters. If system not available use lsblk -f for Raspberry Pi system:
<pre>$ <strong>lsblk -f</strong>
NAME        FSTYPE LABEL  UUID                                 MOUNTPOINT
mmcblk0
+-mmcblk0p1 vfat   boot   9304-D9FD                            /boot
+-mmcblk0p2 ext4   rootfs 29075e46-f0d4-44e2-a9e7-55ac02d6e6cc /</pre>
* Based on listing for Raspberry Pi system:
* Type and count of devices-One device: mmcblk0. mmcblk = SD memory card
* Partition structure of devices-two partitions: mmcblk0p1  mmcblk0p2
* File system type and mount for partition
* Partition 1 uses vfat. Used to boot system mounted as /boot. 
* Partition 2 is ext4. Used as primary file system and mounted as /.