---
"ft:title": "HOWTO: Install the Studio JAR Manually"
"ft:originId": "nuxeo_studio_installing-the-studio-jar-manually_index"
---
<!-- source: studio\installing-the-studio-jar-manually\index.html -->

In some cases, your Nuxeo Platform does not have access to internet. To deploy your Studio configuration, you need to download and install your Studio package manually and restart your server.

1. In the status bar at the bottom of your Studio screen, click on **Download Package**.

    <img src="../images/status-bar-studio.png" alt="image" width="600">

    A snapshot package of your project is generated as a ZIP file. To download a specific version of the Studio project, go to **Source Control** > **Releases and Tags**, select the version you want and click on **Download**.

2. Download the ZIP.
3. To install the Studio package, use the `nuxeoctl mp-install` command and provide the path to the ZIP as the package name.

For more information, see the page [Installing a New Package on Your Instance](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_installing-a-new-package-on-your-instance_index).
