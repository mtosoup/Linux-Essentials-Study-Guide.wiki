# [Special Directories and Files](https://learning.lpi.org/en/learning-materials/010-160/5/5.4/5.4_01/)

##Intro
* Some files receive special treatment by where they're stored(temporary files) 0r how they interact with filesystem(links).
***
 
##Temporary Files
* Where **programs keep data** **needed** for a **short time**.
* Data comes running processes, crash logs, scratch files from autosave, intermediary files from file conversion, cache files, and more.
***

##Location of temp Files 
* Filesystem Hierachy Standard Version 3.0(**FHS**) delineates standard locations for temp files on Linux system.
* Every location has **distinct purpose and behavior**. Developers are encouraged to follow the rules set by FHS while writing temporary data to disk.
* **/tmp**-programs shouldn't assume files written here will be preserved between invocations of a program.
* This directory **should(not mandatory) be cleared**(all files erased) during **boot-up**.
* **/var/temp**-**Shouldn't be cleared during boot-up**, **files** here will **normally persist between reboots**.
* **/run**-Has **run-time variable data** used by **running processes**, like **process identifier files(.pid)**.
* Programs requiring more than one run-time file might make subdirectories here. Location **needs** to be **cleared** during **system boot-up**.
* Purpose of directory **was served by /var/run**, and on some systems **/var/run may be symbolic link to /run**.
***

##Permissions on temp files
* 
***
 
##Understanding Links
*  
***

##Working with Hard Links
*  
***
##Symbolic links
* 
***
 
##Check for Understanding Questions
1. 
2. 
3.
4. 
5.   
***

##Exploring Exercises
1. 
2. 
3.
4. 
5.  
***