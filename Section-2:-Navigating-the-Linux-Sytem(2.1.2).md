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
* 
***
### Check for Understanding
1. 
2. 
3. 
4. 
5. 
### Exploring Exercises
1. 
2. 
3. 
***
### Check for Understanding Answers
1. 
2. 
3. 
4. 
5. 
### Exploring Questions
1. 
2. 
3.