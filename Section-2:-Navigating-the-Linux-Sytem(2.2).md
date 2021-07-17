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

2. Make environmental variable ORDER, using 1 of the 2 techniques above.
3. Show each of the variable names and their contents.
4. Tell the scopes of the previously made variables.
## Exploring Exercises
1. Make a local variable nr_files and assign number of lines found in the /etc/passwd file. Clue: Look into command wc and command substitution. Use "".
2. Make environment variable ME. Assign USER's value to it.
3. Append HOME's value to ME, including the : delimiter. Show contents of ME.
1. Using above data, make variable today and assign the date for 1 of the time zones.
1. Make another variable today1 and assign the system's date to it.
***
## Check for Understanding
1. Make local variable number. **$ day=5**
2. Make environmental variable ORDER, using 1 of the 2 techniques above. 
* **$ export ORDER=asc**  
<pre>$ <strong>ORDER=asc</strong>
$ <strong>export ORDER</strong></pre>
3. Show each of the variable names and their contents.
<pre>$ <strong>echo day</strong>
day
$ <strong>echo ORDER</strong>
ORDER
$ <strong>echo $number</strong>
5
$ <strong>echo $ORDER</strong>
asc</pre>
4. Tell the scopes of the previously made variables.
* Scope of day is in current subshell.  Scope of ORDER is in current system.
## Exploring Exercises
1. Make a local variable nr_files and assign number of lines found in the /etc/passwd file. Clue: Look into command wc and command substitution. Use "".
* **$ nr_files=`wc -l /etc/paswd`**
2. Make environment variable ME. Assign USER's value to it.
* **$ export ME=$USER**
3. Append HOME's value to ME, including the : delimiter. Show contents of ME.
<pre>$ <strong>ME=$ME:$HOME</strong>
$ <strong>echo $ME</strong>
user:/home/user</pre>
4. Using above data, make variable today and assign the date for 1 of the time zones.
<pre>$ <strong>today=$(TZ=GMT date)</strong>
$ <strong>echo $today</strong>
Fri 16 Jul 15:07:35 GMT 2021</pre>
<pre>$ <strong>today=$(TZ=EST date)</strong>
$ <strong>echo $today</strong>
Fri 16 Jul 10:07:35 EST 2021</pre>
5. Make another variable today1 and assign the system's date to it.
<pre>$ <strong>today1=$(date)</strong>
$ <strong>echo $today1</strong>
Fri 16 Jul 10:07:35 EST 2021</pre>