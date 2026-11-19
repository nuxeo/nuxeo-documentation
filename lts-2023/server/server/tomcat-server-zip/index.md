---
"ft:title": "Install Nuxeo With the ZIP Distribution"
"ft:originId": "nuxeo_nxdoc_2023_tomcat-server-zip_index"
---
<!-- source: nxdoc\2023\tomcat-server-zip\index.html -->

## Requirements

You need to check the following items in order to install Nuxeo Platform LTS 2023:

- Get a Nuxeo Online Services account. If not, please check the [Nuxeo Download page](https://www.nuxeo.com/downloads/) and create a trial account.
- Make sure you have a valid Nuxeo Connect token to register your instance. Please check the [Token Management](https://docs.hyland.com/access?ft:originId=nuxeo_studio_token-management_index) documentation page.

!!! Tip
    These steps are not required if you **only** pull the default Nuxeo Docker image.


!!! Tip
    **Hyland University:** Watch the related course on Hyland University:<br> [Nuxeo Platform Quickstart](https://university.hyland.com/courses/e4113)

    <img src="../images/2e9054c7-c6f3-4d2b-ae10-6221e17b3be8.png" alt="university_quickstart.png" width="450">


## General Installation Process

Installing the Nuxeo Platform requires a few steps:

1. Have a look at the Software Requirements in the section below.
2. [Install and Set up the related software](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-and-setting-up-related-software_index). Install and start the Nuxeo Platform server. To understand how to start a Nuxeo Platform server on different environments, you can read and follow one of our recipes:

    - [Installing the Nuxeo Platform on Linux](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-and-setting-up-related-software_index)
    - [Installing the Nuxeo Platform on Windows](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-and-setting-up-related-software_index)
    - [Installing the Nuxeo Platform on macOS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-and-setting-up-related-software_index)


## Software Requirements

The following table lists the *current* requirements for running the Nuxeo Platform from the Tomcat server ZIP archive.

If you have requirements and/or constraints are not reflected below, **do not hesitate to contact the Nuxeo team** to evaluate the feasibility of running Nuxeo on any other environment.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>OS</th>
<th><ul><li>Linux</li> <li>macOS</li> <li>Windows</li></ul></th>
<th>Note: the only limitation on OS nature and version is the ability to install the correct version of the required JDK (see below). It means that while it is commonly reported to run on recent versions of Ubuntu, RHEL, Debian, CentOS, it can also run on any Linux distribution where it is possible to install the required JDK. You may have to adapt the provided startup shell scripts.</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Java</strong></td>
<td><strong>JDK 17</strong> (Azul&#x27;s Zulu OpenJDK or Oracle&#x27;s JDK)</td>
<td>See the following documentation: <ul><li>Checking your Java Version</li> <li>How to Install Java</li></ul></td>
</tr>
<tr>
<td><strong>Optional Third-Party Software</strong></td>
<td>Some third party software may be required depending on the conversions capabilities you want to benefit from. The following list is not exhaustive: <ul><li>LibreOffice</li> <li>ImageMagick</li> <li>FFmpeg</li> <li>Docker</li> <li>pdftohtml</li> <li>Ghostscript</li> <li>Exiftool</li></ul></td>
<td>More information on <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-and-setting-up-related-software_index">installing third-party software</a>.</td>
</tr>
</tbody>
</table>

!!! Caution
    Please make sure your system time zone is UTC. [More...](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index)


## Checking Your Java Version

**To check that you have the right version of Java:**

1. Open a terminal:

    - On **Linux** or **macOS**: open a terminal.
    - On **Windows**: press the "Windows" key + r, type `cmd` (or `command`) in the Run window and press "OK" (or open the **Command Prompt** from **Start** > **Programs** > **Accessories** in Windows 7 or entering **Command Prompt** in Cortana in Windows 10)

2. Type `java -version` and press **Enter**. If Java is correctly installed on your computer, the name and version of your Java virtual machine is displayed:

        openjdk version "17.0.4.1" 2022-08-12 LTS
        OpenJDK Runtime Environment Zulu17.36+17-CA (build 17.0.4.1+1-LTS)
        OpenJDK 64-Bit Server VM Zulu17.36+17-CA (build 17.0.4.1+1-LTS, mixed mode, sharing)

    Check in the output that the JDK version is 64 bits.

    If Java is not installed on you computer, it will fail to display the Java version. In this case, install Java (see below).

    If Java is installed but not included in the PATH, it will fail to find the Java command. In that case, you need to add `$JAVA_HOME/bin/` to your PATH (see [How do I set or change the PATH system variable?](http://www.java.com/en/download/help/path.xml)).

    To ensure you installed a Java Development Kit environment, type `javac -version` and press **Enter**.

    If you installed a JDK, the javac version is displayed:

        javac 17.0.4.1

    If you installed a Java Runtime Environment instead of a Java Development Kit, it will fail to find javac and to display the javac version. In this case, install a Java Development Kit (see below).


## Installing Java Development Kit

Java packages and instructions for installation are available from the Azul website:

- [Download](https://www.azul.com/downloads/zulu-community/?architecture=x86-64-bit&package=jdk)
- [Instructions](https://docs.azul.com/zulu/zuludocs/ZuluUserGuide/Title.htm)

As for any software, we very strongly recommend upgrading to the latest bugfix version of the JDK for any given major version.

After installing the Java Development Kit, verify that the `JAVA_HOME` system variable correctly points to the Java Development Kit intended for running the Nuxeo Platform (`JAVA_HOME` should be set if it is not present).

## Installing Nuxeo Platform

Download the ZIP archive from the [Nuxeo distribution download site](https://connect.nuxeo.com/nuxeo/site/connect/distributions) and unzip it using your favorite tool.

<img src="../images/d0115b27-1597-44d0-86f1-3fc036cce797.png" alt="connect_distribution.png" width="650">

Then:

1. Unzip the file,
2. Navigate to the `bin` directory,
3. Register your Nuxeo instance running `nuxeoctl register`,
4. Optionally, install your addons with `nuxeoctl mp-install <package_name>` command line,
5. Start your Nuxeo server with `nuxeoctl start`.

## OS Specificities

### Linux

#### Installation Path

The usual directory into which install the server is `/opt`.

#### Prevent Swapping

Like any Java application you should prevent the JVM Heap from being swapped to disk, which will crush server performance. You have two options here:

- Disable the swap with `sudo swapoff -a` you'll need to edit your `/etc/fstab` to disable swap permanently. Note that before doing this you need to make sure that you have enough memory for all the processes that run on the server (Nuxeo JVM, converters, other custom process and the OS).
- Limit the swapiness of the OS using `sysctl` to set `vm.swappiness=1`.

#### Temporary Folder

While setting `nuxeo.tmp.dir` property in nuxeo.conf, we recommend not to use the system temporary folder `/tmp` because this one can be cleaned up by the operating system. This is the case on Red Hat Enterprise Linux in particular, where `systemd-tmpfiles` service is deleting old files from `/tmp`.

### Windows

#### Unzip the ZIP Distribution

Do not use the Windows built-in ZIP functionality (aka "zipfldr.dll" or "Compressed Folders Module"), it reports incorrect uncompressed size. Recommended: [7-Zip](http://www.7-zip.org/).

#### Installation Path

On Windows in general, and especially on Windows 7 or later versions, it is highly recommended to install your Nuxeo application at the root of a disk (`C:\Nuxeo` for instance), because of rights issues, limitations on paths length, 32/64 bits conflicts,...

**Related Documentation**

- [Server Start and Stop](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_server-start-and-stop_index)
- [Setup Best Practices](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_setup-best-practices_index)
