---
"ft:title": "Installing A New Package On Your Instance"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2016"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_810_installing-a-new-package-on-your-instance_index"
---
<!-- source: nxdoc\810\installing-a-new-package-on-your-instance\index.html -->

Packages can be installed directly from the Admin tab, from the Marketplace or using the `nuxeoctl` script. Packages can be addons bringing new features or hotfixes providing corrections or small improvements. Some Nuxeo Packages are totally public, not requiring a Nuxeo Online Services account to install them. Others can only be installed on instances [registered on Nuxeo Online Services](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_registering-your-nuxeo-instance_index).

## Online Installation

### Installing a Package Using the nuxeoctl Script

The instructions below provide the steps to follow to install a package using the `nuxeoctl` script, without detailed explanation about `nuxeoctl`. For an overview of this script, please read the page [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeoctl-and-control-panel-usage_index).

For Windows users, use `nuxeoctl.bat` instead of `./nuxeoctl` commands below.

1. Stop your server.

        ./nuxeoctl stop

2. Get the name or ID of the package you want to download. You can get it from the package Marketplace URL: For instance, the ID of the EasyShare package ([https://connect.nuxeo.com/nuxeo/site/marketplace/package/easyshare?version=1.1.1](https://connect.nuxeo.com/nuxeo/site/marketplace/package/easyshare?version=1.1.1)) is `easyshare-1.1.1`.
3. Install the package.

        ./nuxeoctl mp-install easyshare-1.1.1

    The server checks possible dependencies.

        Detected Tomcat server.
        Nuxeo home:          /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat
        Nuxeo configuration: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/bin/nuxeo.conf
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/common-base
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/common
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/default

        Dependency resolution:
          Installation order (1):        easyshare-1.1.1
          Unchanged packages (2):        nuxeo-web-mobile:1.6.0, nuxeo-spreadsheet:1.0.0
          Packages to download (1):      easyshare:1.1.1

        Do you want to continue (yes/no)? [yes]

4. Confirm installation.

        Do you want to continue (yes/no)? [yes] yes

    The package is downloaded and installed.

        Downloading [easyshare-1.1.1]...
        Added easyshare-1.1.1
        Installing easyshare-1.1.1

5. Start your server.

        ./nuxeoctl start


### Installing a Package from the Admin Tab

The Admin tab includes a section called **Update Center** from which you can easily install hotfixes, updates, addons and your customizations. The Update Center features a **Packages from Nuxeo Marketplace** tab that shows the list of packages available from the Marketplace and allowing you to install these packages directly from your Nuxeo application.

**To install a package from the Admin tab:**

1. As an administrator (Administrator/Administrator by default), in the **Admin** tab, click on the **Update Center** left tab.
2. Click on the **Packages from Nuxeo Marketplace**. The list of available packages, including hotfixes and addons, is displayed. By default, only packages compatible with your version of the Nuxeo Platform are listed.
3. Optionally, filter the list of packages:

    - Uncheck the **Show only packages compatible with my distribution** box if you want to see all available packages;
    - Select a type of package in the drop down list if you want to narrow the list to a package type (addon, hotfix);
    - Check the **Show only new packages** box if you want to hide already downloaded packages from the list.

        <img src="images/Admin-Center-updateCenter.png" alt="image" width="650">

4. Click on the **Download** link of the package you want to install. A download in progress page is displayed while the package is being downloaded.

    <img src="images/package-downloading.png" alt="image" width="350">

    When the download is finished, the list of packages is displayed again and the downloaded package has an **Install** link.

    <img src="images/package-downloaded.png" alt="image" width="600">

    The package is also available from the **Local packages** tab of the Update Center.

5. Click on the **Install** link to start the installation.

    <img src="images/package-installation-start-page.png" alt="image" width="450">

6. Start the installation by clicking on the **Start** button.

    !!! Note
        **Packages with dependencies:**

        If the package has some missing dependencies, the **Start** button is not displayed. You are displayed a series of steps to install the required dependencies.

        1. If dependency packages are not already in the Local packages, you need to download them. Click on the **Download all packages** button.

            <img src="images/package-dependencies-download.png" alt="image" width="350">

            Required packages are downloaded.

        2. Click on the **Installation of package and dependencies** button.

            <img src="images/package-dependencies-installation.png" alt="image" width="350">

            A page detailing the packages to be installed is displayed.

        3. Click on the **Confirm install** button at the bottom of the page.

            <img src="images/package-dependencies-installation-confirmation.png" alt="image" width="600">




Once the installation is done, a confirmation screen is displayed.

Click on the **Finish** button.

<img src="images/package-installation-finish.png" alt="image" width="600">

You need to restart the application for the installation to be completed.

<img src="images/package-restart-required.png" alt="image" width="600">

!!! Tip
    **Hot-reload:** Some packages don't required the server to be restarted to be fully installed.


Click on the **Restart required** button to restart the server.

On the pop-up displayed, click on the **OK** button to confirm restart.

<img src="images/restart-confirmation-popup.png" alt="image" width="300">

You're displayed a Restarting page as the server is restarting.

<img src="images/restarting-page.png" alt="image" width="550">

The server immediately restarts. The login page will automatically be displayed when the server is restarted.

### Installing a Package from the Marketplace

There are two ways to install a package from the Marketplace:

1. installing it directly: this requires to be able to access the Nuxeo server as you're on the Marketplace.
2. Downloading it first, and then installing it on the Nuxeo server.

**To install the package directly from the Marketplace:**

1. On the Marketplace, click on the **Install** button of the package you want to install.

    <img src="images/Marketplace-package-page.png" alt="image" width="600">

    A window pops up.

2. Type the URL of the Nuxeo server on which you want to set up the package (and on which you have administrator credentials). For instance, `localhost:8080`.

    <img src="images/server-address-popup.png" alt="image" width="600">

    Your Nuxeo application opens in a new window.

3. Log in as an administrator, if you are not already. A confirmation page is displayed.
4. Click on the **Start download** button to confirm that you want to download the package.

    <img src="images/package-download-confirmation-1.png" alt="image" width="350">

    You are directed in the Admin tab.

5. Click on the **Confirm and Start download** button to confirm downloading.

    <img src="images/package-download-confirmation-2.png" alt="image" width="500">

    Once the package has been downloaded, you are displayed the **Packages from Nuxeo Marketplace** tab of the Update Center. The package has an **Install** button and is also available from the **Local packages** tab of the Update Center.

6. Install the package by clicking on the **Install** link. A confirmation page is displayed.
7. Click on **Start** to confirm installation.

    <img src="images/package-installation-start-page.png" alt="image" width="350">

    Once the set up is achieved, a message from the server confirms that the installation was performed correctly.

8. If required, restart the server by clicking the **Restart required** button that replaces **Install** and **Remove** buttons. Otherwise, the installation is completed and you're displayed an **Uninstall** button.
9. On the pop-up displayed, click on the **OK** button to confirm restart.

    <img src="images/restart-confirmation-popup.png" alt="image" width="300">

    You're displayed a Restarting page as the server is restarting. The login page is displayed as soon as the server is available again.

    <img src="images/restarting-page.png" alt="image" width="500">


## Offline Installation

It is possible to install packages available on the Nuxeo Marketplace even if your server is not connected to the Internet. This takes two steps:

1. Download the package from the Marketplace.
2. Upload the package from the Update Center or install it using the `nuxeoctl` script.

### Installing a Package Offline Using the nuxeoctl Script

The instructions below provide the steps to follow to install a package using the `nuxeoctl` script, without detailed explanation about `nuxeoctl`. For an overview of this script, please read the page [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeoctl-and-control-panel-usage_index).

For Windows users, use `nuxeoctl.bat` instead of `./nuxeoctl` commands below.

1. Stop your server.

        ./nuxeoctl stop

2. Install the package by providing the path to the downloaded .zip file.

        ./nuxeoctl mp-install /Users/NUXEO/Downloads/easyshare-1.1.1.zip

    The server checks possible dependencies.

        Detected Tomcat server.
        Nuxeo home:          /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat
        Nuxeo configuration: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/bin/nuxeo.conf
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/common-base
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/common
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/default
        Added /Users/NUXEO/Downloads/easyshare-1.1.1.zip

        Dependency resolution:
          Installation order (1):        easyshare-1.1.1
          Unchanged packages (2):        nuxeo-web-mobile:1.6.0, nuxeo-spreadsheet:1.0.0
          Local packages to install (1): easyshare:1.1.1

        Do you want to continue (yes/no)? [yes]

    If some dependencies are not already locally available, repeat this step for each required package.

3. Confirm installation.

        Do you want to continue (yes/no)? [yes] yes

    Installation is confirmed.

        Installing easyshare-1.1.1

4. Start the server.

        ./nuxeoctl start


### Downloading a Package from the Marketplace

!!! Tip
    Depending on the package you want to install, you may need to be logged in to the Marketplace to download the package.


1. On the Nuxeo Marketplace, click on the **Download** link of the package you want to install, in the **Tools** box.

    <img src="images/Marketplace-package-page.png" alt="image" width="600">

2. Save the .zip file on a disc that is accessible by the Nuxeo server or directly on a storage device.

### Installing a Package Offline from the Admin Tab

1. As administrator (Administrator/Administrator by default), in the **Admin** tab, click on the **Update Center** left tab.
2. Click on the **Local packages** tab.
3. Click on the **Upload a package** button. An upload form is displayed just below the tabs.

    <img src="images/package-upload.png" alt="image" width="600">

4. Click on the **Choose file** button to select the downloaded package .zip package file.
5. Click on the **Upload** button. The package is uploaded to the server and ready to be installed.
6. Install the package by clicking on the **Install** link.

    <img src="images/package-downloaded.png" alt="image" width="600">

    A confirmation page is displayed.

7. Click on **Start** to confirm installation.

    <img src="images/package-installation-start-page.png" alt="image" width="500">

    Once the set up is achieved, a message from the server confirms that the installation was performed correctly.

8. If required, restart the server by clicking the **Restart required** button that replaces **Install** and **Remove** buttons. Otherwise, installation is completed and you're displayed an **Uninstall** button.
9. On the pop-up displayed, click on the **OK** button to confirm restart.

    <img src="images/restart-confirmation-popup.png" alt="image" width="300">

    You're displayed a Restarting page as the server is restarting. The login page is displayed as soon as the server is available again.

    <img src="images/restarting-page.png" alt="image" width="500">


## Uninstalling a Package

Uninstalling a package can be done from the Admin tab or from a terminal using the `nuxeoctl` script.

### Uninstalling a Package from the Admin Tab

1. In the **Admin** tab, go on the **Local packages** tab of the **Update Center**. The list of packages that you have downloaded and possibly installed is displayed.

    <img src="images/AdminCenter_local_packages.png" alt="image" width="600">

2. Click on the **Uninstall** link of the package you want to uninstall from your application. A confirmation message is displayed.
3. Click on the **Start** button to confirm you want to uninstall the package.

    <img src="images/AdminCenter-uninstall2.png" alt="image" width="450">

4. When uninstallation is done, click on the **Finish** button.

    <img src="images/AdminCenter-uninstall3.png" alt="image" width="600">

    The list of packages is displayed. You need to restart the application for the uninstallation to be completed.

    !!! Tip
        **Hot-reload:** Some packages don't required the server to be restarted to be fully uninstalled.


    <img src="images/AdminCenter-uninstall4.png" alt="image" width="600">

5. Click on the **Restart server** button and confirm server restart.
6. When the server is restarted, log back in and go the **Local Packages** tab. The uninstalled package now has an **Install** link displayed.

    <img src="images/AdminCenter-uninstall5.png" alt="image" width="600">


### Uninstalling a Package Using the nuxeoctl Script

The instructions below provide the steps to follow to uninstall a package using the `nuxeoctl` script. For a overview of this script, please read the page [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeoctl-and-control-panel-usage_index).

1. Stop your server.

        ./nuxeoctl stop

2. In a terminal, get the list of packages available on your Nuxeo server.

        ./nuxeoctl mp-list

3. Copy the name of the id of the package you want to uninstall.
4. Run the uninstallation:

        ./nuxeoctl mp-uninstall nuxeo-dam-6.0.0

    The server checks possible dependencies:

        Detected Tomcat server.
        Nuxeo home:          /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat
        Nuxeo configuration: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/bin/nuxeo.conf
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/common-base
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/common
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/default
        Include template: /Users/NUXEO/Downloads/nuxeo-cap-6.0-tomcat/templates/drive

        Dependency resolution:
          Uninstallation order (1):      nuxeo-dam-6.0.0
          Unchanged packages (2):        nuxeo-drive:1.4.1, nuxeo-spreadsheet:1.0.0
          Local packages to remove (1):  nuxeo-dam:6.0.0

        Do you want to continue (yes/no)? [yes] 

5. Confirm uninstallation.

        Do you want to continue (yes/no)? [yes] yes

    Unistallation is confirmed.

        Uninstalling nuxeo-dam-6.0.0

6. Start the server.

        ./nuxeoctl start


**Related Documentation**

- [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeoctl-and-control-panel-usage_index)
- [Admin Tab Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_admin-tab-overview_index)
