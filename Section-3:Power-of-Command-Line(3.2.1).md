# [Searching/Extracting Data](https://learning.lpi.org/en/learning-materials/010-160/3/3.2/3.2_01/)

## Intro
* Command line redirects info through standard channels.
* Standard input(stdin/channel 0)=keyboard Standard output(stdout/channel 1)=screen.
* Redirect error output(stderr/channel 2) of command/program's error messages.
***

## I/O Redirection
* Redirect info from or to a cmd using text file.
* stdin, stdout, and stderr can be redirected and info taken from text files.
***
## Redirect Standard Output
* **Send stdout **to a file using **>** operator plus name of file.
* A new file created if file isn't present or existing file is overwritten. 
* See content of file using **cat**. Default **cat** shows file content on screen.
* **New file creation below**:
<pre>$ <strong>echo "Bye People!" &gt; text</strong>
$ <strong>cat text</strong>
Bye People!</pre>
* **FIle is overwritten with new text**:
<pre>$ <strong>echo "Bye!" &gt; text</strong>
$ <strong>cat text</strong>
Bye!</pre>
* Add new info to end of file using **>>**. Operator makes new file if not existing:
<pre>$ <strong>echo "Bye to you too!" &gt;&gt; text</strong>
$ <strong>cat text</strong>
Bye!
Bye to you too!</pre>
* New file created with >> used:
<pre>$ <strong>echo "Bye to you too!" &gt;&gt; text2</strong>
$ <strong>cat text2</strong>
Bye to you too!</pre>
***
## Redirect Standard Error
* Redirect error message with **2>** operator plus file name to put errors.
* New file made if none exist or old file overwritten.
* Must specify channel. Search for file/directory and write errors to a file:
<pre>$ <strong>find /usr games 2&gt; text-error</strong>
/usr
/usr/share
/usr/share/misc
---------Omitted output----------
/usr/lib/libmagic.so.1.0.0
/usr/lib/libdns.so.81
/usr/games
$ <strong>cat text-error</strong>
find: `games': No such file or directory</pre>
* **Command run without errors. No info written to file**:
<pre>$ <strong>sort /etc/passwd 2&gt; text-error</strong>
$ <strong>cat text-error</strong></pre>
* **Appended** stderr with **2>>** New error at end of file/new file created:
<pre>$ <strong>sort /etc 2&gt;&gt; text-error</strong>
$ <strong>cat text-error</strong>
sort: read failed: /etc: Is a directory</pre>
<pre>$ <strong>sort /etc/shadow 2&gt;&gt; text-error2</strong>
$ <strong>cat text-error2</strong>
sort: open failed: /etc/shadow: Permission denied</pre>
* Only error message put in file. Other output written to screen or stdout:
* A **bit bucket**(file accepts input and does nothing): /dev/null.
* Redirect irrelevant info that you don't want to display or redirect into an important file: **$ sort /etc 2> /dev/null**

***
## Redirect Standard Input
* Input data to command from a file instead of keyboard.** Use < operator**:
<pre>$ <strong>cat &lt; text</strong>
Bye!
Bye to you too!</pre>
* Normally used with commnads not accepting file arguments. **tr** is example.
* tr command can translate file contents by changing characters in a file.
* Using tr to delete character:
<pre>$ <strong>tr -d "y" &lt; text</strong>
Be!
Be to you too!</pre>
***
## Here Docs
* **<<** input stream called **here document**. 
* Represents block of code or text that can be redirected to command or interactive program.
* Scripting languages(bash,sh,csh) can take input from command line w/out using files.
* << used to input data into command while word after doesn't tell file name
* Word seen as delimiter of input and not considered content so cat will not display it:
<pre>$ <strong>cat &lt;&lt; hello</strong>
&gt; hey
&gt; ola
&gt; hello
hey
ola</pre>
***
## Combinations
* Combine redirection of stdout and stderr output into same file.
* **&> and &>>** operators are used. &=combo of channel 1 and channel 2.
* **&> will overwrite** content. **&>> will append** new info to file.
* **Both &> and &>>** will **make file** if it **doesn't exist**.
<pre>$ <strong>find /usr admin &amp;&gt; newfile</strong>
$ <strong>cat newfile</strong>
/usr
/usr/share
/usr/share/misc
---------Omitted output----------
/usr/lib/libmagic.so.1.0.0
/usr/lib/libdns.so.81
/usr/games
find: `admin': No such file or directory
$ <strong>find /etc/calendar &amp;&gt;&gt; newfile</strong>
$ <strong>cat newfile</strong>
/usr
/usr/share
/usr/share/misc
---------Omitted output----------
/usr/lib/libmagic.so.1.0.0
/usr/lib/libdns.so.81
/usr/games
find: `admin': No such file or directory
/etc/calendar
/etc/calendar/default</pre>
* **Using cut command** below:
<pre>$ <strong>cut -f 3 -d "/" newfile</strong>
$ <strong>cat newfile</strong>

share
share
share
---------Omitted output----------
lib
games
find: `admin': No such file or directory
calendar
calendar
find: `admin': No such file or directory</pre>
* cut cuts specified fields from input file using -f option, 3rd field in example above.
* Find field by specifying a delimiter using -d option. Delimiter is / in example.
***
## Pipes
* Link command directly with **pipes(|)**. First command output = second command input.
* | below:
<pre>$ <strong>cat /etc/passwd | less</strong>
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/bin/sh
bin:x:2:2:bin:/bin:/bin/sh
:</pre>
* less cmd changes way file is displayed. less shows text file with scrolling option.
* Default for displaying man pages is less command.
* Possible to use multiple | at same time.
* Intermediate commands receive input, change it and produce output called **filters**.
* Using ls, head, and wc below:
<pre>$ <strong>ls -l | head | wc -w</strong>
10</pre>
* head only displays first 10 lines by default but can be changed.
* tail displays last 10 lines by default but can be changed.
* Word count(**wc**) counts lines, words, and bytes of file.
* wc option **-w** only **count words** within selected lines.
* wc option **-l** only **count lines** within selected lines.
* wc option **-c** only **count bytes** within selected lines.
* Other options available.
***
## Check for Understanding Questions
1.  List contents of current directory, include ownership/permissions and redirect output to file contents.txt in home directory.
2. Sort contents of contents.txt and append to end of new file contents-sorted.txt.
3. Show last 10 lines of /etc/passwd file and redirect to new file in user's Documents directory.
4. Count words in contents.txt and append output to end of a file field2.txt in home directory. Use input output redirection.
5. Show first 5 lines of /etc/passwd file and sort output reverse alphabetically.
6. Using contents.txt count number of characters of last 9 lines.
7. Count number of files called test in /usr/share directory/subdirectories. Every line output from find command represents a file.
***
## Exploring Exercises
1. Choose second field of contents.txt and redirect stdout and stderr to field1.txt. 
2. Use input redirect operator and tr command, delete dashes from contents.txt.
3. Advantage of redirecting errors to file.
4. Replace recurrent spaces in alphabetically sorted contents.txt file with single space.
5. One command line, eliminate recurrent spaces, select ninth field and sort reverse alphabetically and non-case sensitive. What number of pipes did you have to use?
***
## Check for Understanding Answers
1.  List contents of current directory, include ownership/permissions and redirect output to file contents.txt in home directory. **$ ls -l > contents.txt**
2. Sort contents of contents.txt and append to end of new file contents-sorted.txt.
* **$ sort contents.txt >> contents-sorted.txt**
3. Show last 10 lines of /etc/passwd file and redirect to new file in user's Documents directory.  **$ tail /etc/passwd > Documents/newfile**
4. Count words in contents.txt and append output to end of a file field2.txt in home directory. Use input output redirection. **$ wc < contents.txt >> field2.txt**
5. Show first 5 lines of /etc/passwd file and sort output reverse alphabetically.
* **$ head -n 5 /etc/passwd | sort -r**
6. Using contents.txt count number of characters of last 9 lines.
* **$ tail -n 9 contents.txt | wc -c**
7. Count number of files called test in /usr/share directory/subdirectories. Every line output from find command represents a file.
<pre>$ <strong>find /usr/share -name test | wc -l</strong>
125</pre>
***
## Exploring Answers
1. Choose second field of contents.txt and redirect stdout and stderr to field1.txt.
* **$ cut -f 2 -d " " contents.txt &> field1.txt** 
2. Use input redirect operator and tr command, delete dashes from contents.txt.
* **$ tr -d "-" < contents.txt**
3. Advantage of redirecting errors to file.
* Redirecting to file can help with maintaining a log file that is monitored often.
4. Replace recurrent spaces in alphabetically sorted contents.txt file with single space. **$ sort contents.txt | tr -s " "**
5. One command line, eliminate recurrent spaces, select ninth field and sort reverse alphabetically and non-case sensitive. What number of pipes did you have to use?
* **$ cat contents.txt | tr -s " " | cut -f 9 -d " " | sort -fr**