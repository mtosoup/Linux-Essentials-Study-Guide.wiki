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
1. Making Symbolic Links
* Create symbolic link with ln and -s parameter: **$ ln -s target.txt /home/bob/Documents/softlink**
* Makes file softlink in directory /home/bob/Documents/, pointing to file target.txt in current directory.
* Omit link name to create link with same name as target in current directory.
2. Managing Symbolic Links
*  Point to another path in filesystem. Make soft links to files and directories, even on different partitions. **Symbolic link on output with ls**:
<pre>$ <strong>ls -lh</strong>
total 112K
-rw-r--r-- 1 bob bob 110K Jun  7 10:13 target.txt
lrwxrwxrwx 1 bob bob   12 Jun  7 10:14 softlink -&gt; target.txt</pre>
* First character is l, showing symbolic link. Following filename we view name of target the link points to, which is target.txt. 
* With files/directory listings, soft links always show permissions rwx for user, group, and others, but **access permissions are same as target**.
3. Moving and Removing Symbolic Links
* Removed with rm and moved or renamed with mv. Be careful when making them to avoid "breaking" link if ti's moved from original location.
* Unless a path is fully specified, location of target is understood as relative to location of link. 
* May make problems if link, or file it points to, is moved.
* File called original.txt in current directory and we want to create symbolic link named softlink: **$ ln -s original.txt softlink**
* **View output with ls**:
<pre>$ <strong>ls -lh</strong>
total 112K
-r--r--r-- 1 bob bob 110K Jun  7 10:13 original.txt
lrwxrwxrwx 1 bob bob   12 Jun  7 19:23 softlink -&gt; original.txt</pre>
* Soft link points to(->) original.txt. Now **move link to parent directory and try to show its contents using command less**:
<pre>$ <strong>mv softlink ../</strong>
$ <strong>less ../softlink</strong>
../softlink: No such file or directory</pre>
* Path to orignal.txt wasn't specified, system assumes that it's in same directory as link. When this is not true, link stops working.
* Prevent this by **specifying full path to target when making link**: **$ ln -s /home/bob/Documents/original.txt softlink**
* Link will work wherever you move the link, because **link points to absolute location of target. View with ls**:
<pre>$ <strong>ls -lh</strong>
total 112K
lrwxrwxrwx 1 bob bob   40 Jun  7 19:34 softlink -&gt; /home/carol/Documents/original.txt</pre>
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