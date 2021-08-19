# [Open Source Applications](https://learning.lpi.org/en/learning-materials/010-160/1/1.2/1.2_01/)
## Intro
* App is a program tied to user performed tasks.
* Linux has office apps, browsers, media players, editors, etc.
* A choice of apps to perform a certain job.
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

## Package Install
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
* All files copied to correct locations after download, any other configuration will be performed and command is available
 
<pre>$ figlet Awesome!
    _                                         _
   / \__      _____  ___  ___  _ __ ___   ___| |
  / _ \ \ /\ / / _ \/ __|/ _ \| '_ ` _ \ / _ \ |
 / ___ \ V  V /  __/\__ \ (_) | | | | | |  __/_|
/_/   \_\_/\_/ \___||___/\___/|_| |_| |_|\___(_)</pre>

* RPM package distro searches are performed using _yum search package_name_ or _dnf search package_name_.
* RPM search commands accept descriptive terms(see below).

<pre>$ <strong>yum search speaking cow</strong>
Last metadata expiration check: 1:30:49 ago on Tue 23 Apr 2019 11:02:33 PM -03.
==================== Name &amp; Summary Matched: speaking, cow ====================
cowsay.noarch : Configurable speaking/thinking cow</pre>
* After package location, install with _yum install package_name_ or _dnf install package_name_(see below)
<pre>$ <strong>sudo yum install cowsay</strong>
Last metadata expiration check: 2:41:02 ago on Tue 23 Apr 2019 11:02:33 PM -03.
Dependencies resolved.
==============================================================================
 Package         Arch           Version               Repository         Size
==============================================================================
Installing:
 cowsay          noarch         3.04-10.fc28          fedora             46 k

Transaction Summary
==============================================================================
Install  1 Package

Total download size: 46 k
Installed size: 76 k
Is this ok [y/N]: <strong>y</strong></pre>
* The package and dependencies will be downloaded and installed(see below)
<pre>Downloading Packages:
cowsay-3.04-10.fc28.noarch.rpm                    490 kB/s |  46 kB     00:00
==============================================================================
Total                                              53 kB/s |  46 kB     00:00
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
Preparing        :                                                          1/1
Installing       : cowsay-3.04-10.fc28.noarch                               1/1
Running scriptlet: cowsay-3.04-10.fc28.noarch                               1/1
Verifying        : cowsay-3.04-10.fc28.noarch                               1/1

Installed:
cowsay.noarch 3.04-10.fc28

Complete!</pre>
* Cowsay action fits name.
<pre>$ cowsay "Brought to you by yum"
 _______________________
&lt; Brought to you by yum &gt;
 -----------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||</pre>

* Figlet and cowsay are a way to get attention of others to important info.
***

## Remove Package
* Uses same commands as install. All commands accept the _remove_ keyword to uninstall a package.
* DEB use _apt-get remove package_name_/_apt remove package_name_.
* RPM uses _yum remove package_name_/_dnf remove package_name_.
* Use sudo for removal.
* Remove package _figlet_ from DEB distro.
<pre>$ <strong>sudo apt-get remove figlet</strong>
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following packages will be REMOVED:
  figlet
0 upgraded, 0 newly installed, 1 to remove and 0 not upgraded.
After this operation, 741 kB disk space will be freed.
Do you want to continue? [Y/n] <strong>Y</strong></pre>

* Confirm to erase.(removing below)
<pre>(Reading database ... 115775 files and directories currently installed.)
Removing figlet (2.2.5-2) ...
Processing triggers for man-db (2.7.6.1-2) ...</pre>

* Remove _cowsay_ package from RPM distro.
<pre>$ <strong>sudo yum remove cowsay</strong>
Dependencies resolved.
==================================================================================
 Package          Arch             Version                Repository         Size
==================================================================================
Removing:
 cowsay           noarch           3.04-10.fc28           @fedora            76 k

Transaction Summary
==================================================================================
Remove  1 Package

Freed space: 76 k
Is this ok [y/N]: <strong>y</strong></pre>

* Confirm to erase package.(see erasing below)
<pre>Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                          1/1
  Erasing          : cowsay-3.04-10.fc28.noarch                               1/1
  Running scriptlet: cowsay-3.04-10.fc28.noarch                               1/1
  Verifying        : cowsay-3.04-10.fc28.noarch                               1/1

Removed:
  cowsay.noarch 3.04-10.fc28

Complete!</pre>
* Config files are kept for package reinstall.

***
## Office Apps
* Used to edit text, presentations, spreadsheets, and other formats in office environment. 
* Apps collections called _office suites_.
* _OpenOffice.org _suite was most used in Linux.(open source version of _StarOffice_ by _Sun Microsystems_)
* _Oracle_ acquired Sun which sent project to _Apache Foundation_ and was renamed _Apache OpenOffice_.
* _Document Foundation_ released _LibreOfffice_.
* Both projects are compatible with _Microsoft Office_.
* Preferred format is _Open Document Format_(ODF), open and ISO standardized file format.
* ODF lets user transfer files between operating systems and apps from various vendors.

1. Apps offered by OpenOffice/LibreOffice:
* Writer-Text editor, Calc-Spreadsheets, Impress-Presentation, Draw-Vector drawing, Math-Math formulas, Base-Database 
* LibreOffice is licensed under LGPLv3 and OpenOffice is licensed under Apache License 2.0.
* Libre can use improvements by OpenOffice. OpenOffice can't use improvements by Libre.
* Most distros include LibreOffice as their default.
***
## Browsers
* Web pages can act as full featured apps accessible from anywhere without extra software.
* Main browser in Linux are _Google Chrome_ and _Mozilla Firefox_.
* Chrome is based on the open source browser _Chromium_(installed with distro package manager)
* Firefox origins linked to _Netscape_(adopted open source)
* Mozilla has email app client_ Thunderbird_.
* Most people use webmail instead of email app.
* Thunderbird has extra features and integrates best with other apps.
***
## Multimedia
* Desktop apps are best option for multimedia content creation.
* Video rending often needs lots of system resources, which are best managed by desktop apps.
* Apps for multimedia:
1. Blender-3D animations creator
1. GIMP-image editor to create,edit, and save most bitmap files(JPEG,PNG,GIF,TIFF, and others)
1. Inkscape-vector graphics editor with SVG(open standard for vector graphics) default, opened by any browser.
1. Audacity-audio editor used to filter, apply effects, and convert between audio formats(MP3,WAV,OGG,FLAC,etc.)
1. ImageMagick-command line tool coverts and edits image file types, creates PDF docs from image files and vice versa.
* Most popular app for video playback is _VLC_. Some prefer _smplayer_
* Local music playblack app are _Audacious_,_Banshee_,and _Amarok_ that can manage local sound file collections.
***
## Programs for Server
* Browser connects to remote computer to load a page from website: computer with browser=client  remote computer=server.
* Server computer(desktop or specialized hardware) needs specific program to manage the info it will provide.
* Most servers deploy open source server programs.
* Server program _HTTP server _(_Hyper Text Transfer Protocol_). Most popular=_Apache_,_Nginx_,_lighttpd_.
* Web pages may require ordinary files(static) or dynamic content rendered from different sources.
* HTTP server responsible for collecting/sending data back to browser, which arranges content defined by the received HTML doc and supporting files.
* Rendering page requires operations performed by client and server.
* Both can use custom scripts for tasks. HTTP server applies PHP. Client(web browser) uses JavaScript.
* Server programs might request info from other servers = HTTP server wants info from database server.
* Database organized set of info that stores contents in formatted fashion to read, write, and link data reliably and quickly.
* Open source database servers used in many applications.
* Local apps connect to local database server to store data.
* Most commonly data is organized in predefined tables(_relational database_). Most popular are _MariaDB_(from MySQL)/_PostgreSQL_
***
## Data Share
* Desirable for computers on same local networks to be able to communicate.
* One computer can act as server and a client.
* Necessary when accessing files on another computer in the network. Accessing file on desktop from a portable device without copying it.
* _Network File System_(NFS) is the protocol used to share files systems on Unix/Linux machines.
* NFS allows a computer to share 1 or more directories with computers on the network, so they can read/write files to directories.
* NFS can share an entire operating system's directory tree with clients(_thin clients_) that will use it to boot.
* Thin clients are implemented to avoid maintenance of each OS on each machine.
* For other types of operating systems on network the recommendation is using data sharing protocol understood by all.
* _Samba_,compatible with all operating systems, uses a protocol for sharing files or printers over the network.
* _Domain controller_(central server) is a service by _Microsoft's Active Directory_ manages access to different local and remote resources. 
* Linux workstations can use a domain controller by using Samba or an authentication subsystem called * SSSD.
* Samba version 4 can work as a dc on heterogeneous networks.
* _Nextcloud _and _ownCloud_ are cloud computing solutions capable of providing methods of web based data sharing.
* _Netxtcloud_ is a spin-off(_fork_) of _ownCloud_.
* Shared features = file sharing/sync, collaborative workspaces, calendar, contacts and mail, all through desktop, mobile/web interfaces.
* Nextcloud has private audio/video conferencing. ownCloud focuses on file sharing/integration with third-party software.
* Many more features are plugins which can be activated later as needed.
* Nextcloud and ownCloud offer paid version with extra features and support that can be installed free on a private server to keep sensitive data.
* As all services need HTTP communication and are written in PHP they must be installed on a previously configured web server, like Apache.
* Enable HTTPS to encrypt all connections when installing NextCloud/ownCloud on a personal server.
***
## Network Admin
* Usually network configuration is done by programs on the router responsible for setting up/checking the network availability. 
* Network services _DHCP(Dynamic Host Configuration Protocol)/DNS(Domain Name System)_ are used for configuration.
* Both can be modified by using the web interface of the router.
* Ability to restrict IP assignment only to known device/associate a fixed IP address to specific machines.
* Choice to change default DNS server of ISP. DNS servers provided by Google or OpenDNS are alternatives.
###  DHCP 
* Assigns IP address to host using a network cable or via a wireless network.
* ISP's DHCP server will provide IP address to requesting device.
* DHCP server in LANs automatically provide IP addresses to all connected devices.
* DHCP not configured or working = manual configuration of each device on network.
* Not pratical to manually set IP address on small/large networks is reason most routers have DHCP server per-configured by default.
### DNS
* Domain names are easier to remember than IP addresses.
* Domain name needs to be translated to an IP address by a DNS server.
* IP address of the DNS server is given by the ISP's DHCP server and used by connected systems to translate domain names to IP addresses.
***
## Programming Languages
* Programs can be a single file or complex system that the OS treats as instructions to be interpreted and performed by processor and other devices.
* Linux systems give developers a chance to understand, modify, or create software that fits their needs.
* Programs begin as text files(_source code_) written in a human-friendly way to describe how the programs work.
* Computer processor can't directly execute this code.
* Interpreted languages = _scripting languages_.
1. _Compiled languages_  use a _compiler_ to convert source code to a _binary file_ which can be executed.
* Programs might have to be re-compiled on different computers because compiled binary is specific to a particular processor.
1. _Interpreted languages_ doesn't need to be previously compiled.
* Interpreter reads source code and executes instructions each time program runs.
* Development is easier and faster but interpreted programs are slower than compiled programs.
### Popular Languages
1. Javascript-used on web pages originally for form validation routines. Create complex apps on servers and mobile devices.
1. C-compiled language related operating systems,particularly Unix. Write any program for almost any device. Advantage flexibility/speed. After compilation program runs only in targeted system. 
* C source code is converted to binary machine code.
1. Java-compiled language, programs written are portable. Java source code converted to _bytecode_ executed in _Java Virtual Machine_.
1. Perl-intepreted language process text content. regular expressions focus for text filtering/parsing.
1. Shell- like Bash shell, is interpreted language, also an interactive interface to run programs. _Shell scripts_ can automate complex or repetitive tasks.
1. Python-interpreted language and good way to start learning programming.
1. PHP-interpreted language, most used as a server scripting language for generating web content. PHP programs produce dynamic content for HTML pages. 
* LAMP is Linux operating system, Apache HTTP server, MySQL(or MariaDB) database and PHP programming.
* LAMP servers are popular for running web servers. All of the programming languages described before can implement such applications too.

## Check for Understanding 
1. Identify if commands are for Debian or Red Hat packaging systems:
* dpkg=   rpm=    apt-get=   yum=   dnf=  
2. What is command to install Blender on Ubuntu? After install, how can you execute program?
3. Which LibreOffice suite app can be used for electronic spreadsheets?
4. Name the open source browser for the development of Chrome.
5. What is the most popular app for editing SVG files in Linux systems?
6. Name the app for opening and editing each of the file formats:
* png=   doc=   xls=   ppt=   wav=
7. Name software package for sharing files between Windows and Linux machines on a local network.  
## Exploring Questions
1. How could you automatically remove package named _cups_ and its configuration files from DEB system? 
2. Which software package can convert TIFF to JPEG at the command line?
3. Which software package is needed to open Microsoft Word docs sent by a Windows user?

***
## Check for Understanding Answers
1. Identify if commands are for Debian or Red Hat packaging systems:
* dpkg=Debian   rpm=Red Hat    apt-get=Debian   yum=Red Hat  dnf=Red Hat 
2. What is command to install Blender on Ubuntu? After install, how can you execute program?
* apt-get install blender. Executed directly from terminal with command blender or choosing it on app menu.
3. Which LibreOffice suite app can be used for electronic spreadsheets? Calc
4. Name the open source browser for the development of Chrome. Chromium
5. What is the most popular app for editing SVG files in Linux systems? Inkscape
6. Name the app for opening and editing each of the file formats:
* png=Gimp doc=LibreOffice Writer xls=LibreOffice Calc  ppt=LibreOffice Impress   wav=Audacity
7. Name software package for sharing files between Windows and Linux machines on a local network. Samba
## Exploring Answers
1. How could you automatically remove package named _cups_ and its configuration files from DEB system? apt-get purge cups
2. Which software package can convert TIFF to JPEG at the command line? ImageMagick
3. Which software package is needed to open Microsoft Word docs sent by a Windows user? LibreOffice or OpenOffice
