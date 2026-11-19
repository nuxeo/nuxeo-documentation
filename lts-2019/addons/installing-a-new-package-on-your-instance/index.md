---
"ft:title": "Installing A New Package On Your Instance"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index"
---
<!-- source: nxdoc\1010\installing-a-new-package-on-your-instance\index.html -->

Packages can be installed directly from the Admin tab, from the Marketplace or using the `nuxeoctl` script. Packages can be addons bringing new features or hotfixes providing corrections or small improvements. Some Nuxeo Packages are totally public, not requiring a Nuxeo Online Services account to install them. Others can only be installed on instances [registered on Nuxeo Online Services](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_registering-your-nuxeo-instance_index).

## Online Installation

### Installing a Package Using the nuxeoctl Script

The instructions below provide the steps to follow to install a package using the `nuxeoctl` script, without detailed explanation about `nuxeoctl`. For an overview of this script, please read the page [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeoctl-and-control-panel-usage_index).

For Windows users, use `nuxeoctl.bat` instead of `./nuxeoctl` commands below.

1. Stop your server.

        ./nuxeoctl stop

2. Get the name or ID of the package you want to download. You can get it from the package Marketplace URL: For instance, the ID of the Nuxeo Drive package ([https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-drive?version=1.6.6](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-drive?version=1.6.6)) is `nuxeo-drive-1.6.6`.
3. Install the package.

        ./nuxeoctl mp-install nuxeo-drive-1.6.6

    The server checks possible dependencies.

        Detected Tomcat server.
        Nuxeo home:          /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat
        Nuxeo configuration: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/bin/nuxeo.conf
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/common-base
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/common
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/default

        Optional dependencies [nuxeo-jsf-ui] will be ignored for 'nuxeo-drive-1.6.6'.

        Dependency resolution:
        Installation order (1):        nuxeo-drive-1.6.6
        Unchanged packages (2):        nuxeo-web-ui:1.0.1, nuxeo-spreadsheet:1.2.4
        Packages to download (1):      nuxeo-drive:1.6.6

4. Confirm installation.

        Do you want to continue (yes/no)? [yes] yes

    The package is downloaded and installed.

        Do you want to continue (yes/no)? [yes]
        Downloading [nuxeo-drive-1.6.6]...
        Added nuxeo-drive-1.6.6
        Installing nuxeo-drive-1.6.6

5. Start your server.

        ./nuxeoctl start


#### Alternative Syntax Options

It is possible to ask for installation without specifying a version number. In this case, `nuxeoctl` will retrieve the latest version available compatible with your current Nuxeo Server version.

```
  ./nuxeoctl mp-install nuxeo-drive

  [...]

  Installation order (1):        nuxeo-drive-1.6.6
  Unchanged packages (2):        nuxeo-web-ui:1.0.1, nuxeo-spreadsheet:1.2.4
  Packages to download (1):      nuxeo-drive:1.6.6
```

You can also install several packages in a single command. Package names should be separated with a space.

```
./nuxeoctl mp-install nuxeo-web-ui nuxeo-dam nuxeo-drive

  [...]

  Dependency resolution:
    Installation order (3):        nuxeo-web-ui-1.0.1/nuxeo-dam-6.2.3/nuxeo-drive-1.6.6
    Packages to download (2):      nuxeo-web-ui:1.0.1, nuxeo-drive:1.6.6
    Local packages to install (1): nuxeo-dam:6.2.3
```

If for some reason one of the packages requested can't be installed, nuxeoctl will not install any of them.

```
./nuxeoctl mp-install nuxeo-web-ui nuxeo-drive unknown-package-name

[...]

org.nuxeo.connect.update.PackageException: Package not found: unknown-package-name
```

### Installing a Package from the Admin Tab

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The Admin tab includes a section called **Update Center** from which you can easily install hotfixes, updates, addons and your customizations. The Update Center features a **Packages from Nuxeo Marketplace** tab that shows the list of packages available from the Marketplace and allowing you to install these packages directly from your Nuxeo application.

**To install a package from the Admin tab:**

1. As an administrator (Administrator/Administrator by default), in the **Admin** tab, click on the **Update Center** left tab.
2. Click on the **Packages from Nuxeo Marketplace**. The list of available packages, including hotfixes and addons, is displayed. By default, only packages compatible with your version of the Nuxeo Platform are listed.
3. Optionally, filter the list of packages:

    - Uncheck the **Show only packages compatible with my distribution** box if you want to see all available packages;
    - Check the **Hide local packages** box if you want to hide already downloaded packages from the list.

        <img src="images/Admin-Center-updateCenter.png" alt="image" width="650">

4. Click on the **Download** link of the package you want to install. A download in progress page is displayed while the package is being downloaded.

    <img src="images/package-downloading.png" alt="image" width="350">

    When the download is finished, the list of packages is displayed again and the downloaded package has an **Install** link.

    <img src="images/package-downloaded.png" alt="image" width="600">

    The package is also available from the **Local packages** tab of the Update Center.

5. Click on the **Install** link to start the installation.

    <img src="images/package-installation-start-page.png" alt="image" width="450">

6. Start the installation by clicking on the **Start** button.

!!! Tip
    **Packages with dependencies:** If the package has some missing dependencies, the **Start** button is not displayed. You are displayed a series of steps to install the required dependencies. a. If dependency packages are not already in the Local packages, you need to download them. Click on the **Download all packages** button. Required packages are downloaded. b. Click on the **Installation of package and dependencies** button. A page detailing the packages to be installed is displayed. c. Click on the **Confirm install** button at the bottom of the page.

    <img src="images/package-dependencies-download.png" alt="image" width="350">

    <img src="images/package-dependencies-installation.png" alt="image" width="350">

    <img src="images/package-dependencies-installation-confirmation.png" alt="image" width="400">


Once the installation is done, a confirmation screen is displayed.

1. Click on the **Finish** button.

    <img src="images/package-installation-finish.png" alt="image" width="600">

    You need to restart the application for the installation to be completed.

    <img src="images/package-restart-required.png" alt="image" width="600">

    !!! Tip
        **Hot-reload:** Some packages don't require the server to be restarted to be fully installed. For instance your Nuxeo Studio configuration, when the [dev mode](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index) is activated.


2. Click on the **Restart required** button to restart the server.
3. On the pop-up displayed, click on the **OK** button to confirm restart.

    <img src="images/restart-confirmation-popup.png" alt="image" width="300">

    You're displayed a Restarting page as the server is restarting.

    <img src="images/restarting-page.png" alt="image" width="550">

    The server immediately restarts. The login page will automatically be displayed when the server is restarted.


## Offline Installation

It is possible to install packages available on the Nuxeo Marketplace even if your server is not connected to the Internet. This takes two steps:

1. Download the package from the Marketplace.
2. Install the package using the `nuxeoctl` script or upload it from the Update Center.

### Installing a Package Offline Using the nuxeoctl Script

The instructions below provide the steps to follow to install a package using the `nuxeoctl` script, without detailed explanation about `nuxeoctl`. For an overview of this script, please read the page [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeoctl-and-control-panel-usage_index).

For Windows users, use `nuxeoctl.bat` instead of `./nuxeoctl` commands below.

1. Stop your server.

        ./nuxeoctl stop

2. Install the package by providing the path to the downloaded .zip file.

        ./nuxeoctl mp-install /Users/NUXEO/Downloads/nuxeo-drive-1.6.6.zip

    The server checks possible dependencies.

        Detected Tomcat server.
        Nuxeo home:          /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat
        Nuxeo configuration: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/bin/nuxeo.conf
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/common-base
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/common
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/default
        Added /Users/NUXEO/Downloads/nuxeo-drive-1.6.6.zip

        Optional dependencies [nuxeo-jsf-ui] will be ignored for 'nuxeo-drive-1.6.6'.

        Dependency resolution:
        Installation order (1):        nuxeo-drive-1.6.6
        Unchanged packages (2):        nuxeo-web-ui:1.0.1, nuxeo-spreadsheet:1.2.4

        Do you want to continue (yes/no)? [yes]

    If some dependencies are not already locally available, repeat this step for each required package.

3. Confirm installation.

        Do you want to continue (yes/no)? [yes] yes

    Installation is confirmed.

        Installing nuxeo-drive-1.6.6

4. Start the server.

        ./nuxeoctl start


### Downloading a Package from the Marketplace

!!! Tip
    Depending on the package you want to install, you may need to be logged in to the Marketplace to download the package.


1. On the Nuxeo Marketplace, click on the **Install** button of the package you want to install, then on the download link.

    <img src="images/marketplace-download.png" alt="image" width="600">

2. Save the .zip file on a disk that is accessible by the Nuxeo server or directly on a storage device.

### Installing a Package Offline from the Admin Tab

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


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

Uninstalling a package can be done from a terminal using the `nuxeoctl` script or from the Admin tab.

### Uninstalling a Package Using the nuxeoctl Script

The instructions below provide the steps to follow to uninstall a package using the `nuxeoctl` script. For a overview of this script, please read the page [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeoctl-and-control-panel-usage_index).

1. Stop your server.

        ./nuxeoctl stop

2. In a terminal, get the list of packages available on your Nuxeo server.

        ./nuxeoctl mp-list

3. Copy the name of the id of the package you want to uninstall.
4. Run the uninstallation:

        ./nuxeoctl mp-uninstall nuxeo-dam-6.0.0

    The server checks possible dependencies:

        Detected Tomcat server.
        Nuxeo home:          /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat
        Nuxeo configuration: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/bin/nuxeo.conf
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/common-base
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/common
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/default
        Include template: /Users/NUXEO/Downloads/nuxeo-server-8.10-tomcat/templates/drive

        Dependency resolution:
          Uninstallation order (1):      nuxeo-dam-6.0.0
          Unchanged packages (2):        nuxeo-drive:1.4.1, nuxeo-spreadsheet:1.0.0
          Local packages to remove (1):  nuxeo-dam:6.0.0

        Do you want to continue (yes/no)? [yes]

5. Confirm uninstallation.

        Do you want to continue (yes/no)? [yes] yes

    Uninstallation is confirmed.

        Uninstalling nuxeo-dam-6.0.0

6. Start the server.

        ./nuxeoctl start


### Uninstalling a Package from the Admin Tab

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


1. In the **Admin** tab, go on the **Local packages** tab of the **Update Center**. The list of packages that you have downloaded and possibly installed is displayed.
2. Click on the **Uninstall** link of the package you want to uninstall from your application. A confirmation message is displayed.
3. Click on the **Start** button to confirm you want to uninstall the package.

    <img src="images/AdminCenter-uninstall2.png" alt="image" width="450">

4. When uninstallation is done, click on the **Finish** button.

    <img src="images/AdminCenter-uninstall3.png" alt="image" width="600">

    The list of packages is displayed. You need to restart the application for the uninstallation to be completed.

    !!! Tip
        **Hot-reload:** Some packages don't require the server to be restarted to be fully uninstalled.


    <img src="images/AdminCenter-uninstall4.png" alt="image" width="600">

5. Click on the **Restart server** button and confirm server restart.
6. When the server is restarted, log back in and go the **Local Packages** tab. The uninstalled package now has an **Install** link displayed.

    <img src="images/AdminCenter-uninstall5.png" alt="image" width="600">


**Related Documentation**

- [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeoctl-and-control-panel-usage_index)
- [Admin Tab Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_admin-tab-overview_index)
