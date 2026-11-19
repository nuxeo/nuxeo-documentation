---
"ft:title": "How to Enable the Trash Feature"
"ft:originId": "nuxeo_nxdoc_910_how-to-enable-the-trash-feature_index"
---
<!-- source: nxdoc\910\how-to-enable-the-trash-feature\index.html -->

The Nuxeo Platform has a trash feature: deleted documents are not actually deleted but moved to the "trash" before being permanently deleted. See [more information about this feature](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_910_deleting-content_index) in the user guide.

To enable the trash feature on your document type, you either need to assign the default lifecycle (which should be the case if you haven't configured it) or, if you've created a custom lifecycle, to provide `delete` transitions to the `deleted` state from each other state. Moreover, in order to be able to restore documents, you must provide an `undelete` transition from the `deleted` state to another state in the lifecycle.

See the sample below:

<img src="../images/default_lifecycle.png" alt="image" width="600">

**Popular How-Tos**

- [How to Override Existing Document Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-override-existing-document-types_index)
- [How to Add Complex Fields on Your Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-add-complex-fields-on-your-document-type_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-index_index)

**Related Documentation**

- [Documents in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index)
- [Content Repository](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_content-repository_index)
- [Available Facets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_available-facets_index)
- [Lifecycle](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index)
- [Schemas](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index)
