# [Commands to Script](https://learning.lpi.org/en/learning-materials/010-160/3/3.3/3.3_02/)

## Intro
<pre>#!/bin/bash

# A simple script to greet a single user.

if [ $# -eq 1 ]
then
  username=$1

  echo "Hello $username!"
else
  echo "Please enter only one argument."
fi

* Scripts start with shebang and should have comments.
* This script has argument passed to script when called.
* This script has if statement that tests conditions of variable $#. $# = num of arguments.
* If num of arguments is equal to 1, value of first argument passed to new variable username. Script greets user.
* If not equal to 1, error message appears. 
* Lastly, script displays num of arguments.
***
## Exit Codes
* **Successful use of cat**:
<pre>$ <strong>cat -n new_script.sh</strong>

     1	#!/bin/bash
     2
     3	# A simple script to greet a single user.
     4
     5	if [ $# -eq 1 ]
     6	then
     7	  username=$1
     8
     9	  echo "Hello $username!"
    10	else
    11	  echo "Please enter only one argument."
    12	fi
    13	echo "Number of arguments: $#."</pre>
* Successful use of cat with **-n** printing **num of lines**. Good for debugging.
* **Checking value of built-in variable $?. Observe output**:
<pre>$ <strong>echo $?</strong>
0</pre>
* **Unsuccessful use of cat. Error message appears. Value of $? checked**:
<pre>$ <strong>cat -n dummyfile.sh</strong>
cat: dummyfile.sh: No such file or directory
$ <strong>echo $?</strong>
1</pre>
* cat will return exit code. **Code 0 = success**. Any other code = error. Exit code of final command run stored in $?. Exit codes helpful for scripts.
* Imagine script for copying files to remote drive. Copy task may fail: local machine disconnected or remote drive full. 
* Checking exit code of copy script, allows you to tell user of problems when running script.
**Use zero for success and one for failure**:
<pre>     1	#!/bin/bash
     2
     3	# A simple script to greet a single user.
     4
     5	if [ $# -eq 1 ]
     6	then
     7	  username=$1
     8
     9	  echo "Hello $username!"
    10	  exit 0
    11	else
    12	  echo "Please enter only one argument."
    13	  exit 1
    14	fi
    15	echo "Number of arguments: $#."</pre>

<pre>$ <strong>./new_script.sh Carol</strong>
Hello Carol!
$ <strong>echo $?</strong>
0</pre>
***
## Dealing with Arguments
* **Change script where zero arguments throws error. More than zero arguments is a success. Script called friendly2.sh**:
<pre>     1	#!/bin/bash
     2
     3	# a friendly script to greet users
     4
     5	if [ $# -eq 0 ]
     6	then
     7	  echo "Please enter at least one user to greet."
     8	  exit 1
     9	else
    10	  echo "Hello $@!"
    11	  exit 0
    12	fi</pre>
$ ./friendly2.sh Carol Dave Henry
Hello Carol Dave Henry!
* Two built-in variables with all passed arguments($@ and $*). Bash parses arguments and distinguishes each argument when it sees space between them.
* Contents of $@ look like an array. Arrays in Bash made by adding **spaces between elements** like **variable FILES in script arraytest below**:
* **FILES="/usr/sbin/accept /usr/sbin/pwck/ usr/sbin/chroot"**

***

## For Loops
* Loops are used to access values in an array. We will use range and another for individual value we are currently working on. Script below:
<pre>#!/bin/bash

FILES="/usr/sbin/accept /usr/sbin/pwck/ usr/sbin/chroot"

for file in $FILES
do
  ls -lh $file
done</pre>

<pre>$ <strong>./arraytest</strong>
lrwxrwxrwx 1 root root 10 Apr 24 11:02 /usr/sbin/accept -&gt; cupsaccept
-rwxr-xr-x 1 root root 54K Mar 22 14:32 /usr/sbin/pwck
-rwxr-xr-x 1 root root 43K Jan 14 07:17 /usr/sbin/chroot</pre>
* Working with range of values in a single variable $@. To clear things up, call latter variable username. **Script below now look**:
<pre>     1	#!/bin/bash
     2
     3	# a friendly script to greet users
     4
     5	if [ $# -eq 0 ]
     6	then
     7	  echo "Please enter at least one user to greet."
     8	  exit 1
     9	else
    10	  for username in $@
    11	  do
    12	    echo "Hello $username!"
    13	  done
    14	  exit 0
    15	fi</pre>
* Variable defined will have a chosen name, and **lines between do.....done** will **execute once** for **each array element**. **Script output**:
<pre>$ <strong>./friendly2.sh Carol Dave Henry</strong>
Hello Carol!
Hello Dave!
Hello Henry!</pre>
* **Make output human-friendly with greeting on one line**:
<pre>     1	#!/bin/bash
     2
     3	# a friendly script to greet users
     4
     5	if [ $# -eq 0 ]
     6	then
     7	  echo "Please enter at least one user to greet."
     8	  exit 1
     9	else
    10	  echo -n "Hello $1"
    11	  shift
    12	  for username in $@
    13	  do
    14	    echo -n ", and $username"
    15	  done
    16	  echo "!"
    17	  exit 0
    18	fi</pre>
* -n with echo suppressing newline after printing. Echoes will print on same line and newline prints after !` on line 16.
* shift command removes first element of array. **Carol Dave Henry becomes Dave Henry**
* **Examine output**:
<pre>$ <strong>./friendly2.sh Carol</strong>
Hello Carol!
$ <strong>./friendly2.sh Carol Dave Henry</strong>
Hello Carol, and Dave, and Henry!</pre>
***
## Using Regex for Error Checking
* Check errors with grep. We can use **regular expressions with grep**:
<pre>$ <strong>echo Animal | grep "^[A-Za-z]*$"</strong>
Animal
$ <strong>echo $?</strong>
0</pre>

<pre>$ <strong>echo 4n1ml | grep "^[A-Za-z]*$"</strong>
$ <strong>echo $?</strong>
1</pre>
* **^ = start of line**. **$ = end of line**. **[A-Za-z]** means **range of uppercase/lowercase** letters. *** quantifies and modifies range** of letters to match zero to many letters. Success happens with only letters.
* **grep shows exit codes based on success(0) or failure(1)**. **Use this to test arguments**:
<pre>     1	#!/bin/bash
     2
     3	# a friendly script to greet users
     4
     5	if [ $# -eq 0 ]
     6	then
     7	  echo "Please enter at least one user to greet."
     8	  exit 1
     9	else
    10	  for username in $@
    11	  do
    12	    echo $username | grep "^[A-Za-z]*$" &gt; /dev/null
    13	    if [ $? -eq 1 ]
    14	    then
    15	      echo "ERROR: Names must only contains letters."
    16	      exit 2
    17	    else
    18	      echo "Hello $username!"
    19	    fi
    20	  done
    21	  exit 0
    22	fi</pre>
* Line 12 redirect stdout to /dev/null to suppress it. We want to test exit code(line 13). Standard to use different exit codes for different errors.
<pre>$ <strong>./friendly2.sh Carol Dave Henry</strong>
Hello Carol!
Hello Dave!
Hello Henry!
$ <strong>./friendly2.sh 42 Carol Dave Henry</strong>
ERROR: Names must only contains letters.
$ <strong>echo $?</strong>
2</pre>
***

## Check for Understanding Questions
1. Look at script1.sh:
<pre>#!/bin/bash

if [ $# -lt 1 ]
then
  echo "This script requires at least 1 argument."
  exit 1
fi

echo $1 | grep "^[A-Z]*$" &gt; /dev/null
if [ $? -ne 0 ]
then
  echo "no cake for you!"
  exit 2
fi

echo "here's your cake!"
exit 0</pre>
* Tell output of each command:
* ./script1.sh
* echo $?
* ./script1.sh cake
* echo $?
* ./script1.sh CAKE
* echo $?
2. Look at contents of file script2.sh:
<pre>for filename in $1/*.txt
do
   cp $filename $filename.bak
done</pre>
* Interpret meaning of script.
***
## Exploring Exercises
1. Write a script taking any argument amount from user, print arguments which are numbers greater than 10.
***
## Check for Understanding Questions
1. Look at script1.sh:
<pre>#!/bin/bash

if [ $# -lt 1 ]
then
  echo "This script requires at least 1 argument."
  exit 1
fi

echo $1 | grep "^[A-Z]*$" &gt; /dev/null
if [ $? -ne 0 ]
then
  echo "no cake for you!"
  exit 2
fi

echo "here's your cake!"
exit 0</pre>
* Tell output of each command:
* ./script1.sh   Output: This script requires at least 1 argument.
* echo $?  Output: 1
* ./script1.sh cake  Output: no cake for you!
* echo $?  Output: 2
* ./script1.sh CAKE  Output: here's your cake!
* echo $?  Output: 0
2. Look at contents of file script2.sh:
<pre>for filename in $1/*.txt
do
   cp $filename $filename.bak
done</pre>
* Interpret meaning of script.
* Creates backup copies(cp) of files ending with .txt in a subdirectory defined in first argument($1).
***
## Exploring Exercises
1. Write a script taking any argument amount from user, print arguments which are numbers greater than 10.
* <pre>#!/bin/bash

for i in $@
do
  echo $i | grep "^[0-9]*$" &gt; /dev/null
  if [ $? -eq 0 ]
  then
    if [ $i -gt 10 ]
    then
      echo -n "$i "
    fi
  fi
done
echo ""</pre>
