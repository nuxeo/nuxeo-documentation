---
"ft:title": "Installation"
"ft:originId": "nuxeo_nxdoc_810_installation_index"
---
<!-- source: nxdoc\810\installation\index.html -->

The Nuxeo Platform comes in different packages and can be installed on any operating system. You may have to install:

- a zip archive (works on any operating system),
- a Windows installer (.exe),
- a virtual machine image (works on any operating system),
- a .deb package (works on Linux Debian and Ubuntu).

## General Installation Process

Installing the Nuxeo Platform is done in a few steps:

1. Have a look at our Hardware and Software Requirements in the section below, as well as our supported databases and application servers. You may also want to read our page regarding [required storage space](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-estimate-volume-usage_index).
2. [Install and Set up related required software](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installing-and-setting-up-related-software_index) (unless you deploy on Amazon where the image already includes it).
3. Install and start the Nuxeo Platform server. To understand how to start a Nuxeo Platform server on those various environments you can read and follow one of our recipes:

    - [Installing the Nuxeo Platform on Linux](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installing-the-nuxeo-platform-on-linux_index)
    - [Installing the Nuxeo Platform on Windows](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installing-the-nuxeo-platform-on-windows_index)
    - [Installing the Nuxeo Platform on Mac OS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installing-the-nuxeo-platform-on-mac-os_index)
    - [Deploying Nuxeo on Amazon AWS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_deploying-nuxeo-on-amazon-aws_index)
    - [Deploying as a Standard Static WAR](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_deploying-as-a-standard-static-war_index)

4. Run the [Configuration Wizard](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_configuration-wizard_index) (not in the case of a standard static war).

## Hardware and Software Requirements

The following table lists current requirements for running the Nuxeo Platform. This list is a living one! If you have some constraints that do not fit this grid, do not hesitate to contact the Nuxeo team for evaluating feasibility of running Nuxeo on any other environment, may it be a different JVM, Database, Application server or OS.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Hardware Requirements</th>
<th>Minimum requirement to start a Nuxeo server: 2 CPU, 2 Gb RAM, 300 Mb of disk-space.</th>
<th>Note: a production-ready setup for the Nuxeo Platform may require several servers and different hardware sizing, depending on your SLA and planned usage. Contact Nuxeo for more information and getting help on sizing your production architecture.</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>OS</strong></td>
<td><ul><li>Linux</li><li>macOS</li><li>Windows</li></ul></td>
<td>Note: the only limitation on the OS nature and version is the ability to install the correct version of the required JDK (see below)r. It means that while it is commonly reported to run on recent versions of Ubuntu, RHEL, Debian, CentOS, it can also run on any Linux distribution where it is possible to install the required JDK. You may have to adapt the provided startup shell scripts.</td>
</tr>
<tr>
<td><strong>Java</strong></td>
<td>JDK 1.8.0_112 (Oracle&#x27;s JDK or OpenJDK) and greater</td>
<td>See following documentation: <ul><li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installation_index">Checking your Java Version</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installation_index">How to Install Java</a></li></ul></td>
</tr>
<tr>
<td><strong>Application Server</strong></td>
<td><ul><li>Tomcat 7.0.69</li></ul></td>
<td>Nuxeo is shipped with an embedded Tomcat server.</td>
</tr>
<tr>
<td><strong>Database</strong></td>
<td><ul><li>MariaDB 10.1</li> <li>MarkLogic 8.0</li> <li>MongoDB 3.2</li> <li>MySQL 5.7</li> <li>Oracle 12c</li> <li>PostgreSQL 9.5</li> <li>SQL Server 2014</li></ul></td>
<td>The Nuxeo Platform is likely to work with greater versions of related databases. Do not hesitate to inform the Nuxeo support of your attempts with different versions. More information on the page <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_database-configuration_index">Database Configuration</a>.<br> Note that Nuxeo Server is shipped embedding H2 database, for quick evaluation purpose. One of the listed databases is required for a production set up or for more serious evaluation like performance testing.</td>
</tr>
<tr>
<td><strong>Authentication and User Management</strong></td>
<td>The Nuxeo Platform provides its own users and groups directories and authentication solution. It is also compatible with multiple cloud and enterprise solutions: <ul><li>LDAP protocol (Open LDAP)</li> <li>Active Directory</li> <li>SAML Providers</li> <li>OpenId</li> <li>Kerberos</li> <li>CAS</li></ul></td>
<td>See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_authentication-and-user-management_index">Authentication and User Management section</a>.</td>
</tr>
<tr>
<td><strong>Optional Third-Party Software</strong></td>
<td>Some third party software may be required depending on the conversions capabilities you want to benefit from. The following list is not exhaustive: <ul><li>LibreOffice</li> <li>ImageMagick</li> <li>FFmpeg</li> <li>Docker</li> <li>pdftohtml</li> <li>Ghostscript</li> <li>Exiftools</li> <li>...</li></ul></td>
<td>More information on <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installing-and-setting-up-related-software_index">installing third-party software</a>.</td>
</tr>
<tr>
<td><strong>Client-Side Requirements</strong></td>
<td>The Nuxeo Platform comes with several applications that are used by business users and that have their own requirements: <ul><li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-jsf-ui_index">JSF UI</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_web-ui_index">Web UI</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-drive_index">Nuxeo Drive</a></li></ul></td>
<td></td>
</tr>
</tbody>
</table>

## Checking Your Java Version

**To check that you have the right version of Java:**

1. Open a terminal:

    - On Linux or OS X: open a terminal.
    - On Windows: press "windows" key + r, type `cmd` (or `command`) in the Run window and press "OK" or open the **Prompt command** from **Start** > **Programs** > **Accessories** menu.

2. Type `java -version` and press **Enter**. If Java is correctly installed on your computer, the name and version of your Java virtual machine is displayed:

        java version "1.8.0_66"
        Java(TM) SE Runtime Environment (build 1.8.0_66-b17)
        Java HotSpot(TM) 64-Bit Server VM (build 25.66-b17, mixed mode)

    If Java is not installed on you computer, it fails to display the Java version. Then, you need to install Java (see below).

    If Java is installed but not included in the PATH, it fails to find the Java command. Then, you need to add `$JAVA_HOME/bin/` in your PATH (see [How do I set or change the PATH system variable?](http://www.java.com/en/download/help/path.xml)).


## Installing Java

### For Linux Users

For Ubuntu, no Java 8 package is yet available. You can still download [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) from the Oracle website.

### For OS X Users

Java packages and instructions for installation are available from the Oracle website:

- [Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [Instructions](http://docs.oracle.com/javase/8/docs/technotes/guides/install/mac_jdk.html)

### For Windows Users

**If the required version of Java is not installed on your computer:**

1. Download it from the Oracle website ([Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)) and choose the appropriate platform for your hardware and Windows version.
2. Run the downloaded .exe file and follow the instructions displayed.
