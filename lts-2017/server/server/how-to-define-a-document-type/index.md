---
"ft:title": "How to Define a Document Type"
"ft:originId": "nuxeo_nxdoc_910_how-to-define-a-document-type_index"
---
<!-- source: nxdoc\910\how-to-define-a-document-type\index.html -->

!!! Tip
    Follow the related [course](https://university.hyland.com/courses/e4127) on Hyland University.


## Introduction

When you are in the application and you want to create a new document, you need to choose the type of document you want to create:

<img src="../images/DM-user-interface-WebUI.png" alt="image" width="650">

You can create as many [document types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_essential-nuxeo-platform-terminology_index) as you want with Nuxeo Studio. This how-to explains the different steps to do so.

Since content is at the center of customization, the definition of a new document type is related to many other features of the Nuxeo Platform. This how-to presents the basic steps to create a new document type and provides links to other related customizations with Nuxeo Studio, such as layout definition for instance.

## Nuxeo Studio Modeler and Designer

Nuxeo Studio is divided in two sections:

- **Nuxeo Studio Modeler** aims at building the document type definition and structure. More globally, it defines all your custom core components (workflows, lifecycles, document structure, automations...).
- **Nuxeo Studio Designer** allows you to configure the associated document type layouts for the Web UI application (as it is dedicated to all configuration items linked to the user interface).

Nuxeo Studio Designer is dedicated to configure Web UI: if you need to a create a document type layout for JSF UI, then you will have to use Nuxeo Studio Modeler. In this case, you need to ensure Nuxeo JSF UI is selected as one of the target packages of your application definition (to do so go to **Settings** > **Application Definition**).

## Content Type Definition with Nuxeo Studio Modeler

1. Open **Nuxeo Studio Modeler**
2. Unfold the **Content Model** item of the Studio tree, click on **Document Types** and click the **New** button.
3. On the creation form:

    1. Fill in the ID, label and description of your document type.

        !!! Tip
            You can override built-in types definition (File, Folder, ...): just create a type with the same name. See the [dedicated how to override existing document types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-override-existing-document-types_index).


    2. Select the document type you want to extend and so inherit from.

        !!! Tip
            Common inheritance choices are Folder for a folderish type and File for a "file-based" document type.


        <img src="../images/doc_type_creation.png" alt="image" width="350">

        Your document type is created. You now need to edit it to indicate all its characteristics: layouts, lifecycle, schema, etc.

4. Fill in the [**Definition** tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index).

    <img src="../images/doc_definition_tab.png" alt="image" width="650">

    !!! Tip
        Click on the question mark to have more information on each of the parameters.


    !!! Tip
        If the icons and lifecycle resources for your document type don't already exist, you can create them from:

        - [**Resources** Studio tree item](https://docs.hyland.com/access?ft:originId=nuxeo_studio_resources_index) for icons;
        - **Content Model** > [**Life Cycles** Studio tree item](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index) for lifecycle.

            <img src="../images/lifecycle.png" alt="image" width="450">



5. Fill the specific metadata you want in the [**Schema** tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index).

    1. Give your schema a name and a prefix (which are the same as the document type name by default).
    2. Add your metadata fields. The name and type of the metadata are the minimum required pieces of information required for a field.

        <img src="../images/doc_type_schema_tab.png" alt="image" width="650">


## Content Type Layouts with Nuxeo Studio Designer (Web UI)

1. Open Nuxeo Studio Designer.

    <img src="../images/OpenNuxeoStudioDesigner.png" alt="image" width="300">

2. Go to **UI** > **Layouts** > **Local types**. You should see the name of your document type here.

    <img src="../images/local_type_designer.png" alt="image" width="300">

3. Edit the creation layout by selectioning the **create** entry, and press on **Configure** in the lower right corner.
4. Drag and drop all the metadata you need into the main central area;

    <img src="../images/doc_type_designer_layout_creation.png" alt="image" width="650">

5. Save your configuration and repeat the same operations with the edit, import, metadata and view layouts.

    !!! Tip
        Use the *create* mode of the metadata for editable value, and the *view* mode for read-only values).

        <img src="../images/doc_type_edit_view_mode_designer.png" alt="image" width="100">


6. Go to the **Resources** tab

    1. Create the *images* folder and the *doctypes* subfolder (using the **Create** icon, at the bottom of the left panel)

    <img src="../images/doc_type_resources.png" alt="image" width="300">

    1. Import your document type icon, in SVG format, in the `/UI/images/doctypes` folder. The SVG file should have the same name as your document type (`my_custom_doctype.svg` for example).

7. Go to **UI** tab, and open the **Translations menu**
8. Create a `messages.json` file to translate your document type name and properties

    <img src="../images/doc_type_translations_1.png" alt="image" width="650">

    1. For **document type labels**:<br> `"label.document.type.<name_of_your_doctype>":"<label_of_your_document_type>"`
    2. For **document type property**:<br> `"label.doctype.<name_of_your_doctype>.<name_of_your_property>":"<label_of_your_document_type_property>"`

        <img src="../images/doc_type_translations_2.png" alt="image" width="650">


## Content Type Layouts with Nuxeo Studio Modeler (JSF UI)

1. In the **Tabs** tab:

    1. Check the default tabs that should not be displayed for your document type.
    2. If you created new content views, add news tabs in the **Content views** sub-tab.

        <img src="../images/doc_type_tabs_tab.png" alt="image" width="650">

2. Specify the [creation, edition and view forms layouts](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index) in the corresponding tabs:

    1. Drag and drop fields names from the right to the grid.

        <img src="../images/creation_layout_form.png" alt="image" width="650">

    2. Edit the corresponding widget properties.

        <img src="../images/doc_type_layout_widget_editor.png" alt="image" width="350">

        !!! Tip
            If the vocabularies you want to use in your layouts don't exist, you can [create them in the Studio tree item **Vocabularies**](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-add-a-new-vocabulary_index).



## Content Type Deployment

1. Click on **Save** to save your configuration.
2. After you deploy your customization on the your Nuxeo Platform instance, your new document type is displayed in the **Available document type** popup window.

**Popular How-Tos**

- [Customize Document Layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_web-ui-document-layouts_index)
- [How to Override Existing Document Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-override-existing-document-types_index)
- [How to Add Complex Fields on Your Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-add-complex-fields-on-your-document-type_index)
- [How to Enable the Trash Feature](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-enable-the-trash-feature_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-index_index)

**Related Documentation**

- [Documents in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index)
- [Content Repository](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_content-repository_index)
- [Available Facets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_available-facets_index)
- [Lifecycle](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index)
- [Schemas](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index)
