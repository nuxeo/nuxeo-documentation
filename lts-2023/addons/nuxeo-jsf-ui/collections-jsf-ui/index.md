---
"ft:title": "Collections"
"ft:originId": "nuxeo_nxdoc_2023_collections-jsf-ui_index"
---
<!-- source: nxdoc\2023\collections-jsf-ui\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


The list of collections available to you is available from your Home, in the **Collections** tab.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/collection-home-tab.png" alt="image" width="650"> -->

Click on the collection title to go on the collection and see the list of the documents that are classified in it.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/collection-content-tab.png" alt="image" width="650"> -->

Click on a document to consult it. You are moved out of the collection to be displayed the document inside its original location.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/collections-summary-widget.png" alt="image" width="650"> -->

## Collecting Documents

Documents can be collected:

- Individually by clicking on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/add_to_collection.png) --> of the document

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/collection-creation-from-form-1.png" alt="image" width="350"> -->

- By batch by selecting documents from their parent and clicking on the **Add to collection** button

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/collection_form_batch.png" alt="image" width="350"> -->

- From the collection itself by clicking the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/add_to_collection.png) --> and searching the documents to collect

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/add-to-collection-suggested-documents.png" alt="image" width="350"> -->


In the first two cases you can select the collection by:

- Browsing the collections in the list
- Starting to type the collection name and select it
- Typing a new collection name to create it.

!!! Tip
    The Collection list shows all the collection you have access to, even collection in which you cannot collect documents. Collections you only have read access to are grayed.


The list of collections the document is available from is displayed on its **Summary** tab.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/collections-summary-widget.png" alt="image" width="650"> -->

## Creating Collections

There are two ways to create a collection:

- Like any other document, using the **New** button: Just fill in the creation form and the collection is created in the current workspace / folder.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/available-documents-workspace.png" alt="image" width="500"> -->

- Directly from the "Add to collection" popup: collections about to be created are displayed with the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/add_document.gif) -->, while existing collections have the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/add_to_collection.png) -->. The collection is created in your personal workspaces, in a **My Collections** folder.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/collection-creation-from-form-1.png" alt="image" width="350"> -->


## Sharing a Collection

Sharing a collection means [giving permissions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-permissions_index) to users on the collection. Collections created in the default domain in a shared workspace or folder are automatically shared to all the workspace or folder's users, following the rights inheritance principle.

Collections created in your personal workspace are private by default. You must grant the needed permissions on the collection if you want to share it. Granting permissions to a collection makes the collection available to users from their Home. The list of documents displayed inside the collection depends on the permissions of the user on each of the documents.

Beside the generic permissions, collection have a specific right, called "can collect". When you share a collection, you can choose to:

- **Give read access**: By giving them Read permission, you enable users to see the collection in their Home and the documents inside it depending on their permissions on each document;
- **Enable users to add documents to the collection**: By giving the permission "Can collect", you enable users to add documents to the collection and remove them;
- **Give edit access**: By giving the Edit permission, you enable users to add documents to the collection, remove them and to edit the collection (i.e. title, description, etc.);
- **Make them manager for the collection**: By giving them Manage everything permission, you enable users to manage the content of the collection and who can access it.

## Removing Documents from a

To remove a document from a collection, either click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete.png) --> of the collection from the **Summary** tab of the document, or select the document in the collection the checkboxes and click on the **Remove from collection** button.

In both ways the document is immediately removed from the collection.

## Favorites

The list of documents bookmarked as favorites is available:

- From your personal workspace in the **Favorites** collection

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/Favorites-personal-workspace.png" alt="image" width="600"> -->

- From your dashboard in a **My Favorites** widget

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/collections-jsf-ui/favorite_widget_dashboard.png" alt="image" width="600"> -->


Bookmarking documents in your favorites can be done like when you add documents to a collection (see previous sections) and selecting the Favorites collection, or using the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/pin.png) --> from the document itself.

**Related Documentation**

- [Collections developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_collections_index)
- [Collections in Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_collections-web-ui_index)
- [Favorites in Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_favorites_index)
