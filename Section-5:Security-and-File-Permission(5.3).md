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
* 
***

##Hidden Files
* 
***
 
##Filetypes
*  
***

##Comprehending Permissions
*  
***
##Permissions on Files
* 
***
 
##Permissions on Directories
*  
***

##Changing File Permissions
*  
***
##Symbolic Mode
*  
***

##Numeric Mode
*  
***
##Changing File Ownership
*  
***
##Query Groups
*  
***
##Special Permissions
*  
***
##Sticky Bit
*  
***
##Set GID
*  
***

##Set UID
*  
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