# [Basics of Command Line](https://learning.lpi.org/en/learning-materials/010-160/2/2.1/2.1_01/)
## Intro
* Administrator must know command line/shell.
* **Shell** lets the** user communicate** with the **OS** using text. 
* **Shell reads input** and interprets it as commands to system.
* Different **shells on Linux**:
1. Bourne-again shell(**Bash**)-most common
2. **C shell** (csh or tsch, the enhanced csh)
3. Korn shell (**ksh**)
4. Z shell (**zsh**) 
* A **prompt** is **displayed** in interactive text. Usually follows the structure below:
<pre>username@hostname current_directory shell_type</pre>
* **Ubuntu or Debian GNU/Linux prompt** for **regular user **below:
<pre>bob@mycomputer:~$</pre>
* **Superuser prompt** below:
<pre>root@mycomputer:~#</pre>
*** CentOS/Red Hat prompt** for **regular user** below:
<pre>[bob@mycomputer ~]$</pre>
*** Superuser CentOS/RedHat prompt** below:
<pre>[root@mycomputer ~]#</pre>
*** Name of user** running the shell = **username**.
* **Name of host** where shell runs = **hostname**. Set host with **hostname **command.
* **Directory** the** shell** is in** now**= current_directory. **~** = shell in **home** directory.
* **$** =shell run by regular user. **#**= shell run by superuser **root**. (shell_type)
***
## Command Line Structure
* Same **basic structure** followed below:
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
* Shell allows **two types**
1. **Internal**-about **30 commands** part of shell to execute tasks **inside shell**(cd,set,export)
2. **External**-in **individual files**(binary programs or scripts). Shell uses **PATH** to find executable file with name matching command. Users can create own external commands.
* Command **type** illustrates type of specific command:
<pre>$ <strong>type echo</strong>
echo is a shell builtin
$ <strong>type man</strong>
man is /usr/bin/man</pre>
***

## Quoting
* **Encapsulates data**(spaces,special characters,variables)**using ("",'')**.
* Bash uses double quotes, single quotes, and escape characters.
* Commands act differently due to quoting:
<pre>$ <strong>FOURBIRDS="four birds"</strong>
$ <strong>touch $FOURBIRDS</strong>
$ <strong>ls -l</strong>
-rw-r--r-- 1 bob bob     0 Mar 10 14:56 four
-rw-r--r-- 1 bob bob     0 Mar 10 14:56 birds
$ <strong>touch "$FOURBIRDS"</strong>
$ <strong>ls -l</strong>
-rw-r--r-- 1 bob bob     0 Mar 10 14:56  four
-rw-r--r-- 1 bob bob     0 Mar 10 14:58 'four birds'
-rw-r--r-- 1 bob bob     0 Mar 10 14:56  birds
$ <strong>touch '$FOURBIRDS'</strong>
$ <strong>ls -l</strong>
-rw-r--r-- 1 bob bob     0 Mar 10 15:00 '$FOURBIRDS'
-rw-r--r-- 1 bob bob     0 Mar 10 14:56  four
-rw-r--r-- 1 bob bob     0 Mar 10 14:58 'four birds'
-rw-r--r-- 1 bob bob     0 Mar 10 14:56  birds</pre>
***
## Double Quotes
* Tell shell text is regular characters. Special characters have no meaning, except $, \, and `.
* Variables, command substitution, and arithmetic functions can be used.
* Sub for $USER variable in not affected. Look below:
<pre>$ <strong>echo He is $USER</strong>
He is bob
$ <strong>echo "He is $USER"</strong>
He is bob</pre>
* Space character loses meaning. Look below:
<pre>$ <strong>touch new file</strong>
$ <strong>ls -l</strong>
-rw-rw-r-- 1 bob students 0 Oct 8 15:18 file
-rw-rw-r-- 1 bob students 0 Oct 8 15:18 new
$ <strong>touch "new file"</strong>
$ <strong>ls -l</strong>
-rw-rw-r-- 1 tom students 0 Oct 8 15:19 new file</pre>
* The **touch **command **interprets** **space** between strings as **individual arguments**. Use underscore(_) or dot(.) for naming.
***
## Single Quotes
* **Don't have exceptions **like double quotes. Displays **exact string**.
<pre>$ <strong>echo 'I am $USER'</strong>
I am $USER</pre>
***
## Escape Characters
* Remove special meanings of characters from Bash.
* Precede with a backslash(\) and the special meaning of $ is negated. Bash can't expand $'s value to the username. Bash interprets the variable name literally.
<pre>$ <strong>echo \$USER</strong>
$USER</pre>
***
## Check for Understanding
1. Breakdown lines into command, option/parameter, argument(s):
* **ls -l /etc**
* Command:         Option:        Argument:
* **ls -l -a**
* Command:         Option:        Argument:
* **cd /home/user**
* Command:         Option:        Argument:
2. What is the type for each command below:
* cd-              cat-                  exit-
3. What results will the quoted commands produce?
* touch "$USER"-
* touch 'touch'-

##  Exploring Exercises
1. Create 5 files numbered 1-5 with the prefix game(game1, game2,...) using brace expansion and one command.
2. Delete all 5 files with one command, using a different special character.
3. Is there another way to make 2 commands interact? Give examples?
***
### Check for Understanding Answers
1. Breakdown lines into command, option/parameter, argument(s):
* **ls -l /etc**
* Command: ls            Option: -l                    Argument: /etc
* **ls -l -a**
* Command: ls            Option: -l -a             Argument: none
* **cd /home/user**
* Command: cd        Option: none       Argument: /home/user
2. What is the type for each command below:
* cd-shell builtin      cat-external command       exit-Shell builtin
3. What results will the quoted commands produce?
* touch "$USER"- bob
* touch 'touch'- Creates the file called touch

### Exploring Answers
1. Create 5 files numbered 1-5 with the prefix game(game1, game2,...) using brace expansion and one command.
* Use ranges to express numbers:
<pre>$ <strong>touch game{1..5}</strong>
$ <strong>ls</strong>
game1  game2  game3  game4  game5</pre>
2. Delete all 5 files with one command, using a different special character.
* Use ? as the last character in the filename: **$ rm game?**
3. Is there another way to make 2 commands interact? Give examples?
* Yes, write data to file that is processed by another command. Collect output and use it as input.(piping)