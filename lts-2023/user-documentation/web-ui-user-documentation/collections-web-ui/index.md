---
"ft:title": "Collections"
"ft:originId": "nuxeo_userdoc_2023_collections-web-ui_index"
---
<!-- source: userdoc\2023\collections-web-ui\index.html -->

Collections are a folder-like document in which you can classify existing documents. Documents are not actually copied or moved into the collection, which only holds a link to the document in its original location.

It enables you to create your own organization of the content without duplicating content and having the size of the content growing uncontrollably.

The list of collections available to you is available from the side menu, in the **Collections** tab.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-tab-web-ui.png" alt="image" width="250"> -->

Click on the collection title to go on the collection and see the list of the documents that are classified in it.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-tab-opened-web-ui.png" alt="image" width="600"> -->

Click on a document to consult it. The main view shows the document. The unfolded side panel shows the content of the collection. You can click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/back-icon-web-ui.png) --> to see the collections list.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-content-expanded-web-ui.png" alt="image" width="600"> -->

## Collecting Documents

You can classify any type of document in a collection. You just need to have Read access to the document to be able to collect it. Collecting a document doesn't give you more permissions on the document: your permissions are the one defined on the original parent of the document.

Documents can be collected:

- Individually by clicking on the icon <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/icons-index/add-to-collection-web-ui.png" alt="image" width="16"> --> of the document

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/add-to-collection-web-ui.png" alt="image" width="250"> -->

- [In bulk](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-bulk-actions_index) by selecting documents from a list of documents and clicking on the icon <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/icons-index/add-to-collection-web-ui.png" alt="image" width="16"> --> in the selection header.

In both cases you can select the collection by:

- Browsing the collections in the list
- Starting to type the collection name and select it
- Typing a new collection name to create it

The list of collections the document is available from is displayed on its **View** tab.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-doc-widget_web-ui.png" alt="image" width="300"> -->

## Creating Collections

Collections can be created in workspaces and folders.

There are two ways to create a collection:

- Like any other document, using the button <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-overview/create_button.png" alt="image" width="30"> -->: Just fill in the creation form and the collection is created in the current workspace / folder.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/new-collection-web-ui.png" alt="image" width="400"> -->

- Directly from the Add to collection popup: Fill in the label of the collection to be created and hit the **Enter** key on your keyboard: the collection is created, while existing collections are displayed in the drop down list.

    !!! Tip
        The collection is created in your personal workspaces, in a My Collections folder.



## Sharing Collections

Sharing a collection means [giving permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_permissions_index) to users on the collection. Collections created in the default domain in a shared workspace or folder are automatically shared to all the workspace or folder's users, following the rights inheritance principle.

Collections created in your personal workspace are private by default. You must grant the needed permissions on the collection if you want to share it. Granting permissions to a collection makes the collection available to users from their Home. The list of documents displayed inside the collection depends on the permissions of the user on each of the documents.

Besides the generic permissions, collection have a specific right, called "can collect". When you share a collection, you can choose to:

- **Give read access**: By giving them Read permission, you enable users to see the collection in their Home and the documents inside it depending on their permissions on each document;
- **Enable users to add documents to the collection**: By giving the permission "Can collect", you enable users to add documents to the collection and remove them;
- **Give edit access**: By giving the Edit permission, you enable users to add documents to the collection, remove them and to edit the collection (i.e. title, description, etc.);
- **Make them manager for the collection**: By giving them Manage everything permission, you enable users to manage the content of the collection and who can access it.

## Removing Documents from Collections

To remove a document from a collection click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete.png) --> of the collection from the document view.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-doc-widget_web-ui.png" alt="image" width="300"> -->

To remove several documents from a collection:

1. Go to the **Collections** tab in your side menu.
2. Click on the collection name that you want to manage.
3. Select the documents to remove individually using the checkboxes, by selecting a first document then pressing shift + click on the latest document to select a range, or by [selecting all documents](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-bulk-actions_index).
4. In the selection header, click on the **Remove from collection** icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete-circle-icon_web-ui.png) -->.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/remove-from-collection-web-ui.png" alt="image" width="600"> -->

In both ways documents are immediately removed from the collection.

**Related Documentation**

- [Collections developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_collections_index)
