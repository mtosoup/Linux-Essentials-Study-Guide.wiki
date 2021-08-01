# [Manage File Permission and Ownership](https://learning.lpi.org/en/learning-materials/010-160/5/5.3/5.3_01/)

##Intro
* Need to track ownership of files for user privacy.
* Permission system of three levels created. Each file has three sets of permissions.
***
 
##Query Info on Files and Directories
* Without any options, **ls** shows listing of directory contents:
<pre>$ <strong>ls</strong>
Another_Directory  picture.jpg  text.txt</pre> 
* Type, size, ownership, and more can be viewed using ls with **-l parameter**:
<pre>$ <strong>ls -l</strong>
total 536
drwxrwxr-x 2 martian martian   4096 Dec 10 15:57 Another_Directory
-rw------- 1 martian martian 539663 Dec 10 10:43 picture.jpg
-rw-rw-r-- 1 martian martian   1881 Dec 10 15:57 text.txt</pre>
* **First** column displays **file type and permissions**. 
* **drwxrwxr-x**:
* **d**(directory)=**file type**  
* After d, **rwx**=permissions of file owner(user or **u**).
* Following first rwx, next **rwx**=permissions of group(**g**) owning file.
* **r-x**=permission for everyone else(others or **o**)
* **Second** column is **hard links pointing to file**. A directory includes number of subdirectories, plus link to itself(.), and parent directory(..).
* **Third and fourth** columns give **ownership info: user/group** that own file.
* **Fifth** columns gives **filesize** in bytes.
* **Sixth** gives exact date/time(**timestamp**) of **last modification**.
* **Seventh** column tells **file name**.
* Add file names to ls for info on particular set of files:
<pre>$ <strong>ls -lh HugeFile.zip test.sh</strong>
total 1,2G
-rw-rw-r-- 1 martian martian 1,2G Dec 20 18:22 HugeFile.zip
---xr-xr-x 1 martian martian   33 Dec 11 10:36 test.sh</pre>
***

##What about Directories?
* Querying **info** on **directory** with **ls -l**, displays **listing** of **directory contents**:
<pre>$ <strong>ls -l Another_Directory/</strong>
total 0
-rw-r--r-- 1 carol carol 0 Dec 10 17:59 another_file.txt</pre>
* Query **info** about **directory itself** with **ls -d**:
<pre>$ <strong>ls -l -d Another_Directory/</strong>
drwxrwxr-x 2 carol carol 4096 Dec 10 17:59 Another_Directory/</pre>
***
##Hidden Files
* Files beginning with (.) are hidden. **Display  hidden files** with * -a parameter on ls:
<pre>$ <strong>ls -l -a</strong>
total 544
drwxrwxr-x 3 martian martian   4096 Dec 10 16:01 .
drwxrwxr-x 4 martian martian   4096 Dec 10 15:56 ..
drwxrwxr-x 2 martian martian   4096 Dec 10 17:59 Another_Directory
-rw------- 1 martian martian 539663 Dec 10 10:43 picture.jpg
-rw-rw-r-- 1 martian martian   1881 Dec 10 15:57 text.txt
-rw-r--r-- 1 martian martian      0 Dec 10 16:01 .thisIsHidden</pre>
* File .thisIsHidden starts with . so it's hidden.
* **.** = **pointer** to **current directory**. **..** = **pointer** to **parent directory**.
* **Each directory has . and .. directories**.
***
##Filetypes
* **Three most common file types**:  
1.**-**(normal file)=can have **any kind of data**. Files can be changed, moved, copied, and deleted.
2.**d**(directory)=**has** other **files/directories** and **aids in file system organization**. Directories are special files.
3.**l(soft link)**=**pointer **to **another file/directory** elsewhere in **filesystem**.
* **Three other types of significance**:
1. **b(block device)**=**virtual or physical device**, normally disks or other storage devices. Example=first system hard disk(**/dev/sda**)
2. **c(character device)**=**virtual or physical device**. Example=terminals(like /dev/ttyS0) and serial ports.
3. **s(socket)**="conduits" **passing info** **between two programs**.
***
##Permissions on Files
* **r=read** and has **octal** of **4**. Permission to **open and read** file contents.
* **w=write** and has **octal** of **2**. Permission to **edit or delete**.
* **x=execute** and has **octal** of **1**. Can be **run as executable or script**.
* File with **rw-** means **read, write, but no execute**.
***
##Permissions on Directories
* **r=read** and has **octal** of **4**. Permission to **read directory's contents, like filenames**. Doesn't imply permission to read files.
* **w=write** and has **octal** of **2**. Permission to **make or delete files in directory, or change names, permissions, and owners**. With write permission on directory, user can modify any permissions of any file in directory, even w/out permissions on file or file being owned by another user.
* **x=execute** and has **octal** of **1**. Permission to **enter directory, not list its files**(r permission required for that).
* **Directory called Another_Directory with following permissions**:
<pre>$ <strong>ls -ld Another_Directory/</strong>
d--xr-xr-x 2 martian martian 4,0K Dec 20 18:46 Another_Directory</pre>
* **Inside directory exist a shell script named hello.sh with following permission**:
<pre>-rwxr-xr-x 1 martian martian 33 Dec 20 18:46 hello.sh</pre
* You are user martian and try to list contents of Another_Directory, an error message appears, because you lack read permission on directory:
<pre>$ <strong>ls -l Another_Directory/</strong>
ls: cannot open directory 'Another_Directory/': Permission denied</pre>
* User martian has execute permissions, which means he can enter directory. User martian can access files in directory with correct permissions.
* User has full permissions for script hello.sh, he can run script, even if he can't read contents of directory. Only complete filename is needed.
<pre>$ <strong>sh Another_Directory/hello.sh</strong>
Hello LPI World!</pre>
* System sees if current user owns file, if true it applies first set of permissions only.
* If false, system sees if current user is part of group owning file, if true, second set of permissions only.
* For anything else, system applies third set of permissions.
***
##Changing File Permissions
* **chmod** used to **modify file permissions**, takes **minimum** of **two parameters**:
* **First** parameter **states permissions to modify**.
* **Second** points to **file or directory where change will be made**.
* Permissions to modify explained in two ways("modes").
* **symbolic mode** gives **precise control**, letting you **add or remove single permission** w/out modifying others on set.
* **numeric mode** lets you set **all permission values at once**.
* Modes give sane end results:
* **$ chmod ug+rw-x, o-rwx text.txt**  and **$ chmod 660 text.txt** create same output:
* **-rw-rw---- 1 martian martian  765 Dec 20 21:28 text.txt**
***
##Symbolic Mode
* First charter tells whose permissions to change: user(u), group(g), other(o), and all(a) three.
* Next tell command what to do: grant permission(+), revoke(-), or set(=).
* Finally, specify permission to affect: read(r), write(w), or execute(x).
* File **text.txt with following permission set**:
<pre>$ <strong>ls -l text.txt</strong>
-rw-r--r-- 1 martian martian 765 Dec 20 21:25 text.txt</pre> 
* Grant **permissions to members of group owning file** using **g+w** parameter. **Command would be**: **$ chmod g+w text.txt**
* Check results with ls:
<pre>$ <strong>ls -l text.txt</strong>
-rw-rw-r-- 1 martian martian 765 Dec 20 21:25 text.txt</pre>
* **Remove read permissions for owner of same file** using **u-r** parameter. 
<pre>$ <strong>chmod u-r text.txt</strong>
$ <strong>ls -l text.txt</strong>
--w-rw-r-- 1  martian martian 765 Dec 20 21:25 text.txt</pre>
* Set **permissions as rw- for all** using **a=rw-**:
<pre>$ <strong>chmod a=rw- text.txt</strong>
$ <strong>ls -l text.txt</strong>
-rw-rw-rw- 1 martian martian 765 Dec 20 21:25 text.txt</pre>
* Modify multiple permissions at same time using a comma(,):
<pre>$ <strong>chmod u+rwx,g-x text.txt</strong>
$ <strong>ls -lh text.txt</strong>
-rwxrw-rw- 1 martian martian 765 Dec 20 21:25 text.txt</pre>
* User(u),give(+)read,write,execute(rwx)permissions,for group(g),remove(-),execute(x) permissions.
* **On directory chmod changes only directory's permissions**.
* **chmod** has **recursive mode** to **change permissions** of **all files in directory and its subdirectories**. Add -R to chmod:
* **$ chmod -R u+rwx Another_Directory/** means Recursively(-R),for user(u), give(+) read, write, and execute(rwx) permissions.
***
##Numeric Mode
* Specified as three-digit numeric value on octal notation.
* r=4 w=2 x=1. no permission=0. rwx=7(4+2+1) r-x=5(4+0+1)
* First of three digits on set is permissions for user(u), second for group(g), and third for other(o). rw-rw----=660 in octal:
<pre>$ <strong>chmod 660 text.txt</strong>
$ <strong>ls -l text.txt</strong>
-rw-rw---- 1 martian martian 765 Dec 20 21:25 text.txt</pre> 
* First parameter is permission of change and second parameter points to file/directory where change will occur.
* **Numeric mode** for **changing permissions to specific value** like 640(rw- r-- ---).
* **Symbolic mode** for a **specific value**, regardless of current permissions for file. Example: execute permission for user chmod u+x script.sh
***
##Changing File Ownership
* chown modifies ownership of file or directory: **$ chown username:groupname filename** 
* Check file text.txt:
<pre>$ <strong>ls -l text.txt</strong>
-rw-rw---- 1 martian martian 1881 Dec 10 15:57 text.txt</pre>
* File owner is martian, and group is martian. Modify group owning file to other group, students:
<pre>$ <strong>chown martian:students text.txt</strong>
$ <strong>ls -l text.txt</strong>
-rw-rw---- 1 martian students 1881 Dec 10 15:57 text.txt</pre>
* **File owner doesn't have to belong to group who owns file**. User martian has to be member of group to transfer file's group ownership to group.
* User/group can be omitted if you don't want to change them. Change just group owning file: **chown :students text.txt**.
* Change just user: **chown martian text.txt** Also use **chgrp students text.txt** to change only group.
* Only root can change ownership of file owned by another user or group. 
***
##Query Groups
* Know groups existing on system, which users are members of a group, and which groups a user belongs before changing ownership. 
* Use **groups** and **groupmems **to **query**.  
* View groups on system with groups:
<pre>$ <strong>groups</strong>
martian students cdrom sudo dip plugdev lpadmin sambashare</pre>
* View groups of a user by adding username as parameter:
<pre>$ <strong>groups martian</strong>
martian : martian students cdrom sudo dip plugdev lpadmin sambashare</pre>
* **Show users belonging to a group use groupmems**. **Parameter -g specifies group, -l list all members**:
<pre>$ <strong>sudo groupmems -g cdrom -l</strong>
carol</pre>
***
##Special Permissions
* Files can have three other special permissions which can change way directory works or program runs. Specified in symbolic or numeric mode. 
***
##Sticky Bit
* Known as **restricted deletion flag**, octal of 1 and symbolic of t within other's permissions. 
* Applies to directories, and on Linux it stops users from removing or renaming file in directory unless they own file or directory.
* Directories with sticky bit display t replacing the x on permissions for others on output ls -l:
<pre>$ <strong>ls -ld Sample_Directory/</strong>
drwxr-xr-t 2 martian martian 4096 Dec 20 18:46 Sample_Directory/</pre>  
* Numeric mode use 4-digit notation, with first digit represents special permission. 
* **Set sticky bit(1) for directory Another_Directory in numeric mode, with permission 755**:
<pre>$ <strong>chmod 1755 Another_Directory</strong>
$ <strong>ls -ld Another_Directory</strong>
drwxr-xr-t 2 martian martian 4,0K Dec 20 18:46 Another_Directory</pre>
***
##Set GID
* SGID Has octal of 2 and symbolic of s on group permissions. Can be applied to executable files or directories.
* On executables, grants process resulting from executing file access to privileges of group who owns file.
* With directories, SGID makes every file/directory made under it inherit group from parent directory.
* **Files/directories with SGID bit display s to replace x on permissions for group on output ls -l**:
<pre>$ <strong>ls -l test.sh</strong>
-rwxr-sr-x 1 martian martian 33 Dec 11 10:36 test.sh</pre> 
* **Add SGID permissions in symbolic mode**:
<pre>$ <strong>chmod g+s test.sh</strong>
$ <strong>ls -l test.sh</strong>
-rwxr-sr-x 1 martian root     33 Dec 11 10:36 test.sh</pre> 
* **Directory named Sample_Directory owned by user martian and group users with following permission structure**:
<pre>$ <strong>ls -ldh Sample_Directory/</strong>
drwxr-xr-x 2 martian users 4,0K Jan 18 17:06 Sample_Directory/</pre>
* **Change to directory and with touch, make empty file inside**:
<pre>$ <strong>cd Sample_Directory/</strong>
$ <strong>touch newfile</strong>
$ <strong>ls -lh newfile</strong>
-rw-r--r-- 1 martian martian 0 Jan 18 17:11 newfile</pre>
* File owned by user martian and group martian. If directory had SGID permission set, result would be different.
* Add SGID bit to Sample_Directory and view results:
<pre>$ <strong>sudo chmod g+s Sample_Directory/</strong>
$ <strong>ls -ldh Sample_Directory/</strong>
drwxr-sr-x 2 martian users 4,0K Jan 18 17:17 Sample_Directory/</pre>
* **s on group permissions indicates SGID bit is set. Change to this directory and make empty file with touch**:
<pre>$ <strong>cd Sample_Directory/</strong>
$ <strong>touch emptyfile</strong>
$ <strong>ls -lh emptyfile</strong>
 -rw-r--r-- 1 carol users 0 Jan 18 17:20 emptyfile</pre>
* Group who owns file is users. SGID bit made file inherit group owner of its parent directory(users).
***
##Set UID
* Has octal of 4 and symbolic mode of s. Applies to files and its behavior is similar to SGID bit. 
* Process runs with privileges of user who owns file.
* **s replaces x on permissions for user on output of ls -l**: 
<pre>$ <strong>ls -ld test.sh</strong>
-rwsr-xr-x 1 martian martian 33 Dec 11 10:36 test.sh</pre>
* Combine special permissions by adding them together. Set SGID(value 2) and SUID(value 4) in numeric mode for script test.sh with permission 755:
<pre>$ <strong>chmod 6755 test.sh</strong></pre>
* Result:
<pre>$ <strong>ls -lh test.sh</strong>
-rwsr-sr-x 1 martian martian 66 Jan 18 17:29 test.sh</pre>
***
##Check for Understanding Questions
1. 
2. 
3. 
4. 
5. 
6.  
***
##Exploring Exercises
1. 
2. 
3. 
4. 
5. 
***