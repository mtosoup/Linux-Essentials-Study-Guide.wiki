# [Security and Identity User Types](https://learning.lpi.org/en/learning-materials/010-160/5/5.1/5.1_01/)

## Intro
* **Security** is designed **based** on **Unix access controls**.
* Modern LDEs and interfaces make creating and managing users easier.
* Assignment of access controls are frequently automatic on user login.
***
## Accounts
* A user must **first understand Linux user accounts** **before** comprehending **file access controls**(ownership and permissions).
* **User** has associated account with **username and password**, which tells **how and where** **user** can **interact with system**.
* **Boundaries** are **determined by** **privileges** and **access controls**.
***
## Identifiers(UID/GID)
* **References** to **account** are **User Identifiers**(UIDs) and * Group Identifiers(GIDs).
* Began as 16-bit integers, but now support 64-bit UIDs/GIDs.
* Same ID can be used for user and group because users and groups are counted independently.
* **User has** UID and **primary GID**.
* primary GID might be unique to one user and possibly not used by another user.
* The primary GID can be shared too.
* User can have multiple groups.
* **User assigned** to **group** with own **username **and **matching UID and GID **by **default**.
* **New user=linuxperson** **default group=linuxperson**
***
## Superuser
* **root=superuser account** with **UID 0** and **GID 0**
* superuser(**system administrator**) **full access** and **control** on system.
* **/root**= **superuser home directory** accessible by root user only.
***
## Standard User
* User account signals "regular" (**unprivileged**) or standard user account.
* Regular user accounts contain certain properties with particular exceptions:
    1. **1000**(4 digits) **starting number** for **UIDs**. **Old systems** might use **500** to start.
    2. **Home directory** normally **subdirectory of /home ** based on configuration.
    3. **Login shell**. **Bourne Again Shell(/bin/bash)** is normally **default**. 
* W/out valid shell user can't open interactive shell.
* /sbin/nologin used frequently as invalid shell.
* Above done on purpose if user won't have console or SSH access, for example, Secure FTP(sftp)access only.
***
## System Accounts
* Normally **pre-created** at **system installation**.
* Used for facilities, programs, and services **not run as superuser**.
* System accounts usual attributes:
    1. Normally **UIDs < 100**(2 digit) **or** **500-1000**(3 digit)
    2. **No home directory** **or** **directory** typically **outside of /home**.
    3. **/sbin/nologin** normally with seldom exceptions. Lacks valid login shell.
* System accounts won't login so no defined shell is need.
* **Processes owned** and **executed** by **system accounts** **forked** into **own environment** by **system management** **running system account**.
* **Accounts** normally are **limited** **or** have **no privileges**.
* System account with valid login shell=security issue.
***
## Service Accounts
*** Made when services are installed and configured**. Used for facilities, programs, and services not run by superuser.
* Location of **home directories** **not usually** in **/home**, if defined(service accounts more likely to have one), and no valid login shell.
* Service and system accounts differ on UID/GID.
* System account=UID/GID < 100(2 digit) or < 500-1000(3 digit)
* Service account=UID/GID > 1000(4+ digit), not "standard"/"regular" user account, account for services, with UID/GID > 1000(4+ digits)
* Distros exist with pre-reserved service accounts with UID<100, could be considered system accounts too.
* Fedora distros user for Apache Web server has UID/GID 48, a system account, even with home directory(normally at /usr/share/httpd or /var/www/html).
***
## Login Shells and Home Directories
* User can **change login shell** with **chsh** command.
* Command **runs in interactive mode **by default and shows **prompt asking for which shell to use**.
* Use **Full path to shell binary**:
<pre>$ <strong>chsh</strong>

Changing the login shell for bob
Enter the new value, or press ENTER for the default
	Login Shell [/bin/bash]: /usr/bin/zsh</pre>
* **Add -s to chsh followed by path to binary for non-interactive mode**:
* **$ chsh -s /usr/bin/zsh**
* **Majority of accounts** have **home directory** which is normally only location where user has **write access**(not file system areas).
* **Accounts might** be **configured w/out write access** to own home directory **for security purposes**.
***
## Getting Info on Users
* Users might have to change users and raise privileges for certain tasks.
* Users can list attributes and from command line.
* **Find current info on user with command id. Output changes based on login ID**:
<pre>$ <strong>id</strong>
uid=1024(bob) gid=1024(bob) 1024(bob),20(games),groups=10240(netusers),20480(netadmin) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023</pre>
* User(bob) identifiers explanations below:
  * 1024 = UID with username(login name) in parenthesis
  * 1024 = primaryGroup ID(GID) with groupname(common name) in parenthesis
  * Additional GIDs(groupnames) of user
* **See last login to system of user with command last**:
<pre>$ <strong>last</strong>
bob      pts/3        ::1              Fri Jun 14 04:28   still logged in
reboot   system boot  5.0.17-300.fc30. Fri Jun 14 04:03   still running
reboot   system boot  5.0.17-300.fc30. Wed Jun  5 14:32 - 15:19  (00:46)
reboot   system boot  5.0.17-300.fc30. Sat May 25 18:27 - 19:11  (00:43)
reboot   system boot  5.0.16-100.fc28. Sat May 25 16:44 - 17:06  (00:21)
reboot   system boot  5.0.9-100.fc28.x Sun May 12 14:32 - 14:46  (00:14)
root     tty2                          Fri May 10 21:55 - 21:55  (00:00)
	...</pre>
* **Column info may change, but notable entries are below**:
  * user(bob) logged in by network(psuedo TTY pts/3) and currently logged in
  * current boot time listed with kernel. 25 minutes before bob logged in.
  * superuser(root) logged in by virtual console(TTY tty2) in May.
* **Command lastb lists bad login attempts**. **Commands who and w list active logins**:
<pre>$ <strong>who</strong>
bob   pts/3        2019-06-14 04:28 (::1)

$ <strong>w</strong>
 05:43:41 up  1:40,  1 user,  load average: 0.25, 0.53, 0.51
USER     TTY        LOGIN@   IDLE   JCPU   PCPU WHAT
bob      pts/3     04:28    1:14m  0.04s  0.04s -bash</pre>
* Commands info overlap. One user(bob) is logged in with psuedo TTY device(pts/3) and login time 04:28.
* **w command lists more info**:
  * current time and time system has been up
  * number of users connected
  * load averages for 1,5,15 minutes
* **Additional info for each active user session**.
  * Select,total CPU usage times(IDLE, JCPU and PCPU)
  * current process(-bash). total CPU usage time of process is last item (PCPU)
* Commands w and who have more options for listing info.
***
## Switch Users and Expand Privilege
* Commands for **privilege escalation** are **su and sudo**. Always use su - to switch to superuser.
* su raises privileges to root, default user if no username. 
* Not good practice to switch to another user with su: users should login from another system, over network, or physical console or terminal on system.
<pre>bob ~$ <strong>su -</strong>
Password:
root ~#</pre>
* Enter superuser(root) password for **superuser shell**(**# at end of command prompt**).
* Password sharing is security risk, so little need for su command in modern Linux system.
* **$** symbol terminates prompt for **non-privileged user shell**.
* **Regular user session compromise leads to possible superuser password capture. Reason for "Switch User Do" (or "Superuser Do")**:
<pre>$ <strong>cat /sys/devices/virtual/dmi/id/board_serial</strong>
cat: /sys/devices/virtual/dmi/id/board_serial: Permission denied

$ <strong>sudo cat /sys/devices/virtual/dmi/id/board_serial</strong>
[sudo] password for bob:
/6789ABC/</pre>
* User tries to look up serial number of system board but permission is denied(info marked privileged).
* sudo lets user enter own password to verify. If authorized in sudoers configuration to run command with privilege, with options allowed, it works.
***
## Access Control Files
* Access controls found in /etc, where system configuration files should be kept.
* Readable by all system users, but writable by root (default setting).
* Main files connected to user accounts, attributes and access control:
* **/etc/passwd**-keeps basic info of users on system(**UID/GID, home directory, shell, etc.**). **No passwords**.
* **/etc/group**-keeps basic info of user groups on system(**groupname, GID, group members**).
* **/etc/shadow**-keeps **user passwords**. **Hashed** for security.
* **/etc/gshadow**-keeps detailed info on groups, has **hashed password granting temporary membership** of a group, list users who can be members of group, and **list** of **group administrator**.
* **Any user** can enter and **read** files **/etc/passwd** and **etc/group**(default). Only **root** can read **/etc/shadow** or **/etc/gshadow**.
* Files involved with basic privilege escalation. Only accessible by root user(default).
* /etc/sudoers-manages who can use sudo commands and how.
* /etc/sudoers.d-directory might have files supplementing setting on sudoers file.
***
## /etc/passwd
* Usually called "**password file**". Lines have multiple fields separated with (:). Normal syntax for line on file:
* **USERNAME:PASSWORD:UID:GID:GECOS:HOMEDIR:SHELL**
* USERNAME=username(login name), like root, noob, bob. 
* PASSWORD=legacy password hash location. Almost always x(means password is kept in /etc/shadow).
* UID=User ID, like 0 99, 1024.
* GID=Default Group ID like 0, 99, 1024.
* GECOS=CSV list of user info like name, location, phone number. Example: Bob Noob, 33 Reems Rd, 555.555.5555
* HOMEDIR=path to get to user's home directory, like /root, /home/bob, etc.
* SHELL=shell for user, like /bin/bash, /sbin/nologin, /bin/ksh, etc.
* Example shows user bob:
* **bob:x:1000:1000:Bob Noob,33 Reems Rd,555.555.5555:/home/bob:/bin/bash**
* **GECOS field has 3 or more comma separated fields(list of Comma Separated Values(CSV)). Fields are typically in following order**:
* **NAME,LOCATION,CONTACT**
* **NAME**=user's "**Full Name**", or "**Software Name**" in service account
* **LOCATION**=user's **physical location** in building, room number or contact department/person in case of service account.
* **CONTACT**=contact info like **home/work telephone number**.
* Added fields might include home number or email. Change info in GECOS with chfn command and answer questions. 
*  **No username after command name, you will change info for current user**:
<pre>$ <strong>chfn</strong>

Changing the user information for bob
Enter the new value, or press ENTER for the default
	Full Name: <strong>Bob Noob</strong>
	Room Number []: <strong>44</strong>
	Work Phone []: <strong>555.555.5555</strong>
	Home Phone []: <strong>555.555.5566</strong></pre>
***
## /etc/group
* Has fields always delimited by (:), keeping basic info on groups on system. Called the "group file". 
* Syntax for each line: **NAME:PASSWORD:GID:MEMBERS**
* **NAME**=group name, like root, users, bob, etc.
* **PASSWORD**=optional group password hash legacy location. Almost always x(means password(if defined) is kept in /etc/gshadow). 
* **GID**=Group ID, like 0, 99, 1024.
* MEMBERS=comma-separated list of usernames that are group members, like bready, bob.
* **Line with info on students group**:
* **students:x:1023:snoob,bob**
* **Users don't need** to be **included** in **members field** when **group is primary group of user**.
* Listing user is redundant(no change in functionality).
***
## /etc/shadow
* Table lists attributes kept in /etc/shadow(called "shadow file"). Fields delimited by (:).
* **Syntax for line in file**:
* **USERNAME:PASSWORD:LASTCHANGE:MINAGE:MAXAGE:WARN:INACTIVE:EXPDATE**
* **USERNAME**=username(same as /etc/passwd), like root, user, bob.
* **PASSWORD**=one-way hash of password, with preceding salt. Example: !!,  !$1$01234567$ABC..., $6$0123456789ABCDEF$012... .
* **LASTCHANGE**=last password change date in days since "epoch", like 17909.
* **MINAGE**=minimum password age in days
* **MAXAGE**=maximum password age in days
* **WARN**=warning period before password expiration, in days
* **INACTIVE**=maximum password age past expiration, in days
* **EXPDATE**=password expiration date, in days since "epoch".
* **Sample entry from /etc/shadow. INACTIVE/EXPDATE not defined**:
<pre>bob:$6$nP532JDDogQYZF8I$bjFNh9eT1xpb9/n6pmjlIwgu7hGjH/eytSdttbmVv0MlyTMFgBIXESFNUmTo9EGxxH1OT1HGQzR0so4n1npbE0:18064:0:99999:7:::</pre>
* "epoch" of POSIX system is midnight (0000), Universal Coordinate Time (UTC), on Thursday, January 1st, 1970. 
* Majority of POSIX dates/times are in seconds since "epoch", or in the case of /etc/shadow, days since "epoch".
* One-way hash makes sure password not stored in clear-text. Turn password into hash but(ideally) not possible to turn hash into password.
* Brute force method needed to hash all combos of password, until one matches.
* Linux systems alleviate issue of cracked password hash by using random "salt" on each password hash for user.
* Hash for user password on one system will normally not match another system even if password is the same.
* **Password might have various forms in /etc/shadow**:
* **!!**="disabled" account(no authentication possible), no hash stored.
* **!1234567$ABC…**​="disabled" account(because of initial exclamation mark), with prior hash function,hash salt/hash string stored.
* **123456789ABC12…**​="enabled" account, with hash function, hash salt/hash string are preceded and delimited by $. Hash salt must be 8-16 characters.
* **Examples of three most common**:
* **$1$01234567$ABC…​**=hash function of MD5 (1), with example hash length of eight.
* **$5$01234567ABCD12…**​=hash function of SHA256 (5), with example hash of twelve.
* **$6$1234567ABCD12…​ **=hash function of SHA512 (5), with example hash of twelve.
***

## Check for Understanding Questions
1. Look at output of id command:
<pre>$ <strong>id bob</strong>
uid=1000(bob) gid=1000(bob) groups=1000(bob),4(adm),5(tty),10(uucp),20(dialout),27(sudo),46(plugdev)</pre>
* Which files are UID and GID and Groups stored?
* Which file is user password stored?
2. What is default cryptography for local password storage on Linux system?
3. What type of account would have a UID less than 1000?  
4. What can you do to get list of active logins in your system and count them?
5. We got results of info about user bob using grep.
$ grep bob /etc/passwd
bob:x:1000:1000:Bob Noob,33 Reems Rd,555.555.5555,:/home/bob:/bin/ksh
* Fill in info using output about user bob.
* Username-      Password-          UID-      Primary GID-        GECOS-         Home Directory-             Shell-
***
## Exploring Exercises
1. Compare last to w and who. Give details missing from each command compared to each other.
2. Issue commands who andw -his.
* What info is excluded from output of w command with "no header"(-h) and 'short"(-s) options?
* Tell info added in output of w command with "ip address"(-i) option?
3. What file keeps one-way password hash for user? 
4. What file has list of groups that a user account is a member? Use logic to obtain a list of groups that a user account is a member?
5. What files are not readable by regular, unprivileged users by default?
6. Change current user's login shell to Korn Shell(/usr/bin/ksh) in non-interactive mode?
7. Explain reason of root user home directory not being in /home directory. 
***

## Check for Understanding Answers
1. Look at output of id command:
<pre>$ <strong>id bob</strong>
uid=1000(bob) gid=1000(bob) groups=1000(bob),4(adm),5(tty),10(uucp),20(dialout),27(sudo),46(plugdev)</pre>
* Which files are UID and GID and Groups stored?
* **UID/GID-/etc/passwd**   **Groups-/etc/group**
* Which file is user password stored?
* **hashed user password-/etc/shadow**
2. What is default cryptography for local password storage on Linux system? **one-way hash **
3. What type of account would have a UID less than 1000? **Generally system accounts **
4. What can you do to get list of active logins in your system and count them?
* **w command **
5. We got results of info about user bob using grep.
$ grep bob /etc/passwd
bob:x:1000:1000:Bob Noob,33 Reems Rd,555.555.5555,:/home/bob:/bin/ksh
* Fill in info using output about user bob.
* **Username-bob Password-x   UID-1000  Primary GID-1000  GECOS-Bob Noob,33 Reems Rd,555.555.5555 Home Directory-/home/bob  Shell-/bin/ksh**
***
## Exploring Answers
1. Compare last to w and who. Give details missing from each command compared to each other.
* **w and who list current users logged in system. last lists users that have disconnected. w lists system usage, who doesn't list usage.**
2. Issue commands who and w -his.
* What info is excluded from output of w command with "no header"(-h) and 'short"(-s) options?
* **header not printed(useful for parsing), login time and select CPU info not listed.**
* Tell info added in output of w command with "ip address"(-i) option?
* **Prints IP address**. w option better matches output of last command.
3. What file keeps one-way password hash for user? **/etc/shadow**
4. What file has list of groups that a user account is a member? Use logic to obtain a list of groups that a user account is a member?
* **/etc/group** has CSV list of usernames in **last field, "members", **of any line for group. 
* **Line** in **/etc/group** file where **user listed in "members"** means **user is member of group**(with correctly formatted CSV).
* user's **primary group membership** in **/etc/passwd** will have **matching entry** in **/etc/group** for **group name and GID**.
5. What files are not readable by regular, unprivileged users by default? **/etc/shadow /etc/sudoers**
6. Change current user's login shell to Korn Shell(/usr/bin/ksh) in non-interactive mode? **$ chsh -s /usr/bin/ksh**
7. Explain reason of root user home directory not being in /home directory. 
* root needed to troubleshoot and fix errors including file system issues of /home directory. root should be functional even when /home is not available.