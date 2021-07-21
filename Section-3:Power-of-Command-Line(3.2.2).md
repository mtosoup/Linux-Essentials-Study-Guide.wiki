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