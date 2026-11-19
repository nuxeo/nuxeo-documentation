---
"ft:title": "Installing the Nuxeo Platform on Mac OS"
"ft:originId": "nuxeo_nxdoc_1010_installing-the-nuxeo-platform-on-mac-os_index"
---
<!-- source: nxdoc\1010\installing-the-nuxeo-platform-on-mac-os\index.html -->

On Mac OS, you can install the Nuxeo Platform using two different packages:

- The `nuxeo-server-<version>-tomcat.zip` archive
- The virtual machine image (VirtualBox or VMware)

## Checking Requirements

Check out the [Installation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installation_index) for detailed steps to check your Java version and install it.

## Installing the Nuxeo Platform From the .zip Archive

Installing the Nuxeo Platform using the .zip package installs the Nuxeo Platform only. External dependencies must be installed separately.

**To install the Nuxeo Platform zip archive:** Unzip the .zip archive using your favorite tool.

**What's next?** You want to evaluate the application? You can now [start the server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_server-start-and-stop_index). You want to do a complete installation, compatible for a production environment? You should now [prepare your environment](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_setup-best-practices_index).

## Installing the Nuxeo Platform Using Homebrew

If you are not familiar with Homebrew, you can have a look at [their documentation](http://brew.sh/).

To install Nuxeo using Homebrew:

```
brew install nuxeo
```

The nuxeo.conf file will be in located in `/usr/local/etc/nuxeo.conf`. You can now start your server with [nuxeoctl](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeoctl-and-control-panel-usage_index) as it is added in your PATH.

## Installing the Nuxeo Platform Using Docker

If you are familiar with docker, you can also get the Nuxeo Docker image, you can find more information on [Docker hub](https://hub.docker.com/_/nuxeo/).

You can also have a look to [Setting up your Nuxeo](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_setting-up-your-nuxeo-environment_index) page which explain more about usage of Nuxeo Docker image.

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
