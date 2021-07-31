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
* Mainly used for changing user's password. **User** can **change own password**. **root** can **change all passwords**.
* **Control specific aspects of password aging**:
* -d delete password of user account(disabling user).
* -e force password change on user account.
* -l lock user account(! at beginning of encrypted password).
* -u unlock user account(removes !).
* -S output info on password status for particular account.
* **Options only for root.**
***
##Check for Understanding Questions
1. Name file referred by entries:
* developer:x:1010:bob,tom,robot
* root:x:0:0:root:/root:/bin/bash
* martian:$1$.AbCdEfGh123456789A1b2C3d4.:18015:20:90:5:30::
* martian:x:1000:1000:User Martian:/home/martian:/bin/bash
* staff:!:robot:pluto,noob
2. Examine output to answer questions:
 <pre># <strong>cat /etc/passwd | tail -3</strong>
robot:x:1050:1050:User Robot:/home/robot:/bin/bash
pluto:x:1051:1015:User Pluto:/home/pluto:/bin/sh
martian:x:1052:1005:User Martian:/home/martian:/bin/tcsh
# <strong>cat /etc/group | tail -3</strong>
web_admin:x:1005:bob,noob
web_developer:x:1010:tom,watson,akeem
robot:x:1050:
# <strong>cat /etc/shadow | tail -3</strong>
robot:$6$AbCdEfGh123456789A1b2C3D4e5F6G7h8i9:0:20:90:7:30::
pluto:$6$q1w2e3r4t5y6u7i8AbcDeFgHiLmNoPqRsTu:18015:0:60:7:::
martian:!$6$123456789aBcDeFgHa1B2c3d4E5f6g7H8I9:18015:0:20:5:::
# <strong>cat /etc/gshadow | tail -3</strong>
web_admin:!:bob:bob,noob
web_developer:!:watson:tom,watson,akeem
robot:!::</pre>
* What is the UID and GID of pluto?
* Name shell set for robot and martian.
* Name primary group of martian.
* Who are members of web_developer group? Which are group administrators?
* Who can't log into system?
* Who needs to change password on next login?
* What is the amount of days that must pass before pluto has to change its password?
***
##Exploring Exercises
1. Run useradd -m robot to add new user account. What does this command do? Assume CREATE_HOME and USERGROUPS_ENAB in /etc/login.defs are set to yes.
2. Can robot login to system?
3. Determine the UID and GID of robot and all members of the robot group.
4. Make sys_admin, web_admin, and db_admin groups. Identify their GIDs.
5. Make user account called pluto with UID 1035 and set sys_admin as primary group. Set web_admin and db_admin as secondary groups.
6. Delete robot and pluto user accounts and sys_admin, web_admin, and db_admin groups previously made.
7. Run ls -l /etc/passwd /etc/group /etc/shadow /etc/gshadow and describe output related to file permissions. Which file is shadowed for security? Assume shadow passwords are being used.
8. Run ls -l /usr/bin/passwd. What special bit is set and what's the meaning?
***
##Check for Understanding Answers
1. Name file referred by entries:
* developer:x:1010:bob,tom,robot    /etc/group
* root:x:0:0:root:/root:/bin/bash  /etc/passwd
* martian:$1$.AbCdEfGh123456789A1b2C3d4.:18015:20:90:5:30::    /etc/shadow
* martian:x:1000:1000:User Martian:/home/martian:/bin/bash    /etc/passwd
* staff:!:robot:pluto,noob   /etc/gshadow
2. Examine output to answer questions:
 <pre># <strong>cat /etc/passwd | tail -3</strong>
robot:x:1050:1050:User Robot:/home/robot:/bin/bash
pluto:x:1051:1015:User Pluto:/home/pluto:/bin/sh
martian:x:1052:1005:User Martian:/home/martian:/bin/tcsh
# <strong>cat /etc/group | tail -3</strong>
web_admin:x:1005:bob,noob
web_developer:x:1010:tom,watson,akeem
robot:x:1050:
# <strong>cat /etc/shadow | tail -3</strong>
robot:$6$AbCdEfGh123456789A1b2C3D4e5F6G7h8i9:0:20:90:7:30::
pluto:$6$q1w2e3r4t5y6u7i8AbcDeFgHiLmNoPqRsTu:18015:0:60:7:::
martian:!$6$123456789aBcDeFgHa1B2c3d4E5f6g7H8I9:18015:0:20:5:::
# <strong>cat /etc/gshadow | tail -3</strong>
web_admin:!:bob:bob,noob
web_developer:!:watson:tom,watson,akeem
robot:!::</pre>
* What is the UID and GID of pluto?  UID=1050  GID=1015  **3rd and 4th fields of /etc/passwd**
* Name shell set for robot and martian. robot shell=/bin/bash   martian shell=/bin/tsch   **7th field of /etc/passwd**
* Name primary group of martian. web_admin  **1st field of /etc/group**
* Who are members of web_developer group? Which are group administrators? 
* tom, watson, akeem **4th field of /etc/group**  watson is administrator   **3rd field of /etc/gshadow**
* Who can't log into system? martian account locked (**! begins password hashes in /etc/shadow**)
* Who needs to change password on next login? robot  **3rd field is 0 in /etc/shadow**
* What is the amount of days that must pass before pluto has to change its password? 60  **5th field /etc/shadow**
***
##Exploring Answers
1. Run useradd -m robot to add new user account. What does this command do? Assume CREATE_HOME and USERGROUPS_ENAB in /etc/login.defs are set to yes.
* Command adds new user, called robot, to list of system users. home directory of robot is made(default /home/robot).
* Files/directories in skeleton directory are copied to home directory. New group made with same name as user account.
2. Can robot login to system? No account locked(! in /etc/shadow).
<pre># <strong>cat /etc/shadow | grep dave</strong>
dave:!:18015:0:99999:7:::</pre>
* **Account will be unlocked once password for robot is set**:
<pre># <strong>passwd robot</strong>
Changing password for user robot.
New UNIX password:
Retype new UNIX password:
passwd: all authentication tokens updated successfully.</pre>
3. Determine the UID and GID of robot and all members of the robot group.
<pre># <strong>cat /etc/passwd | grep robot</strong>
robot:x:1015:1019::/home/robot:/bin/sh
# <strong>cat /etc/group | grep 1019</strong>
robot:x:1019:</pre>
4. Make sys_admin, web_admin, and db_admin groups. Identify their GIDs.
<pre># <strong>groupadd sys_admin</strong>
# <strong>groupadd web_admin</strong>
# <strong>groupadd db_admin</strong>
# <strong>cat /etc/group | grep admin</strong>
sys_admin:x:1020:
web_admin:x:1021:
db_admin:x:1022:</pre>
5. Make user account called pluto with UID 1035 and set sys_admin as primary group. Set web_admin and db_admin as secondary groups.
<pre># <strong>useradd -u 1035 -g 1020 -G web_admin,db_admin pluto</strong>
# <strong>id pluto</strong>
uid=1035(pluto) gid=1020(sys_admin) groups=1020(sys_admin),1021(web_admin),1022(db_admin)</pre>
6. Delete robot and pluto user accounts and sys_admin, web_admin, and db_admin groups previously made.
<pre># <strong>userdel -r dave</strong>
# <strong>userdel -r pluto</strong>
# <strong>groupdel sys_admin</strong>
# <strong>groupdel web_admin</strong>
# <strong>groupdel db_admin</strong></pre>
7. Run ls -l /etc/passwd /etc/group /etc/shadow /etc/gshadow and describe output related to file permissions. Which file is shadowed for security? Assume shadow passwords are being used.
<pre># <strong>ls -l /etc/passwd /etc/group /etc/shadow /etc/gshadow</strong>
-rw-r--r-- 1 root root    853 mag  1 08:00 /etc/group
-rw-r----- 1 root shadow 1203 mag  1 08:00 /etc/gshadow
-rw-r--r-- 1 root root   1354 mag  1 08:00 /etc/passwd
-rw-r----- 1 root shadow 1563 mag  1 08:00 /etc/shadow</pre>
* /etc/passwd and /etc/group are readable by all so they are shadowed for security. You will see x in the second field of these files due to encrypted passwords for user/groups being kept in /etc/shadow and /etc/gshadow.
8. Run ls -l /usr/bin/passwd. What special bit is set and what's the meaning?
<pre># <strong>ls -l /usr/bin/passwd</strong>
-rwsr-xr-x 1 root root 42096 mag 17  2015 /usr/bin/passwd</pre>
* Has SUID bit set(4th character of line),means command executed with root privileges. Allows regular users to change their passwords.