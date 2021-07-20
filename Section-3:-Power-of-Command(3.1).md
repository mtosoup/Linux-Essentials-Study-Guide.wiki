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
* **tar(tape archive)** likely **most used** tool for **archiving** on Linux systems.
* **tar balls** = files created with tar. Apps as source code usually tar balls.
* **Make archive of files used for compression**:
<pre>$ <strong>cd ~/linux_essentials-3.1</strong>
$ <strong>tar cf archiving/3.1.tar compression</strong></pre>
* **c**= **create archive** **f**= **file name **of archive
* Argument after options = name of file to work on.
* Rest of arguments are paths to files/directories you want to add to, list, or extract from the file.
* Example is adding directory compression and its content to archive.
* **View contents of tar ball with -t on tar**:
<pre>$ <strong>tar -tf 3.1.tar</strong>
compression/
compression/bigfile-xz1.xz
compression/bigfile-gz9.gz
compression/hosts.gz
compression/bigfile2
compression/bigfile
compression/bigfile-gz1.gz
compression/bigfile-xz9.xz
compression/bigfile3
compression/bigfile4</pre>
* The - with tar isn't needed with options.
* **Extract file**:
<pre>$ <strong>cd ~/linux_essentials-3.1/archiving</strong>
$ <strong>ls</strong>
3.1.tar
$ <strong>tar xf 3.1.tar</strong>
$ <strong>ls</strong>
3.1.tar  compression</pre>
* **Getting one file from archive. Specify more than one file if needed**:
<pre>$ <strong>cd ~/linux_essentials-3.1/archiving</strong>
$ <strong>rm -rf compression</strong>
$ <strong>ls</strong>
3.1.tar
$ <strong>tar xvf 3.1.tar compression/hosts.gz</strong>
compression/
compression/bigfile-xz1.xz
compression/bigfile-gz9.gz
compression/hosts.gz
compression/bigfile2
compression/bigfile
compression/bigfile-gz1.gz
compression/bigfile-xz9.xz
compression/bigfile3
compression/bigfile4
$ <strong>ls</strong>
3.1.tar  compression
$ <strong>ls compression</strong>
hosts.gz</pre>
* Other than absolute paths(/) at beginning, tar files keep whole path to files.
* 3.1.tar was made with a single directory. Directory will be created in relation to your current directory when extracted.
* **Clarification example**:
<pre>$ <strong>cd ~/linux_essentials-3.1/archiving</strong>
$ <strong>rm -rf compression</strong>
$ <strong>cd ../compression</strong>
$ <strong>tar cf ../tar/3.1-nodir.tar *</strong>
$ <strong>cd ../archiving</strong>
$ <strong>mkdir untar</strong>
$ <strong>cd untar</strong>
$ <strong>tar -xf ../3.1-nodir.tar</strong>
$ <strong>ls</strong>
bigfile   bigfile3  bigfile-gz1.gz  bigfile-xz1.xz  hosts.gz
bigfile2  bigfile4  bigfile-gz9.gz  bigfile-xz9.xz</pre>
* tar manages compression/decompression of archives quickly.
* tar calls a compression tool to add to compression algorithm.
* bzip2 uses j. xz uses J. gzip uses z. 
* Example **using options to manage archives by adding options to compression algo**:
<pre>$ <strong>cd ~/linux_essentials-3.1/compression</strong>
$ <strong>ls</strong>
bigfile   bigfile3  bigfile-gz1.gz  bigfile-xz1.xz  hosts.gz
bigfile2  bigfile4  bigfile-gz9.gz  bigfile-xz9.xz
$ <strong>tar -czf gzip.tar.gz bigfile bigfile2 bigfile3</strong>
$ <strong>tar -cjf bzip2.tar.bz2 bigfile bigfile2 bigfile3</strong>
$ <strong>tar -cJf xz.tar.xz bigfile bigfile2 bigfile3</strong>
$ <strong>ls -l | grep tar</strong>
-rw-r--r-- 1 bob bob  450202 Jun 27 05:56 bzip2.tar.bz2
-rw-r--r-- 1 bob bob  548656 Jun 27 05:55 gzip.tar.gz
-rw-r--r-- 1 bob bob  147068 Jun 27 05:56 xz.tar.xz</pre>
* .tar files above have been compressed because of various sizes seen.
* Compressed .tar archives should have second extension showing algorithm used.
1. .xz for xz, .bz for bzip2, .gz for gzip.  .tgz used sometimes.
* **Include u option to add files to existing uncompressed tar archives**:
<pre>$ <strong>cd ~/linux_essentials-3.1/compression</strong>
$ <strong>ls</strong>
bigfile   bigfile3  bigfile-gz1.gz  bigfile-xz1.xz  bzip2.tar.bz2  hosts.gz
bigfile2  bigfile4  bigfile-gz9.gz  bigfile-xz9.xz  gzip.tar.gz    xz.tar.xz
$ <strong>tar cf plain.tar bigfile bigfile2 bigfile3</strong>
$ <strong>tar tf plain.tar</strong>
bigfile
bigfile2
bigfile3
$ <strong>tar uf plain.tar bigfile4</strong>
$ <strong>tar tf plain.tar</strong>
bigfile
bigfile2
bigfile3
bigfile4
$ <strong>tar uzf gzip.tar.gz bigfile4</strong>
tar: Cannot update compressed archives
Try 'tar --help' or 'tar --usage' for more information.</pre>
***
## Managing ZIP 
* Work with Windows using ZIP files. Comparable to tar file.
* Work with ZIP files using **zip/unzip** on **Linux systems**.
* **Example creating, zipping, and unpacking ZIP file**:
<pre>$ <strong>cd ~/linux_essentials-3.1</strong>
$ <strong>mkdir zip</strong>
$ <strong>cd zip/</strong>
$ <strong>mkdir dir</strong>
$ <strong>touch dir/file1 dir/file2</strong></pre>
* **Packing files with zip**:
<pre>$ <strong>zip -r zipfile.zip dir</strong>
  adding: dir/ (stored 0%)
  adding: dir/file1 (stored 0%)
  adding: dir/file2 (stored 0%)
$ <strong>rm -rf dir</strong></pre>
* **Unpack ZIP file with unzip**:
<pre>$ <strong>ls</strong>
zipfile.zip
$ <strong>unzip zipfile.zip</strong>
Archive:  zipfile.zip
   creating: dir/
 extracting: dir/file1
 extracting: dir/file2
$ <strong>find</strong>
.
./zipfile.zip
./dir
./dir/file1
./dir/file2</pre>
* Use **-r** when adding directory to ZIP file to **include contents** of a directory.
***
## Check for Understanding Questions
1. Name tools used to create each file.
* archive.tar-           archive.tgz-              archive.tar.xz
2. Tell whether file is archived or compressed based on extension.
* file.tar-          file.tar.bz2-            file.zip-        file.xz-
3. Add a file to a gzip compressed tar file.
4. What is the option for tar to include beginning / in absolute paths?
5. Are various compression levels supported with zip?
***
## Exploring Questions
1. Does tar support globs in file list when extracting files?
1. How do you check if a decompressed file is the same as before compression?
1. What is the result of trying to extract a file from tar archive that exist already?
1. What way can you extract archive.tgz without tar z option?
***
## Check for Understanding Questions
1. Name tools used to create each file.
* archive.tar-tar      archive.tgz-tar,gzip     archive.tar.xz-tar,xz
2. Tell whether file is archived or compressed based on extension.
* file.tar-arc file.tar.bz2-arc,com  file.zip-arc,com    file.xz-com
3. Add a file to a gzip compressed tar file.
* Decompress with gunzip, add file with tar uf, compress with gzip
4. What is the option for tar to include beginning / in absolute paths?
* -P, --absolute-names Don't strip leading slashes from file names
5. Are various compression levels supported with zip?
* Yes, use -#, replace # with numbers 0-9 based on man page.
***
## Exploring Questions
1. Does tar support globs in file list when extracting files?
* Yes, use --wildcards. Place --wildcards after the tar file when using no dash style?
<pre>$ <strong>tar xf tarfile.tar --wildcards dir/file</strong>*
$ <strong>tar --wildcards -xf tarfile.tar dir/file</strong>*</pre>
2. How do you check if a decompressed file is the same as before compression?
* Tools have checksums in file format which is verified when they're decompressed.
3. What is the result of trying to extract a file from tar archive that exist already?
* The version in tar file overwrites file on filesystem.
4. What way can you extract archive.tgz without tar z option?
* Decompress with gunzip first.
<pre>$ <strong>gunzip archive.tgz</strong>
$ <strong>tar xf archive.tar</strong></pre>