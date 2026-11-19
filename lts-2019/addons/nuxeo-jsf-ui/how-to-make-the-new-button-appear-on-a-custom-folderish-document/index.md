---
"ft:title": "HOWTO: Make the New Button Appear on a Custom Folderish Document"
"ft:originId": "nuxeo_nxdoc_1010_how-to-make-the-new-button-appear-on-a-custom-folderish-document_index"
---
<!-- source: nxdoc\1010\how-to-make-the-new-button-appear-on-a-custom-folderish-document\index.html -->

By default, if you create a folderish document type, the **New** button will not be displayed on the default summary view. This page explains how to add it, as well as how to add the **New** button to a custom tab.

## Adding the New Button to the Content Tab

1. In Studio go to your document type definition tab.
2. In the **Accepted Children Types** section, check **Show Create Child Action**.

    <img src="../images/Image4.png" alt="image" width="400">

3. Click on the **Save** button.

## Adding the New Button to a Custom Tab

The steps below explain how to have the same **New** button as the one on the Content tab.

**To add the New button on a custom tab:**

1. In Studio go to your custom tab.
2. Drop the "Toolbar actions" widget in a cell.
3. On the Layout widget editor:

    1. Check the **Hide label** box.
    2. Choose the category "[Folder Toolbar](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions-categories_index)".
    3. In the **Action display** list, select "Button".

4. Click on **Save**. The **New** button will be available in your custom tab.

**Popular How-Tos**

- [HOWTO: Add a New Action Category on a Document Tab](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-add-a-new-action-category-on-a-document-tab_index)
- [HOWTO: Define a Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-define-a-document-type_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-index_index)

**Related Documentation**

- [Actions Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_actions-overview_index)
- [Documents in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index)
- [Tabs in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_tabs_index)
- [User actions categories](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions-categories_index)
