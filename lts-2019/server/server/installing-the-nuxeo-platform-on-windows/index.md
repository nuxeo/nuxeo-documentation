---
"ft:title": "Installing the Nuxeo Platform on Windows"
"ft:originId": "nuxeo_nxdoc_1010_installing-the-nuxeo-platform-on-windows_index"
---
<!-- source: nxdoc\1010\installing-the-nuxeo-platform-on-windows\index.html -->

You can install the Nuxeo Platform on Windows using one of several methods:

- the Windows installer (.exe)
- the ZIP archive (.zip)
- the Virtual Machine Image (.ovf, .vmdk, .vmx)

See our [Download page](https://www.nuxeo.com/downloads/).

## Checking Requirements

Check out the [Hardware and Software Requirements](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installation_index) for detailed steps to check your Java version and install it.

## Installing the Nuxeo Platform from the Windows Installer

The Nuxeo Platform is available with a Windows installer that guides you in the install process.

!!! Note
    The Windows installer requires Administrator privileges.


**To install the application using the Windows installer (.exe):**

1. Double-click on the .exe installer you downloaded<br> A popup window appears.

    <img src="../images/windows-installer-more-info.png" alt="image" width="350">

2. Click on the **More info** link

    <img src="../images/windows-installer-run-anyway.png" alt="image" width="350">

3. Click on **Run anyway** and follow the instructions displayed.

**Installation path**

On Windows in general, and especially on Windows 7 or later versions, it is highly recommended to install your Nuxeo application at the root of a disk (`C:\Nuxeo` for instance), because of rights issues, limitations on paths length, 32/64 bits conflicts,... An installation in another folder could provoke restart issues at end of the [startup wizard steps](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_configuration-wizard_index).

<img src="../images/DM-Windows_installer.png" alt="image" width="300">

!!! Note
    - The Windows installer includes a full JDK installation. You will get an error while installing the **JavaFX** portion. The JavaFX platform is not used by Nuxeo, therefore, when the error appears, click **Close** and continue with the installation.
    - When you launch the Nuxeo services for the first time, you will see an error window that says **pdftohtml.exe** **has stopped working**. To get the pdftohtml utility to work properly, install the **Visual C++ Redistributable for Visual Studio 2012**available on [Microsoft's website](http://www.microsoft.com/en-us/download/details.aspx?id=30679).
    - If you are using PostgreSQL, please review the [PostgreSQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_postgresql_index) document and use the recommended configurations.


**What's next?** You want to evaluate the application? You can now [start the server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_server-start-and-stop_index). You want to do a complete installation, compatible for a production environment? You should now [prepare your environment](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_setup-best-practices_index).

## Installing the Nuxeo Platform from the ZIP Archive

Installing the Nuxeo Platform using the ZIP archive installs the Nuxeo Platform only. External dependencies must be installed separately.

**To install the Nuxeo Platform ZIP archive:**

Unzip the .zip archive.

!!! Caution
    Do not use the Windows built-in ZIP functionality (aka "zipfldr.dll" or "Compressed Folders Module"), it reports incorrect uncompressed size. Recommended: [7-Zip](http://www.7-zip.org/).


**Installation path**

On Windows in general, and especially on Windows 7 or later versions, it is highly recommended to install your Nuxeo application at the root of a disk (`C:\Nuxeo` for instance), because of rights issues, limitations on paths length, 32/64 bits conflicts,... An installation in another folder could provoke restart issues at end of the [startup wizard steps](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_configuration-wizard_index).

**What's next?** You want to evaluate the application? You can now [start the server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_server-start-and-stop_index). You want to do a complete installation, compatible for a production environment? You should now [prepare your environment](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_setup-best-practices_index).

## Installing a Nuxeo Virtual Machine Image

The Nuxeo Platform is available as ready-to-use 64 bits virtual machine images from [nuxeo.com](http://www.nuxeo.com). VM images are available for VMware and Virtual Box. They provide a full environment (OS, database…) and all required dependencies to make the Nuxeo Platform work.

**To install the Nuxeo virtual machine image and start Nuxeo:**

1. Unzip the downloaded package.

    !!! Caution
        Do not use the Windows built-in ZIP functionality (aka "zipfldr.dll" or "Compressed Folders Module"), it reports incorrect uncompressed size. Recommended: [7-Zip](http://www.7-zip.org/).


    You will see a folder with the required file for the virtual machine image to run.

    !!! Tip
        If using VMware Player 14 on Windows, you might have to configure your VMware Player network settings for the image to have network connectivity.


2. Start the virtual machine image in your virtual machine application by double-clicking on it.

    - For the VMware package, double-click on the file "nuxeo.vmx".
    - For the OVF package: in VirtualBox, go to the File menu and choose Import Appliance. Then start the imported virtual machine.The VM image starts.

        <img src="../images/DM-VM-starting.png" alt="image" width="350">

        Then, the Nuxeo application automatically starts.

        <img src="../images/DM-VM-server-starting.png" alt="image" width="350">

        When the Nuxeo application is started, it displays the address at which it is available.

        <img src="../images/DM-VM-server-started.png" alt="image" width="350">

3. In your browser, type the indicated address. The [startup wizard](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_configuration-wizard_index) is displayed to help you configure your application.

    !!! Tip
        **Shell root access:** The password for the `root` and `nuxeo` users are generated the first time you start the virtual machine and are displayed on the console.



**Limitations:**

- As a 64 bits virtual image, it cannot be installed on a 32 bit system.
- MP4 video conversion is not supported because of distribution rights limitations.

**Next Steps**

- [Setup Best Practices](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_setup-best-practices_index)
- [Server Start and Stop](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_server-start-and-stop_index)

**Getting Familiar with the Nuxeo Platform**

- [From the JSF UI to Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_from-the-jsf-ui-to-nuxeo-studio_index)
- [Essential Nuxeo Platform Terminology](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_essential-nuxeo-platform-terminology_index)
- [Discover Nuxeo Platform APIs](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_discover-nuxeo-platform-apis_index)
