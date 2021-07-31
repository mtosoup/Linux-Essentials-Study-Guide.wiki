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
* **Username**=login name
* **Password**=x for shadow passwords if no encrypted password
* **UID**=ID number of user in system
* **GID**=primary group number of user in system
* **GECOS**(optional)=adds more info on user(like Full Name). May use comma-separated entries.
* **Shell**=absolute path of program automatically started on user login (example:/bin/bash).
***

##File /etc/group
* Has list of groups, each on own line: **developer:x:1002:**
* **Group Name**=name of group
* **Group Password**=x for shadow passwords if no encrypted password of group
* **GID**=ID number of group in system
* **Member list**=list of users in group(comma-separated), except if this is user's primary group
***

##File /etc/shadow
* Readable by root or root privileged user. Keeps encrypted passwords of users, each on own line:
<pre>frank:$6$i9gjM4Md4MuelZCd$7jJa8Cd2bbADFH4dwtfvTvJLOYCCCBf/.jYbK1IMYx7Wh4fErXcc2xQVU2N1gb97yIYaiqH.jjJammzof2Jfr/:18029:0:99999:7:::</pre>
* **Username**=login name
* **Encrypted password**=encrypted password of user(!=locked account)
* **Last password change date**=last password change date, as number of days since 1/1/1970. 0 means required change on next access.
* **Min password age**=lowest number of days to wait before permission granted to change password again.
* **Max password age**(optional)=highest amount of days required to pass before password change is necessary.
* **Password warning period**=number of days before password expiration during which user warned that password change is necessary.
* **Password inactivity period**=number of days after password expiration during which user should update password. **No update=disabled account**.
* **Account expiration date**=Date(number of days since 1/1/1970) in which user account will be disabled. **Empty field=account never expires**.
* **Reserved filed**=reserved for future usage.
***
 
##File /etc/gshadow
* Readable by root or root privileged user. Keeps encrypted passwords of groups, each on own line: 
<pre>developer:$6$7QUIhUX1WdO6$H7kOYgsboLkDseFHpk04lwAtweSUQHipoxIgo83QNDxYtYwgmZTCU0qSCuCkErmyR263rvHiLctZVDR7Ya9Ai1::</pre>
* **Group Name**=name of group
* **Encrypted password**=encrypted password for group(used when non-group member wants to join group using newgrp command. **Password starting with !=no group access with newgrp**).
* **Group Administrators**=comma-separated list of group administrators(change group password and **add/remove group members using gpasswd** command).
* **Group members**= list of group members(comma-delimited)
***
##Adding and Deleting User Accounts
* Add **new user account** with **useradd** command. **Delete user account** with **userdel** command.
* **Create user account called Bob with default setting**: **# useradd bob**
* **Set password with passwd**:
<pre># <strong>passwd bob</strong>
Changing password for user bob.
New UNIX password:
Retype new UNIX password:
passwd: all authentication tokens updated successfully.</pre>
* User/group info kept in password and group databases are updated for new accounts.
* If defined, home directory of new user and primary group(same name as user account) is created.
* Use **grep username /etc/passwd** or **cat /etc/passwd | grep username** to **view basic info** of **new user account**
* **Important options for useradd**:
* -c make user account with custom comments(like full name).
* -d make user account with custom home directory.
* -e make user account setting a date to disable account.
* -f make user account setting number of days after password expiration during which user should update password.
* -g make user account with a certain GID.
* -G make user account adding it to multiple secondary groups.
* -m make user account with own home directory.
* -M make user account w/out own home directory.
* -s make user account with a certain login shell
* -u make user account with a certain UID
* Use **id** and **groups commands** to **view info** on **UID, GID**, and **groups**:
<pre># <strong>id bob</strong>
uid=1000(bob) gid=1000(bob) groups=1000(bob)
# <strong>groups bob</strong>
bob : bob</pre>
* **/etc/login.defs determines configuration parameters for creation of users and groups**
* userdel deletes all entries referring to a particular user and updates info in account databases. 
* -r removes user's home directory, contents, and mail spool. Files located elsewhere have to be manually removed: **# userdel -r bob**
***
##Skeleton Directory
*** New home directory** has **files/folders** copied **from skeleton directory**(default /etc/skel).
* Logical when **system administrator** wants **new users** with **same files** and **directories** in **their home**.
* Customized files/folders need to be added to skeleton directory so they are included in home directory. 
* **ls-Al** to see **files/folders** in **skeleton directory**. 
***
##Adding and Deleting Groups
* Manage groups with **groupadd** or **groupdel** commands. Create new group called developer as root: **# groupadd -g 1090 developer**
* -g makes group with specific GID.
* **Delete developer group**:  **# groupdel developer**
* When adding new user account, primary group and secondary groups must exist before using useradd command.
* **Can't delete** group if **group is primary** of **user account**.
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