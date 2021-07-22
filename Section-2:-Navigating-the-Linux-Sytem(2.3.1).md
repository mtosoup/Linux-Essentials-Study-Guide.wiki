# [https://learning.lpi.org/en/learning-materials/010-160/2/2.3/2.3_01/](Directories and Listing Files)
## Files/Directories
* Documentation is important for understanding command line.
* Directory **/user/share/doc/** houses most of the documentation.
* Help can be obtained using  **help, man, info**.
* Locating files is done by using **locate**.
***

## File/Directory Names
*** Most commands **show **instructions about usage** when **--help** parameter is used.
* Instructions usually short.
***
## Getting Current Location
* current location = **user@hostname ~/Documents/Reports $** means you are in Reports directory.
* pwd = print working directory:
<pre>user@hostname ~/Documents/Reports $ <strong>pwd</strong>
/home/user/Documents/Reports</pre>
* Relationships between directories represented with /.  home directory has user sub. user sub is Documents. Documents sub is Reports.
* Parent of home is root(/).
## Listing Contents of Directory
* ls command to list contents:
<pre>user@hostname ~/Documents/Reports $ <strong>ls</strong>
report2018.txt</pre>
***
## Change Current Directory
* cd command changes directory:
<pre>user@hostname ~ $ <strong>cd /home/user/Documents</strong>
user@hostname ~/Documents $ <strong>pwd</strong>
/home/user/Documents
user@hostname ~/Documents $ <strong>ls</strong>
Mission-Statement.txt Reports</pre>
* Above shows Mission-Statement.txt and subdirectory Reports only.
* Get into Reports below:
<pre>user@hostname ~/Documents $ <strong>cd Reports</strong>
user@hostname ~/Documents/Reports $ <strong>pwd</strong>
/home/user/Documents/Reports
user@hostname ~/Documents/Reports $ <strong>ls</strong>
report2018.txt</pre>
***
## Absolute/Relative Paths
* **pwd** always **prints absolute path**. Absolute path begins with /. Shows complete path.
<pre>/
└── home
    └── user
        └── Documents
            └── Reports</pre>
* absolute path has all the info to get to Reports from anywhere.
* **Relative paths are quicker** but have meaning only in relation to current location.
***
## Special Relative Paths
* Enter ls with -a flag to list all files and directories are listed include hidden:
<pre>user@hostname ~/Documents/Reports $ <strong>ls -a</strong>
.
..
report2018.txt</pre>
* Command shows two more results which are special paths. 
* **. = current location**(Reports)
* **.. = parent directory**(Documents)
* Relative path for parent directory:
<pre>user@hostname ~/Documents/Reports $ <strong>cd ..</strong>
user@hostname ~/Documents $ <strong>pwd</strong>
/home/user/Documents</pre>
* **cd easy** with **..** **versus absolute path**. Combine pattern to go up file tree fast:
<pre>user@hostname ~/Documents $ <strong>cd ../..</strong>
$ <strong>pwd</strong>
/home</pre>
***
## Check for Understanding
1. Tell if path is absolute or relative.
* /home/user/Downloads-      ../Reports-        /var-         docs-       /-
2. Directories end with / when tree invoked with -F option. Need elevated privileges to run tree command on root directory. Answer questions:
<pre>$ <strong>sudo tree -F /</strong>

/
├── etc/
│&nbsp;&nbsp; ├── network/
│&nbsp;&nbsp; │&nbsp;&nbsp; └── interfaces
│&nbsp;&nbsp; ├── systemd/
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── resolved.conf
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── system/
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── system.conf
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── user/
│&nbsp;&nbsp; │&nbsp;&nbsp; └── user.conf
│&nbsp;&nbsp; └── udev/
│&nbsp;&nbsp;     ├── rules.d/
│&nbsp;&nbsp;     └── udev.conf
└── home/
    ├── lost+found/
    └── user/
        └── Documents/

12 directories, 5 files</pre>
* Use structure to answer questions. User uses commands:
<pre>$ <strong>cd /etc/udev</strong>
$ <strong>ls -a</strong></pre>
* What is output of ls -a?
3. Use shortest command of each:
* Current location is /. Use command  to get to lost+found in home directory(example):  **$ cd home/lost+found**
* Current location is /. Use command to get to /etc/network/ directory.
* Current location is /home/user/Documents. Get to /etc/ directory.
* Current location is /etc/systemd/system/. Get to /home/user directory.
4. Look at commands:
<pre>$ <strong>pwd</strong>
/etc/udev/rules.d
$ <strong>cd ../../systemd/user</strong>
$ <strong>cd ..</strong>
$ <strong>pwd</strong></pre>
* What's output of last pwd?
***

## Exploring Exercises
1. Following commands entered:
<pre>$ <strong>mkdir "this is a test"</strong>
$ <strong>ls</strong>
this is a test</pre>
* How can you enter this directory using cd?
2. Type cd this and press TAB. What do you see?
3. Make a directory that uses \ character. Show name with ls and delete directory.
***
## Check for Understanding Answers
1. Tell if path is absolute or relative.
* /home/user/Downloads-absolute      ../Reports-relative        /var-absolute         docs-relative       /-absolute
2. Directories end with / when tree invoked with -F option. Need elevated privileges to run tree command on root directory. Answer questions:
<pre>$ <strong>sudo tree -F /</strong>

/
├── etc/
│&nbsp;&nbsp; ├── network/
│&nbsp;&nbsp; │&nbsp;&nbsp; └── interfaces
│&nbsp;&nbsp; ├── systemd/
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── resolved.conf
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── system/
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── system.conf
│&nbsp;&nbsp; │&nbsp;&nbsp; ├── user/
│&nbsp;&nbsp; │&nbsp;&nbsp; └── user.conf
│&nbsp;&nbsp; └── udev/
│&nbsp;&nbsp;     ├── rules.d/
│&nbsp;&nbsp;     └── udev.conf
└── home/
    ├── lost+found/
    └── user/
        └── Documents/

12 directories, 5 files</pre>
* Use structure to answer questions. User uses commands:
<pre>$ <strong>cd /etc/udev</strong>
$ <strong>ls -a</strong></pre>
* What is output of ls -a?  .  .. rules.d udev.conf
3. Use shortest command of each:
* Current location is /. Use command  to get to lost+found in home directory(example):  **$ cd home/lost+found**
* Current location is /. Use command to get to /etc/network/ directory. $ cd etc/network
* Current location is /home/user/Documents. Get to /etc/ directory.  $ cd /etc
* Current location is /etc/systemd/system/. Get to /home/user directory. $ cd /home/user
4. Look at commands:
<pre>$ <strong>pwd</strong>
/etc/udev/rules.d
$ <strong>cd ../../systemd/user</strong>
$ <strong>cd ..</strong>
$ <strong>pwd</strong></pre>
* What's output of last pwd?  /etc/systemd
***
## Exploring Answers
1. Following commands entered:
<pre>$ <strong>mkdir "this is a test"</strong>
$ <strong>ls</strong>
this is a test</pre>
* How can you enter this directory using cd?  $ cd this\ is\ a\ test
2. Type cd this and press TAB. What do you see? $ cd this\ is\ a\ test
3. Make a directory that uses \ character. Show name with ls and delete directory.
* Escape backslash using (\\) or use single or double quotes around directory name:
<pre>$ <strong>mkdir my\\dir</strong>
$ <strong>ls</strong>
'my\dir'
$ <strong>rmdir 'my\dir'</strong></pre>