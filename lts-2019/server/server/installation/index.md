---
"ft:title": "Installation"
"ft:originId": "nuxeo_nxdoc_1010_installation_index"
---
<!-- source: nxdoc\1010\installation\index.html -->

The Nuxeo Platform comes in many different packages and can be installed on many operating systems. You may have to install:

- a zip archive (works on any operating system that supports a Java Development Kit),
- a Windows installer (**.exe**),
- a virtual machine image (works on any operating system that supports running VMware or VirtualBox),
- a **.deb** package (works on Linux Debian and Ubuntu).

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="../images/download-document-web-ui.png" alt=""><br> <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_installing-the-nuxeo-platform-on-linux_index">Linux</a></strong> <br></th>
<th><strong><img src="../images/download-document-web-ui.png" alt=""><br> macOS</strong> <br></th>
<th><strong><img src="../images/download-document-web-ui.png" alt=""><br> <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_installing-the-nuxeo-platform-on-windows_index">Windows</a></strong> <br></th>
</tr>
</thead>
</table>

## General Installation Process

Installing the Nuxeo Platform requires a few steps:

1. Have a look at our Hardware and Software Requirements in the section below, as well as our [supported databases](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_compatibility-matrix_index) and [application servers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_compatibility-matrix_index). You may also want to read our page regarding [required storage space](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-estimate-volume-usage_index).
2. [Install and Set up the related software](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-and-setting-up-related-software_index) (unless you deploy on Amazon, the image already includes it).
3. Install and start the Nuxeo Platform server. To understand how to start a Nuxeo Platform server on different environments, you can read and follow one of our recipes:

    - [Installing the Nuxeo Platform on Linux](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-the-nuxeo-platform-on-linux_index)
    - [Installing the Nuxeo Platform on Windows](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-the-nuxeo-platform-on-windows_index)
    - [Installing the Nuxeo Platform on Mac OS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-the-nuxeo-platform-on-mac-os_index)

4. Run the [Configuration Wizard](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_configuration-wizard_index) (not in the case of a standard static WAR).

!!! Tip
    **Hyland University:**

    Watch the related courses on Hyland University

    - [Video on the Installation Concepts](https://university.hyland.com/courses/e4115)
    - [Screenshare on the Installation Process](https://university.hyland.com/courses/e4116).

        <img src="../images/university-installation.png" alt="image" width="450">



## Hardware and Software Requirements

The following table lists the *current* requirements for running the Nuxeo Platform.

If you have requirements and/or constraints are not reflected below, **do not hesitate to contact the Nuxeo team** to evaluate the feasibility of running Nuxeo on any other environment, be it a different JVM, Database, Application server or OS.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Hardware Requirements</th>
<th>Minimum requirement to start a Nuxeo server: <ul><li>2 CPU</li> <li>2 GB RAM</li> <li>1 GB of disk space</li></ul></th>
<th>Note: a production-ready setup for the Nuxeo Platform may require several servers and different hardware sizing, depending on your SLA and planned usage. Contact Nuxeo for more information and for assistance with sizing your production architecture.</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>OS</strong></td>
<td><ul><li>Linux</li><li>macOS</li><li>Windows</li></ul></td>
<td>Note: the only limitation on OS nature and version is the ability to install the correct version of the required JDK (see below). It means that while it is commonly reported to run on recent versions of Ubuntu, RHEL, Debian, CentOS, it can also run on any Linux distribution where it is possible to install the required JDK. You may have to adapt the provided startup shell scripts.</td>
</tr>
<tr>
<td><strong>Java</strong></td>
<td><strong>JDK 8</strong> and <strong>JDK 11</strong> (Oracle&#x27;s JDK or OpenJDK)</td>
<td>See the following documentation: <ul><li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installation_index">Checking your Java Version</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installation_index">HOWTO: Install Java</a></li></ul></td>
</tr>
<tr>
<td><strong>Application Server</strong></td>
<td><ul><li>Tomcat 9.0.14</li></ul></td>
<td>Nuxeo is shipped with an embedded Tomcat server.</td>
</tr>
<tr>
<td><strong>Database</strong></td>
<td><ul><li>MariaDB 10.1 and 10.3</li> <li>MongoDB 3.4 and 4.2</li> <li>MySQL 5.7 and 8.0</li> <li>Oracle 12c and 18c</li> <li>PostgreSQL 9.6 and 11</li> <li>SQL Server 2014 and 2017</li></ul></td>
<td>Nuxeo Platform will likely work with greater versions of the aforementioned databases. Do not hesitate to inform Nuxeo support of your attempts with different versions. More information can be found on the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_database-configuration_index">Database Configuration</a> page.<br> Note that Nuxeo Server is shipped with an embedded H2 database, for quick evaluation purposes. One of the listed databases is required for a production set up or for a more thorough evaluation, like performance testing.</td>
</tr>
<tr>
<td><strong>Authentication and User Management</strong></td>
<td>The Nuxeo Platform provides its own user and group directories and authentication solutions. It is also compatible with multiple cloud and enterprise solutions: <ul><li>LDAP protocol (Open LDAP)</li> <li>Active Directory</li> <li>SAML Providers</li> <li>OpenId</li> <li>Kerberos</li> <li>CAS</li></ul></td>
<td>See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_authentication-and-user-management_index">Authentication and User Management section</a>.</td>
</tr>
<tr>
<td><strong>Optional Third-Party Software</strong></td>
<td>Some third party software may be required depending on the conversions capabilities you want to benefit from. The following list is not exhaustive: <ul><li>LibreOffice</li> <li>ImageMagick</li> <li>FFmpeg</li> <li>Docker</li> <li>pdftohtml</li> <li>Ghostscript</li> <li>Exiftool</li></ul></td>
<td>More information on <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-and-setting-up-related-software_index">installing third-party software</a>.</td>
</tr>
<tr>
<td><strong>Client-Side Requirements</strong></td>
<td>The Nuxeo Platform comes with several applications for business users, which have their own requirements: <ul><li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-jsf-ui_index">JSF UI</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_web-ui_index">Web UI</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index">Nuxeo Drive</a></li></ul></td>
<td></td>
</tr>
</tbody>
</table>

## Checking Your Java Version

**To check that you have the right version of Java:**

1. Open a terminal:

    - On **Linux** or **macOS**: open a terminal.
    - On **Windows**: press the "Windows" key + r, type `cmd` (or `command`) in the Run window and press "OK" (or open the **Command Prompt** from **Start** > **Programs** > **Accessories** in Windows 7 or entering **Command Prompt** in Cortana in Windows 10)

2. Type `java -version` and press **Enter**. If Java is correctly installed on your computer, the name and version of your Java virtual machine is displayed:

        java version "1.8.0_112"
        Java(TM) SE Runtime Environment (build 1.8.0_112-b15)
        Java HotSpot(TM) 64-Bit Server VM (build 25.112-b15, mixed mode)

    Check in the output that the JDK version is 64 bits.

    If Java is not installed on you computer, it will fail to display the Java version. In this case, install Java (see below).

    If Java is installed but not included in the PATH, it will fail to find the Java command. In that case, you need to add `$JAVA_HOME/bin/` to your PATH (see [How do I set or change the PATH system variable?](http://www.java.com/en/download/help/path.xml)).

    To ensure you installed a Java Development Kit environment, type `javac -version` and press **Enter**.

    If you installed a JDK, the javac version is displayed:

        javac 1.8.0_112

    If you installed a Java Runtime Environment instead of a Java Development Kit, it will fail to find javac and to display the javac version. In this case, install a Java Development Kit (see below).


## Installing Java Development Kit

### For Linux Users

```
sudo apt install openjdk-8-jdk
```

You can also download [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) from the Oracle website.

### For macOS Users

Java packages and instructions for installation are available from the Oracle website:

- [Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [Instructions](http://docs.oracle.com/javase/8/docs/technotes/guides/install/mac_jdk.html)

### For Windows Users

**If the required version of Java is not installed on your computer:**

1. Download it from the Oracle website ([Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)) and choose the appropriate platform for your hardware and Windows version.
2. Run the downloaded **.exe** file and follow the instructions displayed.
