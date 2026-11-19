---
"ft:title": "Deleting Content"
"ft:originId": "nuxeo_nxdoc_2023_deleting-content_index"
---
<!-- source: nxdoc\2023\deleting-content\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


### Deleting Documents

Only users with "Edit" or "Manage everything" permissions can delete documents from a space.

To delete one or several documents, select them from the **Content** tab of the workspace, click on **Delete** and confirm. The documents are moved to the **Trash** tab of the workspace (available to users with management rights only) and do not appear in the workspace's content list anymore. They are now flagged as trashed (`ecm:isTrashed = 1`).

You can also delete documents using right-click on the document's icon from the **Content** tab of the workspace.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/editing-content/right-click-menu.png" alt="image" width="350"> -->

### Managing Deleted Documents

Users with "Manage everything" permissions can access the workspace's **Trash** and perform one of the following actions:

- Restore documents by selecting them and clicking the **Restore** button. Documents are moved back to the **Content** tab of the workspace and available to users. They get the "project" lifecycle state, even if their lifecycle state before deletion was "approved".

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/deleting-content/trash-tab.png" alt="image" width="600"> -->

- Erase documents by selecting them and clicking the **Permanent delete** button. Documents are permanently erased from the application. They cannot be restored. The [relations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_editing-content_index) to the deleted documents are deleted.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/deleting-content/trash-tab.png" alt="image" width="600"> -->

- Empty the trash by clicking the corresponding button. All deleted documents are permanently erased from the application. They cannot be restored. The [relations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_editing-content_index) to the deleted documents are deleted.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/deleting-content/empty-trash.png" alt="image" width="500"> -->


**Related Documentation**

- [Trash Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_trash-service_index)
