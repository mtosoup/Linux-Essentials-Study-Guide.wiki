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
<pre>$ <strong>echo "Hello to you too!" &gt;&gt; text2</strong>
$ <strong>cat text2</strong>
Hello to you too!</pre>
***
## Redirect Standard Error
* 
***
## Redirect Standard Input
* 
***
## Here Docs
* 
***
## Combinations
* 
***
## Pipes
* 
***
## Check for Understanding Questions
1.  
2. 
3. 
4. 
5.
***
## Exploring Questions
1.  
2. 
3. 
4. 
5. 