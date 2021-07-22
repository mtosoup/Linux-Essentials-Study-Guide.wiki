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
Using grep and /usr/share/hunspell/en_US.dic file to find matches.
1. Find all lines with cat anywhere on line.
2. Find all lines not containing any of the characters: sawgtfixk.
3. Find all lines starting with any 3 letters and word dig.
4. Find all lines ending with at least one e. 
5. Find all lines with one of the listed words: org , kay or tuna.
6. Count of lines beginning with one or zero c's followed by string ati.
***
## Exploring Exercises
1.  Find regex that matches words in "Include" line and doesn't match words in "Exclude" line:

* Include: pot, spot, apot    Exclude: potic, spots, potatoe

* Include: arp99, apple, zipper  Exclude: zoo, arive, attack

* Include: arcane, capper, zoology  Exclude: air, coper, zoloc

* Include: 0th/pt, 3th/tc, 9th/pt   Exclude: 0/nm, 3/nm, 9/nm

* Include: Hawaii, Dario, Ramiro   Exclude: hawaii, Ian, Alic
2. Name a helpful command for searching within files? What other functionalities does it have?
3. Use one example to look for a certain pattern in the output of the command, with the aid of grep.
***
## Check for Understanding Answers
Using grep and /usr/share/hunspell/en_US.dic file to find matches.
1. Find all lines with cat anywhere on line.
<pre>$ <strong>grep "cat" /usr/share/hunspell/en_US.dic</strong>
Alcatraz/M
Decatur/M
Hecate/M
...</pre>
2. Find all lines not containing any of the characters: sawgtfixk.
<pre>$ <strong>grep -v "[sawgtfixk]" /usr/share/hunspell/en_US.dic</strong>
49269
0/nm
1/n1
2/nm
2nd/p
3/nm
3rd/p
4/nm
5/nm
6/nm
7/nm
8/nm
...</pre>
3. Find all lines starting with any 3 letters and word dig.
<pre>$ <strong>grep "^...dig" /usr/share/hunspell/en_US.dic</strong>
cardigan/SM
condign
predigest/GDS
...</pre>
4. Find all lines ending with at least one e. 
<pre>$ <strong>grep -E "e+$" /usr/share/hunspell/en_US.dic</strong>
Anglicize
Anglophobe
Anthropocene
...</pre>
5. Find all lines with one of the listed words: org , kay or tuna.
<pre>$ <strong>grep -E "org|kay|tuna" /usr/share/hunspell/en_US.dic</strong>
Borg/SM
George/MS
Tokay/M
fortunate/UY
...</pre>
6. Count of lines beginning with one or zero c's followed by string ati.
<pre>$ <strong>grep -cE "^c?ati" /usr/share/hunspell/en_US.dic</strong>
3</pre>
***
## Exploring Answers
1.  Find regex that matches words in "Include" line and doesn't match words in "Exclude" line:

* Include: pot, spot, apot    Exclude: potic, spots, potatoe    Correct: pot$ 

* Include: arp99, apple, zipper  Exclude: zoo, arive, attack    Correct: p+

* Include: arcane, capper, zoology  Exclude: air, coper, zoloc  Correct: arc|cap|zoo

* Include: 0th/pt, 3th/tc, 9th/pt   Exclude: 0/nm, 3/nm, 9/nm   Correct: [0-9]th.+

* Include: Hawaii, Dario, Ramiro   Exclude: hawaii, Ian, Alic   Correct: ^[A-Z]a.*i+

2. Name a helpful command for searching within files? What other functionalities does it have?
* sed command can locate and replace characters or sets of characters in a file.
3. Use one example to look for a certain pattern in the output of the command, with the aid of grep.
* Found line that has rwx as group permissions
* **$ cat contents.txt | tr -s " " | grep "^....rwx"**
