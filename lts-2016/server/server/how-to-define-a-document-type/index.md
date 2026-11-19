---
"ft:title": "How to Define a Document Type"
"ft:originId": "nuxeo_nxdoc_810_how-to-define-a-document-type_index"
---
<!-- source: nxdoc\810\how-to-define-a-document-type\index.html -->

When you are in the application and you want to create a new document, you need to choose the type of document you want to create:

<img src="../images/DM-user-interface.png" alt="image" width="650">

You can create as many [document types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_essential-nuxeo-platform-terminology_index) as you want with Nuxeo Studio. This how-to explains the different steps to do so.

Since content is at the center of customization, the definition of a new document type is related to many other features of the Nuxeo Platform. This how-to presents the basic steps to create a new document type and provides links to other related customizations with Nuxeo Studio, such as layout definition for instance.

**To create a new content type:**

1. Unfold the **Content Model** item of the Studio tree, click on **Document Types** and click the **New** button.
2. On the creation form:

    1. Fill in the ID, label and description of your document type.

        !!! Tip
            You can override built-in types definition (File, Folder, ...): just create a type with the same name. See the [dedicated how to override existing document types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-override-existing-document-types_index).


    2. Select the document type you want to extend and so inherit from.

        !!! Tip
            Common inheritance choices are Folder for a folderish type and File for a "file-based" document type.


        <img src="../images/doc_type_creation.png" alt="image" width="350">

        Your document type is created. You now need to edit it to indicate all its characteristics: layouts, lifecycle, schema, etc.

3. Fill in the [**Definition** tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index).

    <img src="../images/doc_definition_tab.png" alt="image" width="650">

    !!! Tip
        Click on the question mark to have more information on each of the parameters.


    !!! Tip
        If the icons and lifecycle resources for your document type don't already exist, you can create them from:

        - [**Resources** Studio tree item](https://docs.hyland.com/access?ft:originId=nuxeo_studio_resources_index) for icons;
        - **Content Model** > [**Life Cycles** Studio tree item](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index) for lifecycle.

            <img src="../images/lifecycle.png" alt="image" width="450">



4. Fill the specific metadata you want in the [**Schema** tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index).

    1. Give your schema a name and a prefix (which are the same as the document type name by default).
    2. Add your metadata fields. The name and type of the metadata are the minimum required pieces of information required for a field.

        <img src="../images/doc_type_schema_tab.png" alt="image" width="650">

5. In the **Tabs** tab:

    1. Check the default tabs that should not be displayed for your document type.
    2. If you created new content views, add news tabs in the **Content views** sub-tab.

        <img src="../images/doc_type_tabs_tab.png" alt="image" width="650">

6. Specify the [creation, edition and view forms layouts](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index) in the corresponding tabs:

    1. Drag and drop fields names from the right to the grid.

        <img src="../images/creation_layout_form.png" alt="image" width="650">

    2. Edit the corresponding widget properties.

        <img src="../images/doc_type_layout_widget_editor.png" alt="image" width="350">

        !!! Tip
            If the vocabularies you want to use in your layouts don't exist, you can [create them in the Studio tree item **Vocabularies**](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-add-a-new-vocabulary_index).


7. Click on **Save** to save your content type. After you deploy your customization on the your Nuxeo Platform instance, your new document type is displayed in the **Available document type** popup window.

**Popular How-Tos**

- [How to Override Existing Document Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-override-existing-document-types_index)
- [How to Add Complex Fields on Your Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-add-complex-fields-on-your-document-type_index)
- [How to Enable the Trash Feature](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-enable-the-trash-feature_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-index_index)

**Related Documentation**

- [Documents in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index)
- [Content Repository](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_content-repository_index)
- [Available Facets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_available-facets_index)
- [Lifecycle](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index)
- [Schemas](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index)
