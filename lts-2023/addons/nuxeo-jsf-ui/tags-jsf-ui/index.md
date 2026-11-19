---
"ft:title": "Tags"
"ft:originId": "nuxeo_nxdoc_2023_tags-jsf-ui_index"
---
<!-- source: nxdoc\2023\tags-jsf-ui\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


Unlike subjects in the metadata of the document, you don't have to choose tags in a closed list. You are free to apply the tags that describe the document best. However, tags are proposed as you type them, to enable you to use the same tags as the other users and have a consistent tagging of documents. You can add as many tags on documents as you want.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/tags-jsf-ui/tags-summary-tab.png" alt="image" width="650"> -->

You can then use the tag cloud to find all documents that have the same tags.

<!-- ![image](https://doc.nuxeo.com/assets/nxdoc/2023/tags-jsf-ui/tag-cloud.png) -->

Documents can be tagged in workspaces and in sections. When a document is published, the tags applied in the workspaces are published with the document. Users can add a tag on a document as soon as they can access the document, i.e. as soon as they have reading permissions.

To tag a document, go on the **Summary** tab of the document and click on <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/add.gif) --> and type the label you want to add. Click on the suggested label to add an existing tag or on the tag in green to create and add a new one. The tag is immediately added on the document and available in the tag cloud.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/tags-jsf-ui/tags-add.png" alt="image" width="350"> -->

To remove a tag from a document, you need to be the user who added the tag on the document or have at least Edit permission on the document. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete.png) -->. The tag is immediately removed.

### Tags, Versions and Publication

When you [save a document as a new version](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_editing-content_index), the tags that user have put on the document are saved with the version. This means that the archived versions of a document and the document in its current version can have different tags. If you restore a previous version of the document, tags are restored with it and replace the tags from the replaced version.

When you [publish a document](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_publishing-content_index), the tags are copied from the work document to the published document. You can then remove useless tags from either version of the document (work version or published version) without affecting the other one. In case of republication of the document, the tags from the last and previous version are merged so you don't loose any previous or preparatory categorization.

**More documentation about tags**

- [Tags developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_tagging_index)
