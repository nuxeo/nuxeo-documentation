---
"ft:title": "HOWTO: Customize the Default Content and Trash Listings - JSF UI"
"ft:originId": "nuxeo_nxdoc_2021_how-to-customize-the-default-content-and-trash-listings_index"
---
<!-- source: nxdoc\2021\how-to-customize-the-default-content-and-trash-listings\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The content displayed in the **Content** tab of a folder is the result of a query that says that we want to display all the documents that:

- are the direct children of the current folder;
- are not "trashed";
- are not hidden in navigation.

You can create new views that will display the results of a query you have customized. This is done using Content views. Then you can choose to use your content view in the **Content** or **Trash** tab of your document types.

**To change the list of documents displayed in the Content and Trash tabs:**

1. Create a [new Content View](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-define-a-new-content-view_index).
2. On the document type definition, click on the **Tabs** tab.
3. Select the content view you want to use for:

    - the "Main content", i.e. the **Content** tab of your document type.
    - the "Trash content", i.e. the **Trash** tab of your document type.

4. Click on **Save**.
