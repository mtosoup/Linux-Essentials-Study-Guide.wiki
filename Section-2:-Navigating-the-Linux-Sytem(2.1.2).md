# [https://learning.lpi.org/en/learning-materials/010-160/2/2.1/2.1_02/](Command Line Basics)
## Intro
* Shells manage a info during the shell sessions.
* Majority of **data stored** in **variables**.
***
## Variables
* Pieces of storage for data(text/numbers). Variable's value can be accessed and changed.
* Common tool in most languages.
* Below types are called **variable scope**.
1. **Local Variables**
* Only available to current shell process not inherited by sub processes.
2. **Environmental Variables**
* Available in **current shell and sub processes**. Can **pass configuration data** to commands. **Most** are in **capital** letters(**PATH,USER**).
* Set of default environmental variables gives info on user's home directory. **Set** of **environmental variables **called **environment**.
***

## Variable Manipulation
* System admin must create, change, or delete local/environmental variables.
***

## Dealing with Local Variables
* Use equal operator(=) to set with no spaces:  **$ message=goodbye**.
* Use echo to display: 
<pre>$ <strong>echo message</strong>
message</pre>
* Use $ before variable name to access value:
<pre>$ <strong>echo $message</strong>
goodbye</pre>
* With a local variable, when a new shell runs it won't inherit local variables from its parent process:
<pre>$ <strong>echo $message people</strong>
goodbye people
$ <strong>bash -c 'echo $message people'</strong>
people</pre>
* Remove variables using **unset**:
<pre>$ <strong>echo $message</strong>
bye
$ <strong>unset message</strong>
$ <strong>echo $message</strong></pre>
***

## Dealing with Global Variables.
* **Change** variable from **local to environment** to make it available to subprocesses using command **export**:
<pre>$ <strong>message=goodbye</strong>
$ <strong>export message</strong></pre>
* Simple way to export: **$ export message=bye**
* See if subprocesses can access variable:
<pre>$ <strong>export message=bye</strong>
$ <strong>echo $message people</strong>
bye people
$ <strong>bash -c 'echo $message people'</strong>
bye people</pre>
* Option to use environmental variables before commands:
<pre>$ <strong>TZ=EST date</strong>
Fri 16 Jul 10:43:35 EST 2021
$ <strong>TZ=GMT date</strong>
Fri 16 Jul 15:43:35 GMT 2021</pre>
* Use **env** command to **display all environmental variables**.
***
## PATH Variable
* Significant environmental variable.
* Holds list of directories, colon separated, containing executable programs eligible as commands from shell:
<pre>$ <strong>echo $PATH</strong>
/home/user/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games</pre>
* **Append new directory** to variable using colon sign(:): **$ PATH=$PATH:new_directory**
<pre>$ <strong>echo $PATH</strong>
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
$ <strong>PATH=$PATH:/home/user/bin</strong>
$ <strong>echo $PATH</strong>
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/home/user/bin</pre>
* Use other variables too:
<pre>$ <strong>thebin=/opt/bin</strong>
$ <strong>PATH=$PATH:$thebin</strong>
$ <strong>echo $PATH</strong>
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/home/user/bin:/opt/bin</pre>
* Look at PATH variable below:
<pre>$ <strong>echo $PATH</strong>
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin</pre>
* Use **which** to see how shell calls a command, run with command's name as argument:
<pre>$ <strong>which nano</strong>
/usr/bin/nano</pre>
* Above shows **nano** is found in /usr/bin directory.
* Remove directory from variable below and check again:
<pre>$ <strong>PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/sbin:/bin:/usr/games</strong>
$ <strong>echo $PATH</strong>
/usr/local/sbin:/usr/local/bin:/usr/sbin:/sbin:/bin:/usr/games</pre>
* Search nano command again:
<pre>$ <strong>which nano</strong>
which: no nano in (/usr/local/sbin:/usr/local/bin:/usr/sbin:/sbin:/bin:/usr/games)</pre>
* Command is no longer executable. Error explains why no command and where command was searched.
* Add directories back and run again:
<pre>$ <strong>PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin</strong>
$ <strong>which nano</strong>
/usr/bin/nano</pre>
* Command works once more.
***
## Check for Understanding
1. Make local variable number.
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