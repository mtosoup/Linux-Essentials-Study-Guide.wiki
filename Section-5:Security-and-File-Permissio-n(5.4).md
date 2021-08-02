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
***
##Check for Understanding Questions
1. Program needs to make a one-use temp file that won't be needed again after program is closed. Where should the file be made?
2. What temp directory needs to be cleared during boot?
3. Name parameter for chmod in symbolic mode to enable sticky bit on directory?
4. A file called document.txt on directory /home/bob/Documents exist. Name command to make symbolic link to it called text.txt on current directory?
5. Elaborate on how hard link to a file and copy of this file differ.  
***
##Exploring Exercises
1. Inside directory create file recipes.txt. In directory, make a hard link to file, named receitas.txt, and symbolic link to this named rezepte.txt.
<pre>$ <strong>touch recipes.txt</strong>
$ <strong>ln recipes.txt receitas.txt</strong>
$ <strong>ln -s recipes.txt rezepte.txt</strong></pre>
* Directory contents should look like this:
<pre>$ <strong>ls -lhi</strong>
total 160K
5388833 -rw-r--r-- 4 bob bob 77K jun 17 17:25 receitas.txt
5388833 -rw-r--r-- 4 bob bob 77K jun 17 17:25 recipes.txt
5388837 lrwxrwxrwx 1 bob bob  12 jun 24 10:12 rezepte.txt -&gt; receitas.txt</pre>
* As a hard link, receitas.txt points to same inode of recipes.txt. What happens to soft link rezepte.txt if name receitas is deleted? Why?
2. A flash drive plugged into system, and mounted on /media/youruser/FlashA. In home directory create a link named schematics.pdf, pointing to esquema.pdf in root directory of flash drive. Type command: **$ ln /media/youruser/FlashA/esquema.pdf ~/schematics.pdf**
* What happens and why?
3. Look at output of ls -lah:
<pre>$ <strong>ls -lah</strong>
total 3,1M
drwxr-xr-x 2 bob bob 4,0K jun 17 17:27 .
drwxr-xr-x 5 bob bob 4,0K jun 17 17:29 ..
-rw-rw-r-- 1 bob bob 2,8M jun 17 15:45 compressed.zip
-rw-r--r-- 4 bob bob  77K jun 17 17:25 document.txt
-rw-rw-r-- 1 bob bob 216K jun 17 17:25 image.png
-rw-r--r-- 4 bob bob  77K jun 17 17:25 text.txt</pre>
*Give number of links pointing to document.txt.
* Are links soft or hard?
* Pass parameter to ls to view inode of each file occupies.
4. In ~/Documents you have file called clients.txt with client names and directory called somedir. Inside somedir there's a different file called clients.txt with other names. **Replicate structure with following commands**:
<pre>$ <strong>cd ~/Documents</strong>
$ <strong>echo "Joh, Micel, Bob" &gt; clients.txt</strong>
$ <strong>mkdir somedir</strong>
$ <strong>echo "Boll, Eukl, Larl" &gt; somedir/clients.txt</strong></pre>
* Make link in somedir called partners.txt pointing to this file:
<pre>$ <strong>cd somedir/</strong>
$ <strong>ln -s clients.txt partners.txt</strong></pre>
* Directory structure looks like:
<pre>Documents
|-- clients.txt
`-- somedir
    |-- clients.txt
    `-- partners.txt -&gt; clients.txt</pre>
* Move partners.txt from somedir to ~/Documents and list its contents.
<pre>$ <strong>cd ~/Documents/</strong>
$ <strong>mv somedir/partners.txt .</strong>
$ <strong>less partners.txt</strong></pre>
* Does link still work? If yes, which file will have contents listed and why?
5. Look at files:
<pre>-rw-r--r-- 1 bob bob 19 Jun 24 11:12 clients.txt
lrwxrwxrwx 1 bob bob 11 Jun 24 11:13 partners.txt -&gt; clients.txt</pre>
* Tell access permissions for partners.txt. How do you know?  
***
##Check for Understanding Answers
1. Program needs to make a one-use temp file that won't be needed again after program is closed. Where should the file be made? **/tmp**
2. What temp directory needs to be cleared during boot? **/run or /var/run**
3. Name parameter for chmod in symbolic mode to enable sticky bit on directory? t add permission to directory with **+t**
4. A file called document.txt on directory /home/bob/Documents exist. Name command to make symbolic link to it called text.txt on current directory? 
* **ln -s** creates symbolic link. Specify full path to file: **$ ln -s /home/carol/Documents/document.txt text.txt**
5. Elaborate on how hard link to a file and copy of this file differ. 
* Hard link is just another name for file points to same data on disk as original. Changes reflected on original. Copy is completely independent. 
***
##Exploring Answers
1. Inside directory create file recipes.txt. In directory, make a hard link to file, named receitas.txt, and symbolic link to this named rezepte.txt.
<pre>$ <strong>touch recipes.txt</strong>
$ <strong>ln recipes.txt receitas.txt</strong>
$ <strong>ln -s recipes.txt rezepte.txt</strong></pre>
* Directory contents should look like this:
<pre>$ <strong>ls -lhi</strong>
total 160K
5388833 -rw-r--r-- 4 bob bob 77K jun 17 17:25 receitas.txt
5388833 -rw-r--r-- 4 bob bob 77K jun 17 17:25 recipes.txt
5388837 lrwxrwxrwx 1 bob bob  12 jun 24 10:12 rezepte.txt -&gt; receitas.txt</pre>
* As a hard link, receitas.txt points to same inode of recipes.txt. What happens to soft link rezepte.txt if name receitas is deleted? Why?
* Soft link rezepte.txt won't work. Soft links point to names, not inodes, and name receitas.txt is gone, even if data is on disk under name recipes.txt.
2. A flash drive plugged into system, and mounted on /media/youruser/FlashA. In home directory create a link named schematics.pdf, pointing to esquema.pdf in root directory of flash drive. Type command: **$ ln /media/youruser/FlashA/esquema.pdf ~/schematics.pdf**
* What happens and why?
* Command fails. Error message would be Invalid cross-device link: hard links can't point to target in different partition or device.
* Only way to create link like this is using symbolic or soft link, adding -s to ln.
3. Look at output of ls -lah:
<pre>$ <strong>ls -lah</strong>
total 3,1M
drwxr-xr-x 2 bob bob 4,0K jun 17 17:27 .
drwxr-xr-x 5 bob bob 4,0K jun 17 17:29 ..
-rw-rw-r-- 1 bob bob 2,8M jun 17 15:45 compressed.zip
-rw-r--r-- 4 bob bob  77K jun 17 17:25 document.txt
-rw-rw-r-- 1 bob bob 216K jun 17 17:25 image.png
-rw-r--r-- 4 bob bob  77K jun 17 17:25 text.txt</pre>
*Give number of links pointing to document.txt. Total link count for file is 4 so 3 links point to file.
* Are links soft or hard? Hard links
* Pass parameter to ls to view inode of each file occupies. Parameter is -i. Inode seen as first column in output of ls:
<pre>$ <strong>ls -lahi</strong>
total 3,1M
5388773 drwxr-xr-x 2 rigues rigues 4,0K jun 17 17:27 .
5245554 drwxr-xr-x 5 rigues rigues 4,0K jun 17 17:29 ..
5388840 -rw-rw-r-- 1 rigues rigues 2,8M jun 17 15:45 compressed.zip
5388833 -rw-r--r-- 4 rigues rigues  77K jun 17 17:25 document.txt
5388837 -rw-rw-r-- 1 rigues rigues 216K jun 17 17:25 image.png
5388833 -rw-r--r-- 4 rigues rigues  77K jun 17 17:25 text.txt</pre>
4. In ~/Documents you have file called clients.txt with client names and directory called somedir. Inside somedir there's a different file called clients.txt with other names. **Replicate structure with following commands**:
<pre>$ <strong>cd ~/Documents</strong>
$ <strong>echo "Joh, Micel, Bob" &gt; clients.txt</strong>
$ <strong>mkdir somedir</strong>
$ <strong>echo "Boll, Eukl, Larl" &gt; somedir/clients.txt</strong></pre>
* Make link in somedir called partners.txt pointing to this file:
<pre>$ <strong>cd somedir/</strong>
$ <strong>ln -s clients.txt partners.txt</strong></pre>
* Directory structure looks like:
<pre>Documents
|-- clients.txt
`-- somedir
    |-- clients.txt
    `-- partners.txt -&gt; clients.txt</pre>
* Move partners.txt from somedir to ~/Documents and list its contents.
<pre>$ <strong>cd ~/Documents/</strong>
$ <strong>mv somedir/partners.txt .</strong>
$ <strong>less partners.txt</strong></pre>
* Does link still work? If yes, which file will have contents listed and why?
* Link works and file listed wil be one in ~/Documents, with names Joh, Micel, Bob.
* Since full path to target clients.txt when making soft link partners.txt, target location will be interpreted as relative to location of link.
* Linked moved to ~/Documents/somedir to ~/Documents should stop working, since target was not in same directory as link.
* There is a file called clients.txt on ~/Documents, so link points to this file, instead of original target inside ~/somedir. 
* Always specify full path to target when making symbolic link.
5. Look at files:
<pre>-rw-r--r-- 1 bob bob 19 Jun 24 11:12 clients.txt
lrwxrwxrwx 1 bob bob 11 Jun 24 11:13 partners.txt -&gt; clients.txt</pre>
* Tell access permissions for partners.txt. How do you know?  rw-r-r, link inherits same access permissions as target.