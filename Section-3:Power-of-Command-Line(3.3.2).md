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
* 
***

## Using Regex for Error Checking
* 
***

## Check for Understanding Questions
1. 
2.
***
## Exploring Exercises
1. 