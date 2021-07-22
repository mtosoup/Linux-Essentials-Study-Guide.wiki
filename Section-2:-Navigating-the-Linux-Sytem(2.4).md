# [https://learning.lpi.org/en/learning-materials/010-160/2/2.4/2.4_01/](Create, Move, and Delete Files)

## Intro
* File = collection of data with attributes and name.
* Directory = special file to organize files.
* Files best managed by command line due to speed and easiness. 
***

## Case Sensitivity
* File/Directory names are case sensitive. Example commands below:
<pre>$ <strong>cd /</strong>
$ <strong>ls</strong>
bin   dev  home  lib64  mnt  proc  run   srv  tmp  var
boot  etc  lib   media  opt  root  sbin  sys  usr
$ <strong>cd ETC</strong>
bash: cd: ETC: No such file or directory
$ <strong>pwd</strong>
/
$ <strong>cd etc</strong>
$ <strong>pwd</strong>
/etc</pre>
* See current directory with **pwd**. /ETC change ineffective = no directory. /etc change works = directory exists.
***

## Making Directories
* Make directory with **mkdir**.
* Make new directory inside home directory below:
<pre>$ <strong>cd ~</strong>
$ <strong>pwd</strong>
/home/user
$ <strong>ls</strong>
Desktop  Documents  Downloads
$ <strong>mkdir linux_essentials-2.4</strong>
$ <strong>ls</strong>
Desktop  Documents  Downloads  linux_essentials-2.4
$ <strong>cd linux_essentials-2.4</strong>
$ <strong>pwd</strong>
/home/bob/linux_essentials-2.4</pre>
* Return to a directory in the  home directory use **$ cd ~/name_of_dir**
* Add directory names separate by spaces to mkdir:
<pre>$ <strong>mkdir creating moving copying/files copying/directories deleting/directories deleting/files globs</strong>
mkdir: cannot create directory ‘copying/files’: No such file or directory
mkdir: cannot create directory ‘copying/directories’: No such file or directory
mkdir: cannot create directory ‘deleting/directories’: No such file or directory
mkdir: cannot create directory ‘deleting/files’: No such file or directory
$ <strong>ls</strong>
creating  globs  moving</pre>
* Only moving, globs, creating were made. copying and deleting directories don't exist.
* By default mkdir won't make directories inside a nonexistent directory.
* Use -p or --parents with mkdir to make parent directories if they don't exist.
* mkdir with -p below:
<pre>$ <strong>mkdir -p creating moving copying/files copying/directories deleting/directories deleting/files globs</strong></pre>
* See existing directories:
<pre>$ <strong>find</strong>
.
./creating
./moving
./globs
./copying
./copying/files
./copying/directories
./deleting
./deleting/directories
./deleting/files</pre>
* The **find** program looks for files/directories without options. 
* Illustrates a list of all files/directories/sub-directories of current directory.
***
## File Creation
* Make empty file with **touch** command. 
* Existing files content not changed with touch only modification timestamp.
* Command to create some files:
<pre>$ <strong>touch globs/question1 globs/question2012 globs/question23 globs/question13 globs/question14</strong>
$ <strong>touch globs/star10 globs/star1100 globs/star2002 globs/star2013</strong></pre>
* Verify files are in globs directory:
<pre>$ <strong>cd globs</strong>
$ <strong>ls</strong>
question1   question14    question23  star1100  star2013
question13  question2012  star10      star2002</pre>
* ** View contents** of text file with **cat**: **$ cat question14**
* Use **echo** with **>** to make text files:
<pre>$ <strong>echo bye &gt; question15</strong>
$ <strong>cat question15</strong>
bye</pre>
* **Show** text with **echo**. **Write output** to a specific file with **>**.
***
## Change File Name
* Use **mv** command to move and rename files.
* Set working directory to **moving** directory: **$ cd ~/linux_essentials-2.4/moving**
* Make files for practice:
<pre>$ <strong>touch file1 file22</strong>
$ <strong>echo file3 &gt; file3</strong>
$ <strong>echo file4 &gt; file4</strong>
$ <strong>ls</strong>
file1  file22  file3  file4</pre>
* Say file22 should be file2. Fix with mv. Rename rule = **first current second new**:
<pre>$ <strong>mv file22 file2</strong>
$ <strong>ls</strong>
file1  file2  file3  file4</pre>
* Rename file to name of existing file will overwrite. Look below:
<pre>$ <strong>cat file3</strong>
file3
$ <strong>cat file4</strong>
file4
$ <strong>mv file4 file3</strong>
$ <strong>cat file3</strong>
file4
$ <strong>ls</strong>
file1  file2  file3</pre>
* Contents of file3 is file4 now. The -i option prompts if you are going to overwrite:
<pre>$ <strong>touch file4 file5</strong>
$ <strong>mv -i file4 file3</strong>
mv: overwrite ‘file3’? <strong>y</strong></pre>
***
## Move Files
* Use mv to files between directories. Make a few directories to move files:
<pre>$ <strong>cd ~/linux_essentials-2.4/moving</strong>
$ <strong>mkdir dir1 dir2</strong>
$ <strong>ls</strong>
dir1  dir2  file1  file2  file3  file5</pre>
* Move file1 into dir1:
<pre>$ <strong>mv file1 dir1</strong>
$ <strong>ls</strong>
dir1  dir2  file2  file3  file5
$ <strong>ls dir1</strong>
file1</pre>
* Last argument to mv is directory = files moved in. Many files moved in single mv:
<pre>$ <strong>mv file2 file3 dir2</strong>
$ <strong>ls</strong>
dir1  dir2  file5
$ <strong>ls dir2</strong>
file2  file3</pre>
* Use mv to move/rename directories. Rename dir1 to dir3:
<pre>$ <strong>ls</strong>
dir1  dir2  file5
$ <strong>ls dir1</strong>
file1
$ <strong>mv dir1 dir3</strong>
$ <strong>ls</strong>
dir2  dir3  file5
$ <strong>ls dir3</strong>
file1</pre>
***
## Delete Files and Directories
* Delete files/directories with **rm** command. Delete directories with **rmdir**.
* Remove file5 from moving directory:
<pre>$ <strong>cd ~/linux_essentials-2.4/moving</strong>
$ <strong>ls</strong>
dir2  dir3  file5
$ <strong>rmdir file5</strong>
rmdir: failed to remove ‘file5’: Not a directory
$ <strong>rm file5</strong>
$ <strong>ls</strong>
dir2  dir3</pre>
* Have to use rm to delete file rmdir only works with empty directories.
* Remove the deleting directory:
<pre>$ <strong>cd ~/linux_essentials-2.4/</strong>
$ <strong>ls</strong>
copying  creating  deleting  globs  moving
$ <strong>rmdir deleting</strong>
rmdir: failed to remove ‘deleting’: Directory not empty
$ <strong>ls -l deleting</strong>
total 0
drwxrwxr-x. 2 bob bob 6 Mar 26 14:58 directories
drwxrwxr-x. 2 bob bob 6 Mar 26 14:58 files</pre>
* Can't delete a non-empty directory with rmdir. Remove empty subdirectory of deleting:
<pre>$ <strong>ls -a deleting/files</strong>
.  ..
$ <strong>rmdir deleting/files</strong>
$ <strong>ls -l deleting</strong>
directories</pre>
* Removing big amounts of files/deep directory structures is not difficult.
* Delete everything with **rm -r**(be cautious):
<pre>$ <strong>ls</strong>
copying  creating  deleting  globs  moving
$ <strong>rm deleting</strong>
rm: cannot remove ‘deleting’: Is a directory
$ <strong>ls -l deleting</strong>
total 0
drwxrwxr-x. 2 emma emma 6 Mar 26 14:58 directories
$ <strong>rm -r deleting</strong>
$ <strong>ls</strong>
copying  creating  globs  moving</pre>
* Use **rm -ri** for safety:
$ find
.
./creating
./moving
./moving/dir2
./moving/dir2/file2
./moving/dir2/file3
./moving/dir3
./moving/dir3/file1
./globs
./globs/question1
./globs/question2012
./globs/question23
./globs/question13
./globs/question14
./globs/star10
./globs/star1100
./globs/star2002
./globs/star2013
./globs/question15
./copying
./copying/files
./copying/directories
$ rm -ri moving
rm: descend into directory ‘moving’? y
rm: descend into directory ‘moving/dir2’? y
rm: remove regular empty file ‘moving/dir2/file2’? y
rm: remove regular empty file ‘moving/dir2/file3’? y
rm: remove directory ‘moving/dir2’? y
rm: descend into directory ‘moving/dir3’? y
rm: remove regular empty file ‘moving/dir3/file1’? y
rm: remove directory ‘moving/dir3’? y
rm: remove directory ‘moving’? y
***
## Copy Files and Directories
* ** Copy files/directores** with **cp** command. Copy files to copying directory:
<pre>$ <strong>cd ~/linux_essentials-2.4/copying</strong>
$ <strong>ls</strong>
directories  files
$ <strong>cp /etc/nsswitch.conf files/nsswitch.conf</strong>
$ <strong>cp /etc/issue /etc/hostname files</strong></pre>
* Last argument is directory. cp creates copy of previous arguments inside directory.
* Many files can be copy at once if target is a directory.
* Both operands are files and both exist cp overwrites second file with copy of first.
* Overwrite the issue file with hostname file:
<pre>$ <strong>cd ~/linux_essentials-2.4/copying/files</strong>
$ <strong>ls</strong>
hostname  issue  nsswitch.conf
$ <strong>cat hostname</strong>
mycomputer
$ <strong>cat issue</strong>
Debian GNU/Linux 9 \n \l
$ <strong>cp hostname issue</strong>
$ <strong>cat issue</strong>
mycomputer</pre>
* Make copy of files directory inside directories directory:
<pre>$ <strong>cd ~/linux_essentials-2.4/copying</strong>
$ <strong>cp files directories</strong>
cp: omitting directory ‘files’</pre>
* By default cp works on individual files. Use cp -r to copy directory and contents:
<pre>$ <strong>cp -r files directories</strong>
$ <strong>find</strong>
.
./files
./files/nsswitch.conf
./files/fstab
./files/hostname
./directories
./directories/files
./directories/files/nsswitch.conf
./directories/files/fstab
./directories/files/hostname</pre>
* When directory exists*, cp makes copy of source directory inside of it.
* If destination not already made cp makes and fill with contents of source directory:
<pre>$ <strong>cp -r files files2</strong>
$ <strong>find</strong>
.
./files
./files/nsswitch.conf
./files/fstab
./files/hostname
./directories
./directories/files
./directories/files/nsswitch.conf
./directories/files/fstab
./directories/files/hostname
./files2
./files2/nsswitch.conf
./files2/fstab
./files2/hostname</pre>
***
## Globbing
* Pattern match language used by shell to refer to groups of filenames match pattern.
* **PSIX.1-2017** shows **pattern matching characters**:
1. * = match any number of any character, includes no character
2. ? = match any one character
3. [] match a class of characters
* Normally Linux users specify many files with glob. Use command below:
<pre>$ <strong>cd ~/linux_essentials-2.4/globs</strong>
$ <strong>ls</strong>
question1   question14  question2012  star10    star2002
question13  question15  question23    star1100  star2013
$ <strong>ls star1</strong>*
star10  star1100
$ <strong>ls star</strong>*
star10  star1100  star2002  star2013
$ <strong>ls star2</strong>*
star2002  star2013
$ <strong>ls star2*2</strong>
star2002
$ <strong>ls star2013</strong>*
star2013</pre>
* Shell expands * to any number of anything. star* = anything starting with star.
* ls star* = look for files in current directory matching pattern: **$ ls star***:
* The equivalent is: **$ ls star10 star100 star2002 star2013**
* * means nothing to ls. Look below:
<pre>$ <strong>ls star\</strong>*
ls: cannot access star*: No such file or directory</pre>
* When you precede with \, you instruct shell not to interpret.
* ls has argument of star* instead of what glob star* expands.
* Try commands using ?:
<pre>$ <strong>ls</strong>
question1   question14  question2012  star10    star2002
question13  question15  question23    star1100  star2013
$ <strong>ls question?</strong>
question1
$ <strong>ls question1?</strong>
question13  question14  question15
$ <strong>ls question?3</strong>
question13  question23
$ <strong>ls question13?</strong>
ls: cannot access question13?: No such file or directory</pre>
* [] match ranges or classes of characters. With globs [] use ^ instead of !.
* Create some file experiments:
<pre>$ <strong>mkdir brackets</strong>
$ <strong>cd brackets</strong>
$ <strong>touch file1 file2 file3 file4 filea fileb filec file5 file6 file7</strong></pre>
* Ranges for [] expressed with -:
<pre>$ <strong>ls</strong>
file1  file2  file3  file4  file5  file6  file7  filea  fileb  filec
$ <strong>ls file[1-2]</strong>
file1  file2
$ <strong>ls file[1-3]</strong>
file1  file2  file3</pre>
* Specify more than one range:
<pre>$ <strong>ls file[1-25-7]</strong>
file1  file2  file5  file6  file7
$ <strong>ls file[1-35-6a-c]</strong>
file1  file2  file3  file5  file6  filea  fileb  filec</pre>
* [] can match a specific set of characters:
<pre>$ <strong>ls file[1a5]</strong>
file1  file5  filea</pre>
* Use ^ at beginning to match all except certain characters:
<pre>$ <strong>ls file[^a]</strong>
file1  file2  file3  file4  file5  file6  file7  fileb  filec</pre>
* Use [:classname:] to match character class. Match digit class(numerals):
class="error" title="Start tag seen without seeing a doctype first. Expected “<!DOCTYPE html>”.">&lt;<span class="start-tag">pre</span>&gt;</span><span>$ </span><span>&lt;<span class="start-tag">strong</span>&gt;</span><span>ls file[[:digit:]]</span><span>&lt;/<span class="end-tag">strong</span>&gt;</span><span>
<span id="line2"></span>file1  file2  file3  file4  file5  file6  file7
<span id="line3"></span>$ </span><span>&lt;<span class="start-tag">strong</span>&gt;</span><span>touch file1a file11</span><span>&lt;/<span class="end-tag">strong</span>&gt;</span><span>
<span id="line4"></span>$ </span><span>&lt;<span class="start-tag">strong</span>&gt;</span><span>ls file[[:digit:]a]</span><span>&lt;/<span class="end-tag">strong</span>&gt;</span><span>
<span id="line5"></span>file1  file2  file3  file4  file5  file6  file7  filea
<span id="line6"></span>$ </span><span>&lt;<span class="start-tag">strong</span>&gt;</span><span>ls file[[:digit:]]a</span><span>&lt;/<span class="end-tag">strong</span>&gt;</span><span>
<span id="line7"></span>file1a</span><span>&lt;/<span class="end-tag">pre</span>&gt;</span><span></span></pre>
* Glob file[[:digit:]a] = file followed by digit or a.
* Character classes depend on current locale. POSIX requires following character classes for all locales:
* [:alnum:]=letters/numbers   [:alpha:]=upper/lowercase letters  [:blank:]=spaces/tabs
* [:cntrl:]=control characters(backspace,bell,escape,NAK) [:digit:]=numerals(0-9)  
* [:graph:]=graphic characters(all except ctrl and space character)  
* [:lower:]=lowercase(a-z) [:print:]=printable characters(alnum,punct, and space)
* [:punct:]=punctuation characters(!,&,") [:space:]=whitespace(tab,spaces,newlines)
* [:upper:]=uppercase(A-Z) [:xdigit:]=hexadecimal numerals(usually 0-9, a-f, A-F)
***
## Check for Understanding
1. Choose directories created by mkdir -p /tmp/outfiles/text/today /tmp/infiles/text/today using the following
<pre>$ <strong>pwd</strong>
/tmp
$ <strong>find</strong>
.
./outfiles
./outfiles/text</pre>
2. How does -v work in mkdir, rm, and cp?
3. What happens when attempting to copy 3 files on same command line to an existing file instead of a directory?
4. What is the result of using mv to move a directory inside itself?
5. What is the way to remove all files the start with old in your current directory?
6. What file will log_[a-z]_201?_*_01.txt match?
*  log_3_2017_Jan_01.txt-   log_+_2017_Feb_01.txt-  
*  log_b_2007_Mar_01.txt   log_f_201A_Wednesday_01.txt-
7. Make globs to match list of file names: doc100 doc200 doc301 doc401.
***

## Exploring Exercises
1. Use man page for cp to discover how to make copy of file and have permissions and modifications match original.
2. What's the purpose of rmdir -p? Explain how rmdir -p differs from rm -r.
3. NO EXECUTION: What will be the consequence of rm -ri /*?
4. What is another way to prevent mv from overwriting destination files besides -i?
5. What does cp -u do?
***

## Check for Understanding Answers
1. Choose directories created by mkdir -p /tmp/outfiles/text/today /tmp/infiles/text/today using the following
<pre>$ <strong>pwd</strong>
/tmp
$ <strong>find</strong>
.
./outfiles
./outfiles/text</pre>
* /tmp/outfiles/text/today, /tmp/infiles, /tmp/infiles/txt, /tmp/infiles/text/today
2. How does -v work in mkdir, rm, and cp?
* Usually -v turns on verbose output. Respective programs output what they are doing as it happens.
<pre>$ <strong>rm -v a b</strong>
removed 'a'
removed 'b'
$ <strong>mv -v a b</strong>
'a' -&gt; 'b'
$ <strong>cp -v b c</strong>
'b' -&gt; 'c'</pre>
3. What happens when attempting to copy 3 files on same command line to an existing file instead of a directory?
* cp will output error message:
<pre>$ <strong>touch a b c d</strong>
$ <strong>cp a b c d</strong>
cp: target 'd' is not a directory</pre>
4. What is the result of using mv to move a directory inside itself?
* Error message:
<pre>$ <strong>mv a a</strong>
mv: cannot move 'a' to a subdirectory of itself, 'a/a'</pre>
5. What is the way to remove all files the start with old in your current directory?
* glob old* with rm: **$ rm old***
6. What file will log_[a-z]_201?_*_01.txt match?
*  log_3_2017_Jan_01.txt-no   log_+_2017_Feb_01.txt-no  
*  log_b_2007_Mar_01.txt-almost   log_f_201A_Wednesday_01.txt-yes
<pre>$ <strong>ls log_[a-z]_201?_*_01.txt</strong>
log_f_201A_Wednesday_01.txt</pre>
7. Make globs to match list of file names: doc100 doc200 doc301 doc401.
* doc*  doc[1-4]*  doc?0?  doc[1-4]0?
***

## Exploring Answers
1. Use man page for cp to discover how to make copy of file and have permissions and modifications match original.
* Use -p option:
<pre>$ <strong>man cp</strong>
-p     same as --preserve=mode,ownership,timestamps
--preserve[=ATTR_LIST]
              preserve the specified attributes (default: mode,ownership,time‐
              stamps), if  possible  additional  attributes:  context,  links,
              xattr, all</pre>
2. What's the purpose of rmdir -p? Explain how rmdir -p differs from rm -r.
* Makes rmdir behave like mkdir -p. If given a tree of empty directories, it removes all of them.
<pre>$ <strong>find</strong>
.
./a
./a/b
./a/b/c
$ <strong>rmdir -p a/b/c</strong>
$ <strong>ls</strong></pre>
3. NO EXECUTION: What will be the consequence of rm -ri /*?
* Removes all files/directories writable by user account includes network file systems.
4. What is another way to prevent mv from overwriting destination files besides -i?
* Use -n or --no-clobber option to prevent mv from overwriting files.
<pre>$ <strong>cat a</strong>
a
$ <strong>cat b</strong>
b
$ <strong>mv -n a b</strong>
$ <strong>cat b</strong>
b</pre>
5. What does cp -u do?
* -u causes cp to copy files if destination is missing or older than the source file.
<pre>$ <strong>ls -l</strong>
total 24K
drwxr-xr-x 123 bob student  12K Feb  2 05:34 ..
drwxr-xr-x   2 bob student 4.0K Feb  2 06:56 .
-rw-r--r--   1 bob student    2 Feb  2 06:56 a
-rw-r--r--   1 bob student    2 Feb  2 07:00 b
$ <strong>cat a</strong>
a
$ <strong>cat b</strong>
b
$ <strong>cp -u a b</strong>
$ <strong>cat b</strong>
b
$ <strong>cp -u a c</strong>
$ <strong>ls -l</strong>
total 12
-rw-r--r-- 1 bob student 2 Feb  2 06:56 a
-rw-r--r-- 1 bob student 2 Feb  2 07:00 b
-rw-r--r-- 1 bob student 2 Feb  2 07:00 c</pre>