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
* 
***
## Switch Users and Expand Privilege
* 
***
## Access Control Files
* 
***
## /etc/passwd
* 
***
## /etc/group
* 
***
## /etc/shadow
* 
***

## Check for Understanding Questions
1. 
2.
3.  
4. 
5.  
***
## Exploring Exercises
1. 
2.
3.  
4. 
5.
6. 
7.  
***