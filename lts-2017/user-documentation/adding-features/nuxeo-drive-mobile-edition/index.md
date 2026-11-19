---
"ft:title": "Nuxeo Drive Mobile Edition"
"ft:originId": "nuxeo_userdoc_910_nuxeo-drive-mobile-edition_index"
---
<!-- source: userdoc\910\nuxeo-drive-mobile-edition\index.html -->

Nuxeo Drive Mobile Edition is a Nuxeo add-on that enables the synchronization of folders or workspaces from the Nuxeo Platform on your iOS device.

Here is the big picture of how Nuxeo Drive Mobile Edition works: It enables you to browse the content of the Nuxeo Platform from your device and mark some workspaces or folders to synchronize. Synchronized folders and their content are available offline. The next time you will have an internet access, changes in the Nuxeo Platform are uploaded to your device. You can also mark folders for synchronization from the Platform web interface.

To enable the synchronization of Nuxeo Platform content on your iOS device, you need to install:

- [Nuxeo Drive Mobile Edition](https://itunes.apple.com/fr/app/nuxeo-drive-mobile-edition/id873138083?l=en&mt=8) on your device,
- [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-drive_index) on the server.

## Installing Nuxeo Drive Mobile Edition on Your Device

!!! Note
    To install Nuxeo Drive Mobile Edition you need a device with at least iOS 6 and above.


To be able to synchronize documents on your device, you need to install the Nuxeo Drive Mobile Edition on your device.

To install the application on your device, go to the [AppStore](https://itunes.apple.com/fr/app/nuxeo-drive-mobile-edition/id873138083?l=en&mt=8) and install the Nuxeo Drive Mobile Edition like you usually install application on your device.

## Working with Nuxeo Drive Mobile Edition

### Starting Nuxeo Drive Mobile Edition

After you installed the application, you need to start it manually.

1. Start like any other application by clicking on it. An authentication window pops up.
2. Type the URL of your Nuxeo application with the `/nuxeo/` suffix, your username and your password.
3. Click on **Log in**.

    <img src="../images/ios-drive-login.PNG" alt="image" width="650">

4. Click on **Browse** to start using the application.

!!! Tip
    After you installed the application on your device, it will keep your information (URL, username and password), so you won't need to repeat these steps.


### Setting up Preferences

To set up the preferences:

1. Click on the icon![image](https://doc.nuxeo.com/assets/userdoc/910/icons-index/ preferences.png) at the top right of the page. On this page you can manage the size dedicated to the storage of your files. You can also see your authentication information and **Log out** to the application.

    <img src="../images/ios-drive-preferences.PNG" alt="image" width="650">

2. Click on **Done** to close the preferences.

### Nuxeo Drive Mobile icons

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="../images/orange-cloud.png" alt="" width="30"></th>
<th>Go to the local folders</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/grey-cloud.png" alt=""></td>
<td>Synchronization in progress</td>
</tr>
<tr>
<td><img src="../images/nuxeo_drive_systray_icon_stopping.png" alt="" width="25"></td>
<td>Update all your folders</td>
</tr>
<tr>
<td><img src="../images/folder-info-icon.png" alt="" width="25"></td>
<td>See the local folder menu.</td>
</tr>
<tr>
<td><img src="../images/folder-update-icon.png" alt="" width="25"></td>
<td>See the local folder information. Update the local folder.</td>
</tr>
<tr>
<td><img src="../images/unsync-icon.png" alt="" width="30"></td>
<td>Remove local folder from device.</td>
</tr>
</tbody>
</table>

### Browsing Online and Offline

The Drive Mobile Edition application enables you to browse the content of the Nuxeo Platform.

When you have a network access, you can browse all the platform content (depending on your permissions). When you're offline, only synchronized content is available from your device.

**To browse online**

1. Open the application. You are displayed the online Browse interface.

    <img src="../images/ios-drive-browse.PNG" alt="image" width="650">

2. Click on **Browse** to access the Platform. You can now click on the spaces to navigate in the content.

    <img src="../images/ios-drive-workspaces.PNG" alt="image" width="650">

3. Click on a document to display a preview of the document. You can click on **Open with** to open the document with one of your own applications on your device.

    <img src="../images/ios-drive-preview.PNG" alt="image" width="650">


**To browse offline**

1. Open the application. You are displayed the online Browse interface.
2. Click on <img src="../images/orange-cloud.png" alt="image" width="25">. Only synchronized folders are available. You can now click on your offline folders to navigate in their content.

    !!! Tip
        The offline interface displays all Nuxeo Drive synchronized folders, including those synchronized on your desktop. Nuxeo Drive Mobile Edition doesn't restrict the list of synchronized folders to those synchronized from the application.


    <img src="../images/ios-drive-local-folder.PNG" alt="image" width="650">

3. Click on a document to display a preview of the document. You can click on **Open with** to open the document with one of your own applications on your device.

### Synchronizing a folder

You can only synchronize spaces on which you have [Edit or Manage everything permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_910_managing-permissions_index).

You can synchronize folders:

- From the application (see below),
- From the platform web interface (see the Nuxeo Drive user documentation).

**To synchronize a folder from the application:**

1. Go to the folder that you want to synchronize.

    <img src="../images/ios-drive-sync.PNG" alt="image" width="650">

2. Click on **Sync** next to it.

    The folder and all its content is now available from your device, in the local folders <img src="../images/orange-cloud.png" alt="image" width="25">. You can now consult them from your device, whether you have a connection or not.

    <img src="../images/ios-drive-local-folder.PNG" alt="image" width="650">

    On your Home Nuxeo Drive folder, the space is displayed in the "Synchronization root" section. This is where you can see all the spaces you have synchronized with Nuxeo Drive (either the desktop or mobile edition).

    <img src="../images/nuxeo-drive-home-with-ios.png" alt="image" width="650">


### Updating a Folder

Nuxeo Drive automatically and regularly updates the synchronized folders when it has an Internet connection. However, it is possible to force it to update a folder without waiting for regular updated.

**To update a folder:**

1. Click on the icon <img src="../images/orange-cloud.png" alt="image" width="25"> to go to your local folders.
2. Click on the icon <img src="../images/folder-info-icon.png" alt="image" width="16"> next to the folder that you want to update.
3. Click on **Update.**
4. Confirm by clicking on **Yes.** Your folder content is updated with the changes from the Nuxeo Platform.

### Unsynchronizing a Folder

To unsynchronize a folder from your device, click on the icon <img src="../images/folder-info-icon.png" alt="image" width="16"> and then click on **Remove from device** (<img src="../images/unsync-icon.png" alt="image" width="16">).

<img src="../images/ios-drive-info.PNG" alt="image" width="650">

The folder disappears from your local folders in your application but it's still available on your Nuxeo Platform interface.

### Deleting a document

When you [delete documents from the Platform](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_910_deleting-content_index), they are deleted from your local Nuxeo Drive Mobile folder on your application at the next update.

You can't delete a document from your device, you can only unsynchronize it.

## Uninstalling Nuxeo Drive Mobile Edition on Your Device

You can delete the Nuxeo Drive Mobile Edition application like you usually do with the other applications.

1. Touch and hold the app until all the apps start to wiggle.
2. Click on the <img src="../images/delete-cross.png" alt="image" width="18"> button to delete the app.
3. Click on **Delete** to confirm.

**Related pages in current documentation**

- Nuxeo Drive
- Nuxeo Drive FAQ
