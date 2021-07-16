# [https://learning.lpi.org/en/learning-materials/010-160/2/2.2/2.2_01/](Help with command line)
## Intro
* 
* 
***
## Variables
* Pieces of storage for data(text/numbers). Variable's value can be accessed and changed.
* 

***

## Built-in Help
* 
***

## Man pages
* 
***

## Info Pages
* 
***
## The /usr/share/doc/ directory
* 
***
## The locate Command
* 
***
## The find Command
* 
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