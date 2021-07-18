# [https://learning.lpi.org/en/learning-materials/010-160/2/2.3/2.3_02/](Directories and Listing Files)
## Intro
* Linux systems allow you to create multiple users on one system.
***

## Home Directories
* Normal Linux file system:
<pre>$ <strong>tree -L 1 /</strong>
/
├── bin
├── boot
├── cdrom
├── dev
├── etc
├── home
├── lib
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var</pre>
* Find these directories on the majority of Linux systems.
* User can find **ls **inside **/bin**, **modify configuration** in * /etc, view **system logs** in **/var**.
* Filesystem Hierarchy Standard(**FHS**) **defines location** of **files/directories**.
* Changes in **root** need **administrator permission** and changes to root filesystem affect all.
* Look at /home directory:
<pre>$ <strong>tree -L 1 /home</strong>
/home
├── user
├── bob
└── jill</pre>
* **Users** can **create/modify** directories/files **without affecting other** users.
* Examine file structure below:
<pre>$ <strong>tree /home/user</strong>
user
└── Documents
    ├── Mission-Statement
    └── Reports
        └── report2021.txt</pre>
* Actual filesystem might appear like below:
<pre>$ <strong>tree /home</strong>
/home
├── user
│&nbsp;&nbsp; └── Documents
│&nbsp;&nbsp;     ├── Mission-Statement
│&nbsp;&nbsp;     └── Reports
│&nbsp;&nbsp;         └── report2021.txt
├── bob
│&nbsp;&nbsp; ├── Documents
│&nbsp;&nbsp; │&nbsp;&nbsp; └── presentation-for-clients.odp
│&nbsp;&nbsp; └── Music</pre>
* View **/home** like a **office building**. **Users** have **own office** in building. 
* **Utilities/maintenance** of building is **done by** the superintendent **root user**.
***

## Special Relative Path for Home
* Command prompt when starting new terminal session:  **$ user@hostname ~ $**
* ~ = home directory
* Linux like office building with many users located in /home.
* Every user individual will be different. See how **su** command is used to **switch user**.
<pre>user@hostname ~ $ <strong>pwd</strong>
/home/user
user@hostname ~ $ <strong>su - bob</strong>
Password:
bob@hostname ~ $ <strong>pwd</strong>
/home/bob</pre>
* ~ meaning changes with user. Bob's absolute path of ~ is /home/bob. Lara's path of ~ is /home/lara.

***
## Relative to Home File Paths
*** Users begin session** in **home** directory. 
* Below user goes into Documents/Reports subdirectory.
* cd ~ command return to where you started. Look below:
<pre>$ <strong>ls</strong>
Documents
$ <strong>cd Documents</strong>
$ <strong>ls</strong>
Mission-Statement
Reports
$ <strong>cd Reports</strong>
$ <strong>ls</strong>
report2021.txt
$ <strong>cd ~</strong>
$ <strong>ls</strong>
Documents</pre>
* Use **cd **command without arguments:
<pre>$ <strong>cd Documents/Reports</strong>
$ <strong>pwd</strong>
/home/user/Documents/Reports
$ <strong>cd</strong>
$ <strong>pwd</strong>
/home/user</pre>
* Specify home directories of other users below:
<pre>$ <strong>ls ~bob</strong>
Documents
Music</pre>
* Imagine bob wants to see reports2021.text in user's home and bob has permission:
* **$ less ~user/Documents/Reports/report2021.txt**
***

## Hidden Files/Directories
*  The ls option to **list all files/directories** including **hidden** is **-a**:
<pre>$ <strong>ls -a ~</strong>
.
..
.bash_history
.bash_logout
.bash-profile
.bashrc
Documents</pre>
* Hidden files begin with (.). A user's home directory will have hidden files.
* Files set specific configuration settings.
***
## Long List Option
* The command and option **ls -l** makes long list:
<pre>$ <strong>ls -l</strong>
-rw-r--r-- 1 user staff      3606 Jan 13  2021 report2021.txt</pre>
* -rw-r-r-- = file type and permissions of file. Regular files start with - and directory wit d.
* 1 = num of links to file
* user staff = ownership of file. user = owner File is part of staff group.
* 3606 = size file in bytes
* Jan 13 2021 = time stamp of last modification
* report2021.txt = filename
***
## Additional ls Options
* Many uses for ls command with options below:
1. ls -lh = longlist and human readable file sizes gives M for megabytes/K for kilobytes.
1. ls -d */ = -d list directories only. */ shows only subdirectories and no files.
3. ls -lt = longlist with sort by modification time. Recent changes appear first. Can reverse.
4. ls -lrt = longlist with modification time. -r reverses sort. Oldest changes first. 
*  Sort files by access time or status time too.
5. ls -lX = longlist with sort by file eXtension. Example .txt or .jpg grouped together.  
6. ls -S = -S sort by file size. Biggest to smallest. No subdirectory contents in sort. 
7. ls -R = -R show recursive list.
***
## Recursion in Bash
* 
***
## Check for Understanding
1. 
2. 
3. 
4. 
***

## Exploration Questions
1. 
2. 
3. 
***