# [Archive Files on Command Line](https://learning.lpi.org/en/learning-materials/010-160/3/3.1/3.1_01/)

## Intro
* Compression reduces amount of space set of data consumes.
* Reduces amount of data sent over network.
* Replaces repeated patterns. Like replace "the" with a symbol.
* Two types = **lossless/lossy**
* Lossless algorithm = compressed then decompressed to original form.
* Lossly algorithm = compressed and can't be recovered. (images,video, audio)
* Archiving= bundle files/directories into a file.(backups,bundling software code)
* Archive and compression often implemented together.
* **tar** = **most common** for **archiving files** on Linux.
* tar doesn't compress files.
* Lossless tools= bzip2, gzip, and xz.
* Each tool uses different algorithm.
* High compression ratio= longer to compress and decompress file.
* Higher compression = more work finding more complex patterns.
* bzip, gzip, and xz can't create file archives.
* Windows archiving/compression are normally bundled.
* Linux has tool for .zip files called zip and unzip.
* zip/unzip not default installs on Linux.
***

## Compression Tools
* During compression, saved disk space depends on nature of data, algorithm used, and compression level.
* Setting up test files:
<pre>$ <strong>mkdir ~/linux_essentials-3.1</strong>
$ <strong>cd ~/linux_essentials-3.1</strong>
$ <strong>mkdir compression archiving</strong>
$ <strong>cd compression</strong>
$ <strong>cat /etc/</strong>* <strong>&gt; bigfile 2&gt; /dev/null</strong></pre>
* Make 3 copies of file:
<pre>$ <strong>cp bigfile bigfile2</strong>
$ <strong>cp bigfile bigfile3</strong>
$ <strong>cp bigfile bigfile4</strong>
$ <strong>ls -lh</strong>
total 2.8M
-rw-r--r-- 1 bob bob 712K Jun 23 08:08 bigfile
-rw-r--r-- 1 bob bob 712K Jun 23 08:08 bigfile2
-rw-r--r-- 1 bob bob 712K Jun 23 08:08 bigfile3
-rw-r--r-- 1 bob bob 712K Jun 23 08:08 bigfile4</pre>
* Compress files with tools:
<pre>$ <strong>bzip2 bigfile2</strong>
$ <strong>gzip bigfile3</strong>
$ <strong>xz bigfile4</strong>
$ <strong>ls -lh</strong>
total 1.2M
-rw-r--r-- 1 bob bob 712K Jun 23 08:08 bigfile
-rw-r--r-- 1 bob bob 170K Jun 23 08:08 bigfile2.bz2
-rw-r--r-- 1 bob bob 179K Jun 23 08:08 bigfile3.gz
-rw-r--r-- 1 bob bob 144K Jun 23 08:08 bigfile4.xz</pre>
* Compressed tools add extension to file names/remove uncompressed files.
* Compressed files smaller than uncompressed files.
* Decompress files with bunzip2, gunzip, and unxz:
<pre>$ <strong>bunzip2 bigfile2.bz2</strong>
$ <strong>gunzip bigfile3.gz</strong>
$ <strong>unxz bigfile4.xz</strong>
$ <strong>ls -lh</strong>
total 2.8M
-rw-r--r-- 1 bob bob 712K Jun 23 08:20 bigfile
-rw-r--r-- 1 bob bob 712K Jun 23 08:20 bigfile2
-rw-r--r-- 1 bob bob 712K Jun 23 08:20 bigfile3
-rw-r--r-- 1 bob bob 712K Jun 23 08:20 bigfile4</pre>
* Compressed file deleted after decompression.
* Higher compression level normally need more memory and CPU cycles = smaller compressed files.
* Lower level need less memory and CPU cycles.
<pre>$ <strong>cp bigfile bigfile-gz1</strong>
$ <strong>cp bigfile bigfile-gz9</strong>
$ <strong>gzip -1 bigfile-gz1</strong>
$ <strong>gzip -9 bigfile-gz9</strong>
$ <strong>cp bigfile bigfile-xz1</strong>
$ <strong>cp bigfile bigfile-xz9</strong>
$ <strong>xz -1 bigfile bigfile-xz1</strong>
$ <strong>xz -9 bigfile bigfile-xz9</strong>
$ <strong>ls -lh bigfile bigfile-</strong>* *
total 3.5M
-rw-r--r-- 1 bob bob 712K Jun 23 08:08 bigfile
-rw-r--r-- 1 bob bob 205K Jun 23 13:14 bigfile-gz1.gz
-rw-r--r-- 1 bob bob 178K Jun 23 13:14 bigfile-gz9.gz
-rw-r--r-- 1 bob bob 156K Jun 23 08:08 bigfile-xz1.xz
-rw-r--r-- 1 bob bob 143K Jun 23 08:08 bigfile-xz9.xz</pre>
* **Unnecessary to decompress **file for every use. Special tools to read text files.
* gzip reads files with version of cat, grep, diff, less, more, and others.
* **gzip tools** have **z** prefix. bzip2 has bz. xz has xz.
* gzip using zcat to read/display compressed file:
<pre>$ <strong>cp /etc/hosts ./</strong>
$ <strong>gzip hosts</strong>
$ <strong>zcat hosts.gz</strong>
127.0.0.1	localhost

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters</pre>
***
## Archiving Tools
* 
***
## Managing ZIP 
* 
***