# [Information and Communication Skills and Working in Linux](https://learning.lpi.org/en/learning-materials/010-160/1/1.4/1.4_01/)
## Intro
* Linux has become more appealing to the average user due to the inclusion of a GUI.
* The command line remains an important tool.
***
## User Interfaces
* A graphical user interface or command line can be used to perform tasks on a Linux system.
***

## Desktop Environments
* Linux takes a **modular approach** in **developing systems**.
* Linux offers a **variety of desktop environments** giving users the freedom of choice.
* Two **main environments** are **Gnome and KDE** that have a small difference in approach.
* **Gnome** tries to be **simple** with organized applications.
* **Gnome** apps use **GTK toolkit**(C language).
* **KDE** has **more available apps** and lets **users adjust each configuration setting** to their liking. 
* **KDE **apps use **Qt library**(C++ language).
* Consistently **using** the **same graphical toolkit **to **write apps **makes **apps look similar**, which gives the user a sense comfort.
* The **same graphical library** for highly used** apps** could **save memory space** and speed up loading time.

***

## Command Line
* Graphical terminal emulators are important because they emulate the old style terminals that were the clients connected to a remote machine where computing happened.
* Machines were simple computers without graphics that were used on first version of Unix.
* **Gnome Terminal, Konsole, Xterm** are apps that **give access **to **command line environment** allowing **interaction with** a **shell**.
* Look at app menu of distro when choosing a terminal application.
* The **terminal** can be **access**ed using the **virtual TTY**. Press Ctrl + ALt + F#**. F# represent a function key.
* Some combos might run session manager or graphical environment. Others will show a prompt like below:
<pre>Ubuntu 18.10 arrelia tty3
arrelia login:</pre>
* **arrelia** in this instance, is the **hostname** and **tty3(Ctrl + Alt + F3)** is the **terminal**.
* After entering your login info there will be no graphical environment nor mouse availability without starting X or Wayland. 
***
## Presentations and Projects
* LibreOffice **Impress**, a part of the office suite called LibreOffice, is an open source **tool for presentations**.
* **Impress** can **save PPT/PPTX** files native to **PowerPoint**. **ODP** is **native** Impress **format**.
* ODP is part of Open Document Format which is a international standard for this type of file.
* Everyone can implement the format w/out paying.
* Choice to use other presentation software and take your files with you that will probably be compatible with those newer softwares. 
* Code focused tools for presentations:
1. **Beamer** is a **LaTex class** to create slide presentations using LaTex code. LaTex is typsetting system used for writing scientific documents with complex math symbols.
1. Reveal.js(NPM package) lets you create presentations using the web.
1. GanttProject or ProjectLibre can replace Microsoft Project. Both are compatible with Project Files.
***
## Industry Uses
* **Linux is **utilized in software and Internet industries due to its **stability, flexibility, and performance**.
* **Vendors** can offer **low cost** service with **scalability**.
* Large amount of **Linux system **run in **cloud** on a **IaaS, PaaS, or SaaS model**.
1. Infrastructure as a Service(IaaS) offers **access** to** virtual machines** that are **guest operating systems** on a **host machine** **using** a **hypervisor**.
* **Hypervisor** allows** guest **operating systems to **run** by **separating/managing resources** **on** the **host** to those guests(**virtualization**).
* Pay only for resources in IaaS.
* Xen, KVM, VirtualBox are open source hypervisors. 
* **Xen** is likely the** oldest**. 
* **KVM**, used in **public and private cloud**, is the most **popular** with development sponsored by **RedHat**.
* Oracle's **Virtual Box** is used by **end users** due to its **simplicity**.
* **OpenStack** is an **open source** software that can be **use various hypervisors** for a **IaaS cloud environment on premise**
2. Platform as a Service(**PaaS**) gives users access to a **platform** to **deploy and run applications**.
* Heroku is a PaaS to run code without maintaining containers and virtual machines.
3. Software as a Service(**SaaS**) is usually **subscription-based** and **accessed** in a web **browser**. **Dropbox and Salesforce** are examples.

***
## Privacy Issues
* Almost all browser actions are tracked and analyzed. Security and tracking prevention are important for internet safety.
***
## Cookies
* **Ads of a product follow you** on web when clicked you are sent to product page of store.
* Products placed in a online cart remain waiting to be checked out. **(Cookie tracking)**
* **Small files** websites **save on your computer** to store**/retrieve info** for navigation.
* **Online stores** might store **shopping card IDs** to **identify you** if you return to a store.
* **Ad networks** are companies **offering ads** for e-commerce sites and **monetization** for websites.
* **Bloggers **can make space for **ad networks** to **earn money** from sales generated by ads.
* **Show products** by **saving a cookie** from **ad network** when you **visit or search** for **a product on website**.
* The **network can retrieve info** on cookies **wherever the network has ads**.
* **Social media **implements these** tactics** with their **"Like" or "Share" buttons**.
* Stop this by **disallowing third party** websites to s**tore cookies** on your browser.
* Blocking third party cookies may prevent "legitimate" features from working on sites that rely on them.
* Use a cookie manager to organize and maintain control over cookies.
***
## Do Not Track
* DNT tells websites you don't want to be tracked, but they still decided what to do.
* This is done by adding an extra flag on the header of the HTTP request protocol(DNT: 1) when requesting data from a web server.
***
## "Private" Windows
* Not as private as most think.
* Use **Ctrl + shift + P **in **Firefox**. Use** Ctrl + Shift + N** in **Chrome**.
* Private windows k**eep configuration or data from standard profile**. After **closing** the session **data is deleted** and leaves no trace on computer.
* Private windows allow you to **avoid cookie tracking**.
* Access** email or bank websites** in **private mode** on a **public computer**.
* **Public computer** present **threats **of **malware** or **key loggers**.
***
## Passwords
* Invaders guess simple passwords.
* Making a sentence that reminds you of a service and picking the first letter of each word is a way to create a good password.
* The above method has limitations because so many services require passwords.
* Don't recycle passwords.
* **Password manager** is the most secure approach for passwords which **stores all passwords and usernames** in **encrypted** format. 
* Manager is decrypted with master password.
* Create random passwords when using password manager.
1. **KeePass**-open source manager for storing passwords in encrypted file within file system.
* Transparent due to open source and does use your data. Has ports for Windows, Linux, and macOS.
2. **Bitwarden**-open source manager store data in cloud server.
* Keep devices synchoronized and easy password access via web.
* You can **host** your **own** version of **Bitwarden** and **allow anyone access** providing flexibility and **control** over **how their passwords** are **stored/used**.
***
## Encryption
* Data transferred over internet may be accessed by third parties. 
* Data on physical media can be read by anyone with access.
* Encrypt confidential information.
***
## TLS
* **Transport Layer Security** protocol uses **cryptography** to offer **secure network connections**.
* Replaced Secure Socket Layer(**SSL**) due to its security flaws.
* ** TLS** provides **privacy/authenticity** by using **symmetric** and **public-key cryptography**.
* Above means no snooping or changing your communication with server during the session.
* Look for "lock" symbol on address bar.
* TLS is used on HTTPS protocol(**HTTP over TLS**)-allows **sending sensitive data** through the **web**.
***
## File and E-mail Encyption w/GnuPG
* **GnuPG(GNU Privacy Guard)**-open source **implementation of OpenPGP** an international standard codified in RFC 4880.
* **GnuPG** can** sign, encrypt**, and **decrypt** **texts, emails, files, directories,** and **disk partitions**.
* Uses public-key cryptography to make a pair of files containing public/private key. 
* Public key encrypts data which the private key can decrypt.
* Private key can be used to sign files or email. Digital signature works like a real signature.
* The receiver can view your signature as valid.
* Using **cryptographic hash functionality** GnuPG **guarantees no changes** **after** the **signature **because changes make signature invalid.
***
## Disk Encryption
* Secure data by encrypting your whole disk or partition.
* **Two **methods are **stacked** and **block** device encryption.
1. **Stacked** are done on top of existing filesystem. 
* **Files/Directories** are **encrypted before** storage and **decrypted after **reading.
* Stored content on host system is usually replace by random-looking data but still exist in filesystem.
* **EncFS** is an **easy** to use **stack method **to secure Linux data without requiring root privileges and works on existing filesystems.
2. **Block device** done below filesystem layer making sure all that is written is encrypted.
* Offline the block appears as a big section of random data. 
* Metadata, directory structure, and permissions are encrypted.
* De-facto **standard** for **block** encryption on Linux is **dm-crypt** which is** kernel native** and **used** with **LUKS(Linux Unified Key Setup) **extension.
* LUKS is uses a platform-independent standard for use with different tools.
***
## Check for Understanding
1. When should you use a private window?
2. Describe OpenStack.
3. What are two valid disk encryption software?
4. Select true or false for dm-crypt device encryption:
* Files are encrypted before being written to the disk-
* The entire filesystem is an encrypted blob-
* Only files and directories are encrypted, not symlinks-
* Don’t require root access-
* Is a block device encryption-
5. What is Beamer?
## Exploring Exercises
1. What is lightbeam?
2. What should you remember when using a password manager?
3. Navigate to  [ https://haveibeenpwned.com/]( https://haveibeenpwned.com/) research website and check if your email was included in data leaks.
***
## Check for Understanding Answers
1. When should you use a private window?
* Leave no trace on the computer being used
2. Describe OpenStack.
* Project allowing creation of IaaS.
3. What are two valid disk encryption software?
* EncFS and dm-crypt
4. Select true or false for dm-crypt device encryption:
* Files are encrypted before being written to the disk-True
* The entire filesystem is an encrypted blob-True
* Only files and directories are encrypted, not symlinks-False
* Don’t require root access-False
* Is a block device encryption-True
5. What is Beamer?- A LaTex presentation tool
## Exploring Questions
1. What is lightbeam?
* Mozilla extension to show first and third party sites you interact with upon visiting a URL.
2. What should you remember when using a password manager?
* Memorize your master password and use unique password for various services.
3. Navigate to  [ https://haveibeenpwned.com/]( https://haveibeenpwned.com/) research website and check if your email was included in data leaks.
* Search for email to see if it was included in a public database of stolen credentials. Update passwords if you have been affected.