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
*  Like repeating ls command in every subdirectory. Important in copying or removing directories.
<pre>$ <strong>ls ~</strong>
Documents</pre>
* ls so far can't tell us contents of subdirectores. tree not core utility and not always available.
* Compare tree and ls -R outputs:
<pre>$ <strong>tree /home/user</strong>
user
└── Documents
    ├── Mission-Statement
    └── Reports
        └── report2021.txt

$ <strong>ls -R ~</strong>
/home/user/:
Documents

/home/user/Documents:
Mission-Statement
Reports

/home/user/Documents/Reports:
report2021.txt</pre>
* Recursion gives longer list of files.
***
## Check for Understanding
1. Use file structure to answer questions:
<pre>/
├── etc/
│&nbsp;&nbsp; ├── network/
│&nbsp;&nbsp; │&nbsp;&nbsp; └── interfaces/
│&nbsp;&nbsp; ├── systemd/
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── resolved.conf
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── system/
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── system.conf
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── user/
│&nbsp;&nbsp; │&nbsp;&nbsp; └── user.conf
│&nbsp;&nbsp; └── udev/
│&nbsp;&nbsp;     ├── rules.d
│&nbsp;&nbsp;     └── udev.conf
└── home/
    ├── lost+found/
    ├── user/
    │   └── Documents/
    └── bob/
        └── Music/</pre>
* How can you get to network directory regardless of current location?
* How can user get into their Documents from /etc/udev using the shortest path?
* How can user get into bob's Music directory using the shortest path?
2. Think about output of ls -lh for questions:
<pre>drwxrwxrwx  5 eric eric  4.0K Apr 26  2011 China/
-rwxrwxrwx  1 bill bill  1.5M Jul 18  2011 img_0066.jpg
-rwxrwxrwx  1 bill bill  1.5M Jul 18  2011 img_0067.jpg
-rwxrwxrwx  1 bill bill  1.6M Jul 18  2011 img_0074.jpg
-rwxrwxrwx  1 bill bill  1.8M Jul 18  2011 img_0075.jpg
-rwxrwxrwx  1 bill bill   46K Jul 18  2011 scary.jpg
-rwxrwxrwx  1 bill bill  469K Jan 29  2018 Screenshot from 2017-08-13 21-22-24.png
-rwxrwxrwx  1 bill bill  498K Jan 29  2018 Screenshot from 2017-08-14 21-18-07.png
-rwxrwxrwx  1 bill bill  211K Jan 29  2018 Screenshot from 2018-01-06 23-29-30.png
-rwxrwxrwx  1 bill bill  150K Jul 18  2011 tobermory.jpg
drwxrwxrwx  6 bill bill  4.0K Apr 26  2011 Tokyo/
-rwxrwxrwx  1 bill bill  1.4M Jul 18  2011 Toronto 081.jpg
-rwxrwxrwx  1 bill bill  1.4M Jul 18  2011 Toronto 085.jpg
-rwxrwxrwx  1 bill bill  944K Jul 18  2011 Toronto 152.jpg
-rwxrwxrwx  1 bill bill  728K Jul 18  2011 Toronto 173.jpg
drwxrwxrwx  2 bill bill  4.0K Jun  5  2016 Wallpapers/</pre>
* What file will be first when you run ls -lrS?
* What will you see as output ls -ad */?
 
***

## Exploration Questions
1. Run ls -lh in a directory with subdirectories. Do file sizes seem correct? Do the represent the contents of all files?
2. Try du -h and describe the output.
3. On many systems ll is alias for ls -l. Why are aliases helpful?
***
## Check for Understanding Answers
1. Use file structure to answer questions:
<pre>/
├── etc/
│&nbsp;&nbsp; ├── network/
│&nbsp;&nbsp; │&nbsp;&nbsp; └── interfaces/
│&nbsp;&nbsp; ├── systemd/
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── resolved.conf
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── system/
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── system.conf
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── user/
│&nbsp;&nbsp; │&nbsp;&nbsp; └── user.conf
│&nbsp;&nbsp; └── udev/
│&nbsp;&nbsp;     ├── rules.d
│&nbsp;&nbsp;     └── udev.conf
└── home/
    ├── lost+found/
    ├── user/
    │   └── Documents/
    └── bob/
        └── Music/</pre>
* How can you get to network directory regardless of current location? cd /etc/network
* How can user get into their Documents from /etc/udev using the shortest path? cd ~/Documents
* How can user get into bob's Music directory using the shortest path? cd ~bob/Music
2. Think about output of ls -lh for questions:
<pre>drwxrwxrwx  5 eric eric  4.0K Apr 26  2011 China/
-rwxrwxrwx  1 bill bill  1.5M Jul 18  2011 img_0066.jpg
-rwxrwxrwx  1 bill bill  1.5M Jul 18  2011 img_0067.jpg
-rwxrwxrwx  1 bill bill  1.6M Jul 18  2011 img_0074.jpg
-rwxrwxrwx  1 bill bill  1.8M Jul 18  2011 img_0075.jpg
-rwxrwxrwx  1 bill bill   46K Jul 18  2011 scary.jpg
-rwxrwxrwx  1 bill bill  469K Jan 29  2018 Screenshot from 2017-08-13 21-22-24.png
-rwxrwxrwx  1 bill bill  498K Jan 29  2018 Screenshot from 2017-08-14 21-18-07.png
-rwxrwxrwx  1 bill bill  211K Jan 29  2018 Screenshot from 2018-01-06 23-29-30.png
-rwxrwxrwx  1 bill bill  150K Jul 18  2011 tobermory.jpg
drwxrwxrwx  6 bill bill  4.0K Apr 26  2011 Tokyo/
-rwxrwxrwx  1 bill bill  1.4M Jul 18  2011 Toronto 081.jpg
-rwxrwxrwx  1 bill bill  1.4M Jul 18  2011 Toronto 085.jpg
-rwxrwxrwx  1 bill bill  944K Jul 18  2011 Toronto 152.jpg
-rwxrwxrwx  1 bill bill  728K Jul 18  2011 Toronto 173.jpg
drwxrwxrwx  2 bill bill  4.0K Jun  5  2016 Wallpapers/</pre>
* What file will be first when you run ls -lrS?
* 3 folders are all 4.0K which are the smallest. ls sorts directory alphabetically. scary.jpg
* What will you see as output ls -ad */?
* Display subdirectories with hidden subdirectories.
***

## Exploration Answers
1. Run ls -lh in a directory with subdirectories. Do file sizes seem correct? Do the represent the contents of all files?
* No. Directories have a listed file size of 4096 bytes. Directories here are abstract: don't exist as tree structure on disk. You are seeing a link to a list of files. The links sizes are 4096 bytes.
2. Try du -h and describe the output.
* The command will create a list of all files and directories and give size of each. 
* du -s shows file size of every file, directory, and subdirectory in a specific location
3. On many systems ll is alias for ls -l. Why are aliases helpful?
* Aliases simplify common commands. You can create own.