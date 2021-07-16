# [Basics of Command Line](https://learning.lpi.org/en/learning-materials/010-160/2/2.1/2.1_01/)
## Intro
* Administrator must know command line/shell.
* Shell lets the user communicate with the OS using text. 
* Shell reads input and interprets it as commands to system.
* Different shells on Linux:
1. Bourne-again shell(Bash)-most common
2. C shell (csh or tsch, the enhanced csh)
3. Korn shell (ksh)
4. Z shell (zsh) 
* A prompt is displayed in interactive text. Usually follows the structure below:
<pre>username@hostname current_directory shell_type</pre>
* Ubuntu or Debian GNU/Linux prompt for regular user below:
<pre>bob@mycomputer:~$</pre>
* Superuser prompt below:
<pre>root@mycomputer:~#</pre>
* CentOS/Red Hat prompt for regular user below:
<pre>[bob@mycomputer ~]$</pre>
* Superuser CentOS/RedHat prompt below:
<pre>[root@mycomputer ~]#</pre>
* Name of user running the shell = **username**.
* Name of host where shell runs = **hostname**. Set host with **hostname **command.
* Directory the shell is in now= current_directory. **~** = shell in **home** directory.
* **$** =shell run by regular user. **#**= shell run by superuser **root**. (shell_type)
***
## Command Line Structure
* Same basic structure followed below:
<pre>command  [option(s)/parameter(s)...]  [argument(s)...]</pre>
* Explanation of **ls -l /home** below:
1.** Command**- only mandatory part the user will run like **ls**
2. **Option/Parameter**- **changes behavior** of **command**, like **-l** Options can short/long form. Example: **-l** is **same** as **--format=long**. 
* Multiple options combined and short form letters can typically be together like below:
<pre>$ <strong>ls -al</strong>
$ <strong>ls -a -l</strong>
$ <strong>ls --all --format=long</strong></pre>
3. **Argument(s)** - extra data required, like filename or path, such as **/home**.
***
## Command Behavior Types
* Shell allows two types
1. Internal-about 30 commands part of shell to execute tasks inside shell(cd,set,export)
2. External-in individual files(binary programs or scripts). Shell uses **PATH** to find executable file with name matching command. Users can create own external commands.
* Command **type** illustrates type of specific command:
<pre>$ <strong>type echo</strong>
echo is a shell builtin
$ <strong>type man</strong>
man is /usr/bin/man</pre>
***

## Red Hat Family
* 
* 
***



### SUSE Family
* 
***
### Independent Distros
* 
***
## Embedded Systems
* 
***
### Linux + Cloud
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