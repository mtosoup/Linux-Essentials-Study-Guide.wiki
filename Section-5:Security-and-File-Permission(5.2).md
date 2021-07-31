# [Making Users and Groups](https://learning.lpi.org/en/learning-materials/010-160/5/5.2/5.2_01/)

##Intro
* **User management** is an important part of **system administration**.
* **One machine** running Linux can have **multiple users**.
* **User/Group info kept in four files in /etc/ directory**:
* **/etc/passwd** has **seven fields**, with **basic info** on **user**, colon(:) separated.
* **/etc/group **has **four fields**, with **basic info** on **groups**, colon(:) separated.
* /etc/shadow has **nine fields**, with **encrypted passwords** of **user**, colon(:) separated.
* **/etc/gshadow** has **four fields**, with **encrypted passwords** of group, colon(:) separated.
* For easier management of files, graphical apps are used. Command-line tools are available too.
***
 
##File /etc/passwd
* Has list of users, each on own line: **frank:x:1001:1001::/home/frank:/bin/bash**
* Username=login name
* Password=x for shadow passwords if no encrypted password
* **UID**=ID number of user in system
* **GID**=primary group number of user in system
* **GECOS**(optional)=adds more info on user(like Full Name). May use comma-separated entries.
* Shell=absolute path of program automatically started on user login (example:/bin/bash).
***

##File /etc/group
* Has list of groups, each on own line: **developer:x:1002:**
* Group Name=name of group
* Group Password=x for shadow passwords if no encrypted password of group
* **GID**=ID number of group in system
* **Member list**=list of users in group(comma-separated), except if this is user's primary group
***

##File /etc/shadow
* 
***
 
##File /etc/gshadow
*  
***

##Adding and Deleting User Accounts
*  
***
##Skeleton Directory
* 
***
 
##Adding and Deleting Groups
*  
***

##passwd Command
*  
***
##Check for Understanding Questions
1. 
2.  
***
##Exploring Exercises
1. 
2. 
3. 
4. 
5. 
6. 
7. 
8. 
***