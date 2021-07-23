# [Commands to Script](https://learning.lpi.org/en/learning-materials/010-160/3/3.3/3.3_01/)

## Intro
* Scripts are important for administrators.
***

## Printing Output
* **Echo printing argument to stdout**:
<pre>$ <strong>echo "Hello World!"</strong>
Hello World!</pre>
* **Redirect file to send command to file new_script**:
<pre>$ <strong>echo 'echo "Hello World!"' &gt; new_script</strong>
$ <strong>cat new_script</strong>
echo "Hello World!"</pre>
* File new_script has same command as the first.
***
## Make Script Executable
* Steps required to make script work. Not what you might assume like below:
<pre>$ <strong>new_script</strong>
/bin/bash: new_script: command not found</pre>
* Above shows command isn't there, but the file does exist.
***
## Commands and PATH
* Typing ls in shell executes a file called ls:
<pre>$ <strong>which ls</strong>
/bin/ls</pre>
* **Bash** contains **environment variable** with all directories where we could locate commands.
<pre>$ <strong>echo $PATH</strong>
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin</pre>
* The locations above is where shell expects to find command, delimited by (:). 
* Shell will look for new_script in directories, but will be unsuccessful(error message generated).
* Issue solved in three ways. Move new_script into a PATH directory. Add current directory to PATH. Change means to call script.
* **Specify** current **location** with **script** by using (**./**):
<pre>$ <strong>./new_script</strong>
/bin/bash: ./new_script: Permission denied</pre>
* **Different error** message, **shows progress**.
***
## Execution Permissions
* Investigate by using ls -l to peer into file:
<pre>$ <strong>ls -l new_script</strong>
-rw-rw-r-- 1 user user 20 Apr 30 12:12 new_script</pre>
* File permissions are 664 by default. **File needs execution permission**:
<pre>$ <strong>chmod +x new_script</strong>
$ <strong>ls -l new_script</strong>
-rwxrwxr-x 1 user user 20 Jul 23 12:12 new_script</pre>
* Execution permission granted to all users. Now **we can execute script**:
<pre>$ <strong>./new_script</strong>
Hello World!</pre>
***
## Defining Interpreter
* You should specify type of interpreter in first line of script. Called **bang** or **shebang**.
* shebang tells system how to execute file. For Bash, you will use the absolute path to Bash executable, using which:
<pre>$ <strong>which bash</strong>
/bin/bash</pre>
* shebang begins with #! followed by absolute path above. Open new_script in text editor and insert shebang and a comment:
<pre>#!/bin/bash

# This is our first comment. It is also good practice to document all scripts.

echo "Hello World!"</pre>
* Save file as new_script.sh. .sh doesn't change execution. It helps identify bash scripts.(.bsh/.sh). Python script use .py.
***
## Text Editors
* Two most common are vi and nano.
1. **vi** is installed by **default **on most Linux system. vi spawned **clone** called vi IMproved(**vim**) which adds some **functionality**.
* Difficult to learn at first. vi has three modes. In startup, the keys **H, J, K, L** used to **navigate** not type. 
* **navigation mode** press **I **to enter **insert mode**.
* Exit insert mode with Esc to get to navigation mode. In navigation mode, **press :** to enter **command mode**.
* Save, delete, quit, or change options in command mode.
2. **nano** simple to use. User uses Ctrl to access tools.
<pre>                         [ Welcome to nano.  For basic help, type Ctrl+G. ]
^G Get Help   ^O Write Out  ^W Where Is   ^K Cut Text   ^J Justify    ^C Cur Pos    M-U Undo
^X Exit       ^R Read File  ^\ Replace    ^U Uncut Text ^T To Spell   ^_ Go To Line M-E Redo</pre>
***
## Variables
* environment variables normally define characteristics of shell environment.
* Change script:
<pre>#!/bin/bash

# This is our first comment. It is also good practice to comment all scripts.

username=Carol

echo "Hello $username!"</pre>
* Created a **variable** called **username** with **Carol** as **value**. No spaces included.
* Next line uses echo command with variable with $. $ means username will be variable. We will perform a substitution. 
* Replace variable name with value assigned. **Execute new script**:
<pre>$ <strong>./new_script.sh</strong>
Hello Carol!</pre>
* **Variables** are **case sensitive** and have **alphanumeric characters or underscores**.
* **Variable substitution** can have format **${username}** , with addition of { } is acceptable.
* Variables in Bash are seen as strings. Performing math functions is more complex than in C/C++.
<pre>#!/bin/bash

# This is our first comment. It is also good practice to comment all scripts.

username=Carol
x=2
y=4
z=$x+$y
echo "Hello $username!"
echo "$x + $y"
echo "$z"</pre>

<pre>$ <strong>./new_script.sh</strong>
Hello Carol!
2 + 4
2+4</pre>
***

## Quotes with Variables
* **Change value of variable username**:
<pre>#!/bin/bash

# This is our first comment. It is also good practice to comment all scripts.

username=Carol Smith

echo "Hello $username!"</pre>
* **Script will give an erro**r:
<pre>$ <strong>./new_script.sh</strong>
./new_script.sh: line 5: Smith: command not found
Hello !</pre>
* Bash interprets line by line. Interprets space as end of assignment. Sees Smith as name of command. Use "" around string with space:
<pre>#!/bin/bash

# This is our first comment. It is also good practice to comment all scripts.

username="Carol Smith"

echo "Hello $username!"</pre>

$ ./new_script.sh
Hello Carol Smith!
* In Bash **""** are weak **allow substitution**. **''** are strong **no substitution** allowed:
<pre>#!/bin/bash

# This is our first comment. It is also good practice to comment all scripts.

username="Carol Smith"

echo "Hello $username!"
echo 'Hello $username!'</pre>

$ ./new_script.sh
Hello Carol Smith!
Hello $username!
* The second echo command, interpreter prevented substituting $username with Carol Smith. Output is literal.
***
## Arguments
* **Arguments can pass to script on execution and change script behavior**:
<pre>#!/bin/bash

# This is our first comment. It is also good practice to comment all scripts.

username=$1

echo "Hello $username!"</pre>
* Assigning username the value of a **new variable **. Refers to **value** of **first argument**.
<pre>$ <strong>./new_script.sh Carol</strong>
Hello Carol!</pre>
* First nine arguments handled this way. **Example with two arguments**:
<pre>#!/bin/bash

# This is our first comment. It is also good practice to comment all scripts.

username1=$1
username2=$2
echo "Hello $username1 and $username2!"</pre>

<pre>$ <strong>./new_script.sh Carol Dave</strong>
Hello Carol and Dave!</pre>
* If second **argument is missing its value will be null**:
<pre>$ <strong>./new_script.sh Carol</strong>
Hello Carol and !</pre>
***

## Returning Number of Arguments
* **Variable $# has number of arguments**:
<pre>#!/bin/bash

# This is our first comment. It is also good practice to comment all scripts.

username=$1

echo "Hello $username!"
echo "Number of arguments: $#."</pre>

<pre>$ <strong>./new_script.sh Carol Dave</strong>
Hello Carol!
Number of arguments: 2.</pre>
***

## Conditional Logic
* Syntax of conditional differs from most programming languages.
* **Script should print greeting to a user. More than one user should print error message.**
  1. Testing the number of users, which are in variable $#. We want to know if value of $# is 1.
  2. If true, greet user.
  3. If false, print error message.
* **Syntax needed to implement this logic**:
<pre>#!/bin/bash

# A simple script to greet a single user.

if [ $# -eq 1 ]
then
  username=$1

  echo "Hello $username!"
else
  echo "Please enter only one argument."
fi
echo "Number of arguments: $#."</pre>
* **Logic between if and fi**. **Condition** to test is **between [ ]** include spaces. The **action **to take **if true** is **after then**. 
* Script outputs greeting or error message. **Always prints number of arguments line**:
<pre>$ <strong>./new_script.sh</strong>
Please enter only one argument.
Number of arguments: 0.
$ <strong>./new_script.sh Carol</strong>
Hello Carol!
Number of arguments: 1.</pre>
* Use **-eq** for **numerical comparison**. Testing value of $# is equal to one. **More comparisons below**:
* -ne not equal   -gt greater than   -ge greater than or equal to  -lt less than  -le less than or equal to
***
## Check for Understanding Questions
1. User types in shell:
<pre>$ <strong>PATH=~/scripts</strong>
$ <strong>ls</strong>
Command 'ls' is available in '/bin/ls'
The command could not be located because '/bin' is not included in the PATH environment variable.
ls: command not found</pre>
* What did user do?
* How can we combine current value of PATH with new directory ~/scripts?
2. Look at script. It uses elif to check for second condition: 
<pre>&gt;  /!bin/bash

&gt; fruit1 = Apples
&gt; fruit2 = Oranges

  if [ $1 -lt $# ]
  then
    echo "This is like comparing $fruit1 and $fruit2!"
&gt; elif [$1 -gt $2 ]
  then
&gt;   echo '$fruit1 win!'
  else
&gt;   echo "Fruit2 win!"
&gt; done</pre>
* Lines marked with a > have errors. Fix them.
3. What is output of situations?
* **$ ./guided1.sh 3 0**
* **$ ./guided1.sh 2 4**
* **$ ./guided1.sh 0 1**
***
## Exploring Exercises
1. Make script to check if two arguments are passed. If true print arguments in reverse order. View example as guide:
<pre>if [ $1 == $number ]
then
  echo "True!"
fi</pre>
2. Code is right but not a number comparison. Search internet to see how code differs from -eq.
3. An environment variable will print current directory. Find name of variable using env.
4. Create short script accepting one argument. If argument is passed, check if argument matches name of current directory. True yes. False print no.
***
## Check for Understanding Answers
1. User types in shell:
<pre>$ <strong>PATH=~/scripts</strong>
$ <strong>ls</strong>
Command 'ls' is available in '/bin/ls'
The command could not be located because '/bin' is not included in the PATH environment variable.
ls: command not found</pre>
* What did user do?
* Contents of PATH are overwritten with directory ~/scripts. ls not found because it isn't in PATH. Only affects current session.
* How can we combine current value of PATH with new directory ~/scripts?  PATH=$PATH:~/script
2. Look at script. It uses elif to check for second condition: 
<pre>&gt;  /!bin/bash

&gt; fruit1 = Apples
&gt; fruit2 = Oranges

  if [ $1 -lt $# ]
  then
    echo "This is like comparing $fruit1 and $fruit2!"
&gt; elif [$1 -gt $2 ]
  then
&gt;   echo '$fruit1 win!'
  else
&gt;   echo "Fruit2 win!"
&gt; done</pre>
* Lines marked with a > have errors. Fix them.
<pre>#!/bin/bash

fruit1=Apples
fruit2=Oranges

if [ $1 -lt $# ]
then
  echo "This is like comparing $fruit1 and $fruit2!"
elif [ $1 -gt $2 ]
then
  echo "$fruit1 win!"
else
  echo "$fruit2 win!"
fi</pre>
3. What is output of situations?
* **$ ./guided1.sh 3 0**   Apples win!
* **$ ./guided1.sh 2 4**   Oranges win!
* **$ ./guided1.sh 0 1**   This is like comparing Apples and Oranges!
***
## Exploring Answers
1. Make script to check if two arguments are passed. If true print arguments in reverse order. View example as guide:
<pre>if [ $1 == $number ]
then
  echo "True!"
fi</pre>

<pre>#!/bin/bash

if [ $# -ne 2 ]
then
  echo "Error"
else
  echo "$2 $1"
fi</pre>
2. Code is right but not a number comparison. Search internet to see how code differs from -eq.
* == compares strings if characters of both variables match exactly, condition is true.
* abc == abc true  abc == ABC false  1 == 1 true 1+1 == 2 false
* String comparisons produce unexpected behavior with numbers.
3. An environment variable will print current directory. Find name of variable using env.  PWD
4. Create short script accepting one argument. If argument is passed, check if argument matches name of current directory. True yes. False print no.
<pre>#!/bin/bash

if [ "$1" == "$PWD" ]
then
  echo "yes"
else
  echo "no"
fi</pre>