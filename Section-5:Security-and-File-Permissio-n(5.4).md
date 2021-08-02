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
* System-wide temp directories on multiuser system produces challenges in regards to access permission.
* **Special permission** named **stick bit** applies to directories and files. Linux **kernel ignores sticky bit** when **applied to files**.
* When special bit is set for directory, it stops users from removing or renaming file in that directory unless they own file.
* The sticky bit set to t replaces x on permission for others in output for ls -l. View permissions for /tmp and /var/tmp directories:
<pre>$ <strong>ls -ldh /tmp/ /var/tmp/</strong>
drwxrwxrwt 25 root root 4,0K Jun  7 18:52 /tmp/
drwxrwxrwt 16 root root 4,0K Jun  7 09:15 /var/tmp/</pre>
* By t replacing x on permission for others, both directories have sticky bit set. 
* *Set sticky bit on directory with chmod in numeric mode, use four-digit notation and 1 as first digit.
*  **$ chmod 1755 temp** sets sticky bit for directory temp and permissions as rwxr-xr-t.
* Use parameter **t with symbolic mode**. **+t sets** sticky bit and **-t disables** sticky bit. **$ chmod +t temp**
***
 
##Understanding Links
* **Two link types on Linux system**: 
1. **Symbolic links(soft links)**-points to path of another file. If file is deleted, the link exists but is useless.
2. **Hard links**-Like second name of original file not duplicates. They are additional entries to file system pointing to same place(inode) on disk.
* inode=data structure that stores attributes(filename, permissions, and ownership) for object(file or directory) on filesystem.
***
##Working with Hard Links
1. Making Hard Links
*  Command to make hard link is ln: **$ ln TARGET LINK_NAME** 
* TARGET must already exist and if target isn't on current directory, or if you want to make the link elsewhere, specify full path to it.
* **$ ln target.txt /home/bob/Documents/hardlink** makes file hardlink on directory /home/bob/Documents/, linked to file target.txt on current directory.
* Link with same name created if last parameter(LINK_NAME) is left out.
2. Managing Hard Links
* All hard link names are equal and can refer to a file. Changing contents of one link will change content of other links.
* Delete one of names doesn't erase all names.
* Only entry is deleted but data is not erased. View this by using -i parameter with ls:
<pre>$ <strong>ls -li</strong>
total 224
3806696 -r--r--r-- 2 bob bob 111702 Jun  7 10:13 hardlink
3806696 -r--r--r-- 2 bob bob 111702 Jun  7 10:13 target.txt</pre>
* Number before permissions is inode number. Each hard link pointing to file increases link count(number after permissions) of file.
* Default link count of file is 1 and 2 for directories. Only make hard links to files. Link and target must be in same file system.
3. Moving and Removing Hard Links
* **Hard links** can be **deleted with rm** and **renamed or moved** in filesystem with **mv**.
* Hard link moved freely since it points to same inode of target.
***
##Symbolic links
* 

 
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