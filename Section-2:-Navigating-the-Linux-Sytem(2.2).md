# [https://learning.lpi.org/en/learning-materials/010-160/2/2.2/2.2_01/](Help with command line)
## Intro
* Documentation is important for understanding command line.
* Directory **/user/share/doc/** houses most of the documentation.
* Help can be obtained using  **help, man, info**.
* Locating files is done by using **locate**.
***

## Built-in Help
*** Most commands **show **instructions about usage** when **--help** parameter is used.
* Instructions usually short.
***

## Man pages
* Manual(**man**) page normally installed with software. Use **man** command.
* Use man as argument before another command.  **$ man mkdir**
* Push **up/down keys** or **space bar** to go through man pages. **Exit** with **Q**
* Every page divided into at most 11 sections.
1. NAME-Command name and brief description
2. SYNOPSIS-Describes command’s syntax
3. DESCRIPTION-Describes effects of the command
4. OPTIONS-All options
5. ARGUMENTS=All arguments
6. FILES-help files
7. EXAMPLES-sample of command line
8. SEE ALSO-Cross-references related topics
9. DIAGNOSTICS-Warning/Error messages
10. COPYRIGHT-Author(s) of command
11. BUGS-limitations of command
* Pages arranged in 8 categories.
1. User command
2. System calls
3. Functions of C library
4. Drivers and device files
5. Configuration files/file formats
6. Games
7. Miscellaneous
8. System Administrator commands
9. Kernel functions(not standard)
* Man pages match one section. Sections can have man pages with same name.
* Command passwd is user command(passwd 1)/configuration(passwd 5) for /etc/passwd.
* Man uses less command internally to show content. 
* **Forward search **with **/(word)** Starts from current place.
* **Backward **search with **?(word)**. Higlights all matches and goes to 1st match.
* Use **N** on either to go to **next match**. **Press H** to see menu with all info displayed.

***
## Info Pages
* Normally **better detailed** than **man pages** and **resemble web pages**.
* For example, use **$ info mkdir**.
* For info page, **info** reads file **structured into nodes** within a tree.
* **Node** has **simple topic** and **info command** has **hyperlinks** to **help move** from **one to another**.
* Place **cursor** on leading **asterisks** to **access link**.
* **Press ?** to find out **how** to **navigate info pages**.
***
## The /usr/share/doc/ directory
* **Has directory** for **most installed packages on system**.
* **Directory name** is normally **name of package** and version.
* **Directories** have **README/readme.txt file** which have** package's basic docs**.
* Can **also** contain **changelog**, h**istory** of **program in detail** or **configuration files examples** for a **certain package**.
* Files can be read with any text editor.
***
## The locate Command
* The fastest way to locate files is using **locate** command.
* **Looks** within** database** and **outputs** **each name** that **matches** a string.
<pre>$ <strong>locate note</strong>
/lib/udev/keymaps/zepto-znote
/usr/bin/zipnote
/usr/share/doc/initramfs-tools/maintainer-notes.html
/usr/share/man/man1/zipnote.1.gz</pre>
* Locate **supports** using **wildcards and regex**.
* **Default** sees** pattern surrounded** by **asterisks**. locate THING= locate *THING*
* **Database managed** by **updatedb** which runs periodically. Root can run anytime.
***
## The find Command
* Command **recursively searches** a **directory tree** and **subdirectories**.
* Has **no database **but **supports wildcards** and **regex**.
* Needs at minimum the path it should search. 
* Expression can be added to give filter criteria.
* Example **-name** expression looks for files with a certain name:
<pre>~$ <strong>cd Documents</strong>
~/Documents
$ <strong>find . -name linuxfun.pdf</strong>
./linuxfun.pdf
~/Documents
$ <strong>find ~ -name linuxfun.pdf</strong>
/home/bob/Documents/linuxfun.pdf</pre>
* First **find** **looks **for file in **Documents directory**. (.)
* Second **searches** user's **home directory**. (~)
***

## Check for Understanding
1. Use man command to understand each command:
* ls-show contents
* cat-
* cut-
* cd-
* cp-
* mv-
* mkdir-
* touch-
* wc-
* passwd-
* rm-
* rmdir-
* more-
* less-
* whereis-
* head-
* tail-
* sort-
* tr-
* chmod-
* grep-
2. Open ls info to identify MENU?
* What are the options?
* Find option for sorting output by modification time.
3. Show path of first 3 README files. Use man to identify correct option for locate.
4. Create test file in home directory. Find absolute path with locate.
5. Did you immediately find it? What did you do for locate to find it?
6. Look for test file using find. What syntax was used and what's the absolute path?
***
## Exploration Questions
1. Which command lacks a man page and why?
2. Create the file tree below:
<pre>User
├── Documents
|   ├──Hello
|   |   ├──hey2
|   |   ├──helloa
|   |   └──ola5
|   └──World
|       └──earth9
├── Downloads
|   ├──Music
|   └──Songs
|       ├──collection1
|       └──collection2
├── Test
|   └── passa
└── test</pre>
3. Show current working directory and subfolders.
4. Look in tree for files that end with a number.
5. Remove entire tree with one command. 
***
## Check for Understanding Answers
1. Use man command to understand each command:
* ls-show contents
* cat-concatenate or view text files
* cut-remove text file section
* cd-change directory
* cp-copy file
* mv-move file or rename
* mkdir-create directory
* touch-create file or change existing file's modified time/date
* wc-count words,lines, or bytes of file
* passwd-change user password
* rm-delete file
* rmdir-delete directory
* more-view text files one per screen
* less-view text files with scrolling a line or page at a time
* whereis-display file path to a program and related manual files.
* head-show first lines of file
* tail-show last lines of file
* sort-order file by numbers or alphabetically
* tr-translate/remove characters in file
* chmod-change file permissions
* grep-look within file
2. Open ls info to identify MENU?
* What are the options?
  * listed files
  * information listed
  * sorting output
  * details on version sort
  * general output format
  * format file timestamps
  * format file names
* Find option for sorting output by modification time.
  * **-t **or **--sort=time**
3. Show path of first 3 README files. Use man to identify correct option for locate.
<pre>$ <strong>locate -l 3 README</strong>
/etc/alternatives/README
/etc/init.d/README
/etc/rc0.d/README</pre>
4. Create test file in home directory. Find absolute path with locate.
<pre>$ <strong>touch test</strong>
$ <strong>locate test</strong>
/home/user/test</pre>
5. Did you immediately find it? What did you do for locate to find it?
* **$ sudo updatedb** There is no record because it was just created.
6. Look for test file using find. What syntax was used and what's the absolute path?
<pre>$ <strong>find ~ -name test</strong></pre>
<pre>$ <strong>find . -name test</strong>
/home/user/test</pre>
***
## Exploration Answers
1. Which command lacks a man page and why? The cd command is built-in shell command.
2. Create the file tree below:
<pre>User
├── Documents
|   ├──Hello
|   |   ├──hey2
|   |   ├──helloa
|   |   └──ola5
|   └──World
|       └──earth9
├── Downloads
|   ├──Music
|   └──Songs
|       ├──collection1
|       └──collection2
├── Test
|   └── passa
└── test</pre>
* Combo of mkdir and touch. 
3. Show present working directory and subfolders. **$ ls -R**
4. Look in tree for files that end with a number.
<pre>$ <strong>find ~ -name "*[0-9]"</strong>
$ <strong>locate "*[0-9]"</strong></pre>
5. Remove entire tree with one command. **$ rm -r Documents Downloads Test test**