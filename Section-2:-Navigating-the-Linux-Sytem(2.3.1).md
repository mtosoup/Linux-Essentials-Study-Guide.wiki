# [https://learning.lpi.org/en/learning-materials/010-160/2/2.3/2.3_01/](Directories and Listing Files)
## Files/Directories
* Documentation is important for understanding command line.
* Directory **/user/share/doc/** houses most of the documentation.
* Help can be obtained using  **help, man, info**.
* Locating files is done by using **locate**.
***

## File/Directory Names
*** Most commands **show **instructions about usage** when **--help** parameter is used.
* Instructions usually short.
***
## Getting Current Location
* current location = **user@hostname ~/Documents/Reports $** means you are in Reports directory.
* pwd = print working directory:
<pre>user@hostname ~/Documents/Reports $ <strong>pwd</strong>
/home/user/Documents/Reports</pre>
* Relationships between directories represented with /.  home directory has user sub. user sub is Documents. Documents sub is Reports.
* Parent of home is root(/).
## Listing Contents of Directory
* ls command to list contents:
<pre>user@hostname ~/Documents/Reports $ <strong>ls</strong>
report2018.txt</pre>
***
## Change Current Directory
* cd command changes directory:
<pre>user@hostname ~ $ <strong>cd /home/user/Documents</strong>
user@hostname ~/Documents $ <strong>pwd</strong>
/home/user/Documents
user@hostname ~/Documents $ <strong>ls</strong>
Mission-Statement.txt Reports</pre>
* Above shows Mission-Statement.txt and subdirectory Reports only.
* Get into Reports below:
<pre>user@hostname ~/Documents $ <strong>cd Reports</strong>
user@hostname ~/Documents/Reports $ <strong>pwd</strong>
/home/user/Documents/Reports
user@hostname ~/Documents/Reports $ <strong>ls</strong>
report2018.txt</pre>
***
## Absolute/Relative Paths
* **pwd** always **prints absolute path**. Absolute path begins with /. Shows complete path.
<pre>/
└── home
    └── user
        └── Documents
            └── Reports</pre>
* absolute path has all the info to get to Reports from anywhere.
* **Relative paths are quicker** but have meaning only in relation to current location.
***
## ## Special Relative Paths
* 
***
## Check for Understanding
1. 
2. 
3. 
4. 
***

## Exploration Questions
1. 
2. 
3. 
***

