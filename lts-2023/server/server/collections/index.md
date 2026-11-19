---
"ft:title": "Collections"
"ft:originId": "nuxeo_nxdoc_2023_collections_index"
---
<!-- source: nxdoc\2023\collections\index.html -->

## Functional Overview

Collections are a folder-like document in which you can classify existing documents. Documents are not actually copied or moved into the collection, which only holds a link to the document in its original location.

It enables you to create your own organization of the content without duplicating content and having the size of the content growing uncontrollably.

Depending on your user interface you can access collections by different means.

The list of collections available to you is available from the side menu, in the **Collections** tab.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-tab-web-ui.png" alt="image" width="250"> -->

Click on the collection title to go on the collection and see the list of the documents that are classified in it.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-tab-opened-web-ui.png" alt="image" width="600"> -->

Click on a document to consult it. The main view shows the document. The unfolded side panel shows the content of the collection. You can click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/back-icon-web-ui.png) --> to see the collections list.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-content-expanded-web-ui.png" alt="image" width="600"> -->

<!--
JSF Instructions
**JSF UI**
-->

### Collecting Documents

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

<!--
JSF Instructions
**Collecting documents in JSF UI**
-->

### Creating Collections

There are two ways to create a collection:

- Like any other document, using the button <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-overview/create_button.png" alt="image" width="30"> -->: Just fill in the creation form and the collection is created in the current workspace / folder.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/new-collection-web-ui.png" alt="image" width="400"> -->

- Directly from the Add to collection popup: Fill in the label of the collection to be created and hit the **Enter** key on your keyboard: the collection is created, while existing collections are displayed in the drop down list.

    !!! Tip
        The collection is created in your personal workspaces, in a My Collections folder.



<!--
JSF Instructions
**Creating collections in JSF UI**
-->

### Sharing a Collection

Sharing a collection means [giving permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_permissions_index) to users on the collection. Collections created in the default domain in a shared workspace or folder are automatically shared to all the workspace or folder's users, following the rights inheritance principle.

Collections created in your personal workspace are private by default. You must grant the needed permissions on the collection if you want to share it. Granting permissions to a collection makes the collection available to users from their Home. The list of documents displayed inside the collection depends on the permissions of the user on each of the documents.

Besides the generic permissions, collection have a specific right, called "can collect". When you share a collection, you can choose to:

- **Give read access**: By giving them Read permission, you enable users to see the collection in their Home and the documents inside it depending on their permissions on each document;
- **Enable users to add documents to the collection**: By giving the permission "Can collect", you enable users to add documents to the collection and remove them;
- **Give edit access**: By giving the Edit permission, you enable users to add documents to the collection, remove them and to edit the collection (i.e. title, description, etc.);
- **Make them manager for the collection**: By giving them Manage everything permission, you enable users to manage the content of the collection and who can access it.

### Removing Documents from a Collection

To remove a document from a collection click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete.png) --> of the collection from the document view.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-doc-widget_web-ui.png" alt="image" width="300"> -->

To remove several documents from a collection:

1. Go to the **Collections** tab in your side menu.
2. Click on the collection name that you want to manage.
3. Select the documents to remove individually using the checkboxes, by selecting a first document then pressing shift + click on the latest document to select a range, or by [selecting all documents](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-bulk-actions_index).
4. In the selection header, click on the **Remove from collection** icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete-circle-icon_web-ui.png) -->.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/remove-from-collection-web-ui.png" alt="image" width="600"> -->

In both ways documents are immediately removed from the collection.

<!--
JSF Instructions
**JSF UI**
-->

### Favorites

Favorites is a particular [collection](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_collections-web-ui_index) that enables you to bookmark documents.

The list of documents bookmarked as favorites is available:

- On the dashboard in the **Favorite Item** widget

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/favorites/dashboard-favorites-web-ui.png" alt="image" width="450"> -->

- On the **Favorites** Tab in the side menu

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/favorites/favorites-tab-web-ui.png" alt="image" width="300"> -->


Bookmarking documents in your favorites can be done similarly to adding documents to a [collection](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_collections-web-ui_index) and selecting the Favorites collection, or using the Favorites icon <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/icons-index/favorites-icon_web-ui.png" alt="image" width="18"> --> from the document itself.

Once the document is added to your favorites, it will be available in the dashboard and in the Favorites tab.

<!--
JSF Instructions
**On JSF UI**

The list of documents bookmarked as favorites is available:
-->

## Installation and Configuration

The collection module has no specific installation step as it is already included in the default Nuxeo Platform distribution.

## Customization

### How to Implement a New Type of Collection

If you'd like to implement a new collection (for instance to have new metadata) you can simply add the `Collection` facet to your specific document type. You'll therefore be able to use it as a regular collection.

```
  <require>org.nuxeo.ecm.collections.schemas</require>

  <extension target="org.nuxeo.ecm.core.schema.TypeService" point="schema">
    <schema name="yourSchema" src="schemas/xxx.xsd" prefix="xxx" />
  </extension>
  <extension target="org.nuxeo.ecm.core.schema.TypeService" point="doctype">
    <facet name="YourFacet" >
      <schema name="yourSchema" />
    </facet>

    <doctype name="YourDocumentType" extends="Document">
      <facet name="YourFacet" />
      <facet name="Collection" />
    </doctype>

  </extension>
```

### NotCollectionMember Facet

All documents can be added to a collection except:

- Documents with the facet `SystemDocument`
- Documents with the facet `NotCollectionMember`

By default, documents of type `Collection`, `WorkspaceRoot`, `TemplateRoot`, `SectionRoot`, `Domain` and `Root` have the facet `NotCollectionMember`. Please see [collection-core-types-contrib.xml](https://github.com/nuxeo/nuxeo-features/blob/master/nuxeo-platform-collections/nuxeo-platform-collections-core/src/main/resources/OSGI-INF/collection-core-types-contrib.xml) for more details.

### Plugging Business Rules to Collection Specific Events

Several [events](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_events-and-messages_index) related to collections are available:

- `beforeAddedToCollection`
- `addedToCollection`
- `beforeRemovedFromCollection`
- `removedFromCollection`

The collection reference is available in the event context map. For example, within an event listener which starts an automation chain, you can fetch the collection as described below:

```
- Document.Fetch:
    value: "@{Event.context.getProperty(\"collectionRef\").reference()}"
```

### Synchronizing a Collection with Nuxeo Drive

To do so you need to add the following XML contribution with [either Nuxeo Studio or a custom bundle](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index):

```
<component name="org.nuxeo.drive.actions.collections">
    <require>org.nuxeo.drive.actions</require>
        <extension target="org.nuxeo.ecm.platform.actions.ActionService"
    point="filters">
        <filter id="can_sync_current_doc" append="true">
        <rule grant="true">
                <type>Collection</type>
        </rule>
        </filter>
        </extension>
</component>
```

!!! Caution
    **Limitation:** With this configuration you won't be able to unsynchronize a collection as usual using the icon as this icon will stay grey: .<br> Yet you can always unsynchronize the collection from the Nuxeo Drive tab in the user Home.

    ![image](../images/drive_synced.png)

    <!-- ![image](https://doc.nuxeo.com/assets/client-apps/810/nuxeo-drive/drive_unsynced.png) -->


**Notes:**

- Files or folders created in the locally synchronized collection folder will not be added to the collection server-side. For now we have no mechanism to choose their path in the hierarchy.
- Please be aware that all the limitations applied to [online editing with Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index) apply to synchronized collections.

## Core Implementation

A collection holds the list of references of the documents it contains. Conversely, a document holds the list of references of the collections it belongs to.

Collection operation are offered by the [CollectionManager.java](https://github.com/nuxeo/nuxeo-features/blob/release-6.0/nuxeo-platform-collections/nuxeo-platform-collections-core/src/main/java/org/nuxeo/ecm/collections/api/CollectionManager.java) service.

Because a collection can potentially contain a large number of documents and, to a lesser extent, a document can belong to many collections, some tasks are performed asynchronously.

For instance, when deleting a collection, an asynchronous work will update the documents it contains to remove the reference of the deleted collection. In the same way, when a document is removed, an asynchronous work will update the collection it belonged to in order to remove the reference of the deleted document.

Finally, when copying a collection, an asynchronous work will also duplicate its content.

**Related Documentation**

- [Collections user documentation](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_collections-web-ui_index)
- [Nuxeo Drive documentation](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index)
- [How to Manually Initialize or Deploy a Nuxeo Drive Instance](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_how-to-manually-initialize-or-deploy-a-nuxeo-drive-instance_index)
