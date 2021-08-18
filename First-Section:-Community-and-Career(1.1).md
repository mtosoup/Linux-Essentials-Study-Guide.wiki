# 1.1 [Changes and Operating System](https://learning.lpi.org/en/learning-materials/010-160/1/1.1/1.1_01/)
## About Linux
* Started by **Linus Torvalds** in 1991 who was **inspired by Unix**.
* **Unix** was for **"small" computers**. "small" means **< $1,000,000**.
* Linus saw **Unix** was **not available on office computers based on x86 platform** so he wanted to solve this problem.
* **Linux **uses ideas of Unix** without Unix code**.
* Linux is **free** to use by anyone.

***

## Distros
* Consists of a **Linux Kernel** + **community-maintained applications**.
* **Optimizes kernel and apps** running on OS.
* Often have distribution-**specific tools** for **administration** and **software installs**.
* **Desktop** environment = **easy** to use. **Servers** = **most efficient** use of resources.
***

### Debian Family
* **Debian Family** uses **dpkg** **package manager** for **software management** on OS.
***Voluntary** community **members maintain packages** installed by package manger.
* **Deb** package **format** **specifies** software **install** and **default configuration**.
* **Package** = software **bundle**, corresponding **configuration**, and **docs** that make **install**, **updates**, and **use easier**.
1.  **Debian GNU/Linux** = **biggest** distro of **Debian family**.
* **Started** by **Ian Murdock** in 1993.
*  **Purpose** = **reliable** OS.
* **Freedom** of user to **use, study, distribute, improve software** of OS.(Richard Stallman's vision)
* **No proprietary** software = **default**.
2. **Ubuntu** created in **2004** by **Mark Shuttleworth** and his team. 
*  Provide a **simple** to use **Linux desktop environment**,**free software** to all, and **cut cost** of pro services.
* **6 month release** schedule and **long-term** support release every **2 years**.
***

### Red Hat Family
* **Made** and **maintained** by **Red Hat** **acquired by** **IBM** in **2019**.
* **Began** in **1994** and became Red Hat Enterprise Linux(**RHEL**) in **2003**.
* **Enterprise solution software** for easily using **Linux** in **professional server environments**.
* **Some elements** are **fee-based subscriptions** or **licenses**.
* Use **rpm package format**.
1. **CentOS** = **free** source code of** RHEL **and **compiles** to a **free distro** **without commercial support**.
* **Optimized **for **server environment** like RHEL.
2. **Fedora **project founded in **2003** **aim**ed at **desktop** computers.
* Initiated and maintained by Red Hat.
* Progressive, new tech adopter, test-bed for new tech that may be included in RHEL.
***



### SUSE Family
* **Unix service provider** founded in **Germany****** in **1992**.
* **Version 1** of **SUSE Linux** released in **1994**.
* **Mostly known for YaST** configuration tool.
* Tool allows **administrators** to **install** and **configure** **software **and **hardware**, **set** up **servers** and **networks**.
* **SUSE Linux Enterprise Server** = **commercial** edition suitable for **enterprise** and **production deployment**.
* Distro can be **server** or **desktop** with **fit-for-purpose packages**.
1. **openSUSE** project = **free** with the **opportunity** to **test** and **develop SUSE**.
***
### Independent Distros
* Some inspired by Red Hat or Ubuntu, some designed to improve a propriety of a system or hardware.
* **Small distros** are designed to **run** in **Linux containers** like **Docker**.
1. **QubesOS** = functions as a **secure desktop** environment.
2. **Kali Linux** = mainly used by **penetration testers** to ****exploit software vulnerabilities****. 
***
## Embedded Systems
* **Combo** of ****computer hardware**** and **software** made to have a **certain function** in a **larger system**.
* Usually **help control other devices**.
* Found in **auto**, **medical**, **military** **apps**.
* To **use embedded systems** a **variety of operating systems** **based** on the** Linux Kernel** was developed.
* Many **Smart devices** have **Linux kernel based OS** running.
* **Embedded software accesses **the **hardware** and** makes** it **usable**.
* **Advantages** of embedded software = **cross vendor** platform **compatible**, **development**, **support**, and **no **license **fee**.
* 2 most popular** embedded software projects** are **Android** and **Raspbian**.
1. **Android** = mainly **mobile OS** by **Google**. **Android Inc**. founded in **2003**.
* **Originally** created as **OS** for **digital cameras**.
* **Bought** by **Google **in **2005** and transformed into **one of** the **largest mobile operating systems**.
* **Base of Android** is **modified Linux kernel** with **added open source software**.
* Used for **touchscreen** devices, **TV**, and** watches**,** game consoles**, **digital cameras**, and **PC**s.
* Available in open source as **Android Open Source Project(AOSP)**.
* **Google** offers **proprietary components** with **open source core of Android**.
* Components include Google Calendar, Google Maps, GMail, Chrome Browser, and Google Play Store which helps with app installation. 
* Almost all shipped **Android mobile devices** in **Europe** and** America **have **proprietary Google software**.
* **Advantages **on embedded devices = OS is **intuitive** and **easy to use with GUI**, easy to find help due to **large development community**, **supported **by most **hardware vendors** with **Android driver**, **cost effective to prototype** a whole system.
2. Raspbian and the Raspberry Pi 
* **Raspberry Pi** = **low cost credit-card sized computer** that can be **used** as a **desktop computer** or in an **embedded Linux system**.
* Raspberry Pi Foundation = educational charity in UK to teach kids to learn programming and computer functionality.
* Can perform tasks and operations of a more complex system based on design and programming.
* **Specialties** of **Raspberry Pi(RaPi)** include **General Purpose Input-Output(GPIO)pins** used to **attach electronics** and **extension boards**.
* **GPIO allows use of RaPi** **as** a **hardware development platform**.
* Used in **DIY projects** and **industrial prototyping** when **developing embedded systems**.
* **RaPi** uses **ARM processors**. Various operating systems, like** Linux**, **run on RaPi**.
* **RaPi OS** is **start**ed from **SD memory card**.(**No HDD**)
* **Raspbian distro** is part of **Debian family**.
* **Raspbian** is **customized for RaPi hardware** and has **35000+ optimized packages**.
* **Kodi** makes **Raspberry** Pi a **media center**.
***
### Linux + Cloud
* **Cloud computing** = **consuming computing resources** by **purchase** from a **public cloud** provider or **running **a **private cloud**.
* **Linux runs 90%** of **public cloud workload**.(2017 report)
* **Every cloud provider** offers **forms** **of Linux**.
* **Usually** offered as **Infrastructure as a Service(IaaS)**.
* **IaaS instances **are **virtual machines** **provisioned** quickly in the **cloud**.
* **Providers offer images** with installations of both **popular Linux distros **along **with their own versions** of **Linux**.
* Cloud **user chooses** an **image** and can **use** a cloud **instance running** their Linux **distribution choice**.
* Cloud **providers add tools to images** to **change installation** to a **specific cloud instance**.
* **Tools** can **extend** the **file systems** of the image to **fit** the **virtual machine's hard disk**.
***
### Check for Understanding
1. How does Ubuntu differ from Debian? List 2 Aspects.
2. What are the most prevalent environments/platforms where Linux is incorporated? List 3 environments/platforms and 1 distro you can use for each.
3. When choosing a Linux distro, What 4 things should you considered?
4. Besides smartphones, list 3 devices that use Android OS.
5. What are 3 advantages of cloud computing?
### Exploring Exercises
1. Which distros are best for a business that wants to reduce licensing costs and keep performance at it highest? Explain choices.
2. What advantages does the Raspberry Pi have and how can they function in business?
3. What are 3 common and 2 different distros offered by AWS and GCP?
***
### Check for Understanding Answers
1. How does Ubuntu differ from Debian? List 2 Aspects.
*  **Ubuntu** is based on a **snapshot of Debian**. However, there are differences between them. One **difference** is **applicability for beginners**. **Ubuntu** is **recommended** for its **ease of use**. **Debian** is recommended for **more advanced users**. The major **difference** is the **complexity of the user configuration **that **Ubuntu doesn’t require during the installation **process. Another **difference** is the **stability** of each distribution. **Debian is more stable** compared to Ubuntu. **Debian receives fewer updates** that are tested in detail and the entire operating system is more stable. **Ubuntu enables** the **user to use the latest releases** of software and all the **new technologies**.
2. What are the most prevalent environments/platforms where Linux is incorporated? List 3 environments/platforms and 1 distro you can use for each.
*  **Smartphone, desktop and server**. Used by **Android on smartphones**. **On desktop and server**, it can be used by any **distribution suitable with the functionality of that machine**, from **Debian, Ubuntu to CentOS and RHEL**.
3. When choosing a Linux distro, What 4 things should you considered?
*  **Cost, performance, scalability, stability**, and the **hardware demand of the system**.
4. Besides smartphones, list 3 devices that use Android OS.
*  **Smart TVs, tablet computers, Android Auto, and smartwatches**.
5. What are 3 advantages of cloud computing?
*  **Flexibility, easy to recover, and low use cost**. Services are **easy to implement and scale**, depending on the business requirements. It enables **businesses to recover from incidents faster and with less repercussions**. It **reduces operation costs**, as it **allows to pay** just for the **resources that a business uses,** on a **subscription-based** model.
### Exploring Answers
1. Which distros are best for a business that wants to reduce licensing costs and keep performance at it highest? Explain choices.
*  **CentOS** is one of the **most suitable** distributions to be used by **business**. It **incorporates** all **Red Hat products**, **while being free** to use. **Ubuntu LTS **releases **guarantee support** for a **longer period of time**. The **stable versions of Debian GNU/Linux **are also used.
2. What advantages does the Raspberry Pi have and how can they function in business?
*  **Raspberry Pi is small, low cost, can handle web traffic, and many other functionalities**. Used as a **server, firewall**, and can be used as the **main board** for robots, and other small devices.
3. What are 3 common and 2 different distros offered by AWS and GCP?
*  **Common distros** are **Ubuntu, CentOS, and RHEL**. **Amazon** has **Amazon Linux and Kali**, **Google **has **FreeBSD and Windows Servers**.