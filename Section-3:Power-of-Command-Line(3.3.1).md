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
* 
***

## Defining Interpreter
* 
***

## Text Editors
* 
***

## Variables
* 
***

## Quotes with Variables
* 
***

## Arguments
* 
***

## Returning Number of Arguments
* 
***

## Conditional Logic
* 
***

## Check for Understanding Questions
1. 
***
## Exploring Exercises
1. 