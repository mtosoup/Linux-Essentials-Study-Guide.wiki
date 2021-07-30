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
* 
***
## System Accounts
* 
***
## Service Accounts
* 
***
## Login Shells and Home Directories
* 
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