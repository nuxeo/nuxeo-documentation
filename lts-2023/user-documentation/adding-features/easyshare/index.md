---
"ft:title": "EasyShare"
"ft:originId": "nuxeo_userdoc_2023_easyshare_index"
---
<!-- source: userdoc\2023\easyshare\index.html -->

The [EasyShare package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/easyshare) is an addon for the Nuxeo platform which enables sharing files from the repository with external users not requiring a login.

It allows you to create EasyShare folders in which you can either create documents or make them available from the folder for public sharing. Anyone having the public URL to the EasyShare folder can then download its content without having to log in to the Nuxeo Platform.

## Creating an EasyShare Folder

1. Navigate to a Workspace and click on the **New** button, then click on EasyShare Folder in the pop-up.
2. Fill in the Folder's creation form and click on the **Create** button.

    **EasyShare Folder creation parameters**

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Field</th>
    <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td>Title</td>
    <td>It will be visible to your recipients in the EasyShare folder public view.</td>
    </tr>
    <tr>
    <td>Expiration Date</td>
    <td>Determines until which day the EasyShare folder in the will be available. After this date, the folder will still exist in Nuxeo but will show as expired when attempting external access.</td>
    </tr>
    <tr>
    <td>Active notification</td>
    <td>If this option is checked, a notification is sent to the contact email when a document is downloaded from the EasyShare folder.</td>
    </tr>
    <tr>
    <td>Share Comment</td>
    <td>The message displayed on the EasyShare folder public view.</td>
    </tr>
    <tr>
    <td>Contact Email</td>
    <td>The email address to which an email will be sent each time a document is downloaded. People who can access the EasyShare folder can also use it to contact someone from the organization.</td>
    </tr>
    </tbody>
    </table>

    The EasyShare folder is created. You can now create new documents in it or share existing documents in it.


## Adding Documents to an EasyShare Folder

The EasyShare folder is a specific type of [collection](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_collections-web-ui_index). To add documents to an EasyShare folder, follow the same steps as if you were adding a document to a collection, by clicking the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/add_to_collection.png) --> on the document or the EasyShare folder or by clicking the **Add to Collection** button from the workspace Content tab.

Depending on the modules you have enabled on your Nuxeo Platform, you can create the following documents in an EasyShare folder:

- Files
- Pictures
- Audio
- Videos

## Sharing an EasyShare Folder

You can share your EasyShare folder by sending the **Public URL** available from the icon **<!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/share.png) -->**. Anyone with the URL can access the EasyShare folder and download the documents that are in it.

An email alert is sent to the Contact email of the folder each time a file is downloaded.

## Accessing an EasyShare Folder

By clicking on the link to the EasyShare Folder, you access a particular EasyShare folder without having to login to the Nuxeo Platform.

<img src="../images/4d496c06-a31b-4f65-b93b-0798fe968727.png" alt="Easyshare shared folder" width="650">

## Future Improvements

If you want more information about the future evolutions and improvements, see [this JIRA filter](https://jira.nuxeo.com/issues/?jql=project%20%3D%20NXP%20AND%20resolution%20%3D%20Unresolved%20AND%20component%20%3D%20%22EasyShare%22).

**Related Documentation**

- [EasyShare Admin Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_easyshare_index)
- [Collections](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_collections-web-ui_index)
