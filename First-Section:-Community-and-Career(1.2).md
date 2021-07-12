# [Open Source Applications](https://learning.lpi.org/en/learning-materials/010-160/1/1.2/1.2_01/)
## Intro
* App is a program tied to user performed tasks.
* Linux has office apps, browsers, media players, editors, etc.
* A choice of apps to perform a certain job
***
## Software Packages
* Most distros offer pre-installed default apps.
* Distros have package repository with apps to be installed with package manager.
* Debian/Ubuntu/Mint use dpkg, apt-get and apt tools to install DEB packages.
* Red Hat/Fedora/CentOS use rpm, yum and dnf to install RPM packages.
* Important to install packages from correct repo.
* Manager chooses right packages, dependencies, and future updates.
* Dependencies are help packages.
 1. Example: library providing functions for dealing with JPEG is packaged in its own package which all apps using the library depend.
* Commands dpkg and rpm operate on individual package files.
* Most management tasks performed by apt-get or apt with DEB packages or yum and dnf with RPM packages.
* Dpkg, rpm, yum, and dnf work with catalogues of packages, download new packages and dependencies, and check for newer versions of installed packages.
***

### Package Install
* Command figlet command execution in terminal:
1. `$ figlet`
2. `-bash: figlet: command not found`
* Above means package not installed. For DEB search repositories using apt-cache search package_name or apt search package_name.
* Apt-cache searches for packages and list info about available packages. 
* Below command searches for occurrences of "figlet" in package's names and descriptions:
1. `$ apt-cache search figlet`
2. `figlet - Make large character ASCII banners out of ordinary text`
* Search found figlet package that matches missing command.
* Installing and removing packages require system's administrator(_root_ user).
* Desktop users can install and remove packages using _sudo_ before installation/removal commands which requires a password.
* DEB installs performed with _apt-get install package_name_ or _apt install package_name_.
1. `$ sudo apt-get install figlet`
1. `Reading package lists... Done`
1.  `Building dependency tree`
1. `Reading state information... Done`
1. `The following NEW packages will be installed:`
1. `  figlet`
1. `0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.`
* Stage where package is downloaded and installed. Dependencies that package needs will be downloaded and installed too.
1. `Need to get 184 kB of archives.`
1. `After this operation, 741 kB of additional disk space will be used.`
1. `Get:1 http://archive.raspbian.org/raspbian stretch/main armhf figlet armhf 2.2.5-2 [184 kB]`
1. `Fetched 184 kB in 0s (213 kB/s)`
1. `Selecting previously unselected package figlet.`
1. `(Reading database ... 115701 files and directories currently installed.)`
1. `Preparing to unpack .../figlet_2.2.5-2_armhf.deb ...`
1. `Unpacking figlet (2.2.5-2) ...`
1. `Setting up figlet (2.2.5-2) ...`
1. `update-alternatives: using /usr/bin/figlet-figlet to provide /usr/bin/figlet (figlet) in auto mode`
1. `Processing triggers for man-db (2.7.6.1-2) ...`
***

### Red Hat Family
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