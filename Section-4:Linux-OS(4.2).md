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
## Processes
* 
*
## Storage
* 
***
## Linux on Servers
* 
***
## Linux on Cloud
* 
***
## Other Operating System
* 
***
## Unix
* 
***
## MacOS
* 
***
## Windows
* 
***
## Check for Understanding Questions
1. 
1. 
1. 
1. 
1. 
***
## Exploring Exercises
1. 
1. 
1. 
***