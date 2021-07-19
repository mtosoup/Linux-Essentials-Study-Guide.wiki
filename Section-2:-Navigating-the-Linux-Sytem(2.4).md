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
* 
***
## Change File Name
* 
***
## Move Files
* 
***
## Delete Files and Directories
* 
***
## Copy Files and Directories
* 
***
## Globbing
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