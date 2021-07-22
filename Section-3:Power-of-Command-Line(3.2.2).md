# [Searching/Extracting Data](https://learning.lpi.org/en/learning-materials/010-160/3/3.2/3.2_02/)

## Intro
* Tools to manipulate text are used by system admins or programs to monitor/identify. 
***

## Search with grep
* Global regular expression print(**grep**) searches in files for specific patterns.
* Command outputs the line containing the pattern.
<pre>$ <strong>grep bash /etc/passwd</strong>
root:x:0:0:root:/root:/bin/bash
user:x:1001:1001:User,,,,:/home/user:/bin/bash</pre>
* grep has a variety of options. Most common below:
1. -i search case insensitive
2. -r search recursive( search all files in directory and subdirectories)
3. -c search counts number of matches
4. -v invert match, to print lines not match search term
5. -E turns on extended regex(needed by some advanced meta-characters like | , +, ?)
***
## Regex
* Helpful in extracting data from text files using patterns.
* Often used in scripts or high level languages(Perl/Python).
* Majority of patterns use ASCII symbols, but Unicode characters are accepted.
* **Regex meta-characters below**:
* **.** match any one character(other than newline)
* **[abcABC]** match any one character within brackets
* **[^abcABC]** match any one character except within brackets
* **[a-z]** match character in range
* **[^a-z]** match character not in range
* **book|read** find either string
* **^** beginning of line
* **$** end of line
* Functionalities of regex can be utilized with grep.
* Adding strings to text.txt file:
<pre>$ <strong>echo "aaabbb1" &gt; text.txt</strong>
$ <strong>echo "abab2" &gt;&gt; text.txt</strong>
$ <strong>echo "noone2" &gt;&gt; text.txt</strong>
$ <strong>echo "class1" &gt;&gt; text.txt</strong>
$ <strong>echo "alien2" &gt;&gt; text.txt</strong>
$ <strong>cat text.txt</strong>
aaabbb1
abab2
noone2
class1
alien2</pre>
* **First** command looks for **exact string** in line. **Second** command looks for sets of characters containing any characters between **brackets**.
<pre>$ <strong>grep "ab" text.txt</strong>
aaabbb1
abab2
$ <strong>grep "[ab]" text.txt</strong>
aaabbb1
abab2
class1
alien2</pre>
* **Beginning** meta-character **before** expression. **End** meta-character **after **expression. Application of meta-characters below:
<pre>$ <strong>grep "^a" text.txt</strong>
aaabbb1
abab2
alien2
$ <strong>grep "2$" text.txt</strong>
abab2
noone2
alien2</pre>
* Regex has meta-characters which enable multiplying patterns:
* ***** zero or more of previous pattern.
* **+** one or more of previous pattern.
* **?** zero or more of previous pattern.
* Command below looks for string with ab, single character, one or more characters found before. Use -E with extended regex characters for -grep:
$ grep -E "ab.+" text.txt
aaabbb1
abab2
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