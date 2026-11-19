---
"ft:title": "HOWTO: Define a Document Type"
"ft:originId": "nuxeo_nxdoc_2023_how-to-define-a-document-type_index"
---
<!-- source: nxdoc\2023\how-to-define-a-document-type\index.html -->

!!! Tip
    **Hyland University:**

    Watch the related courses on Hyland University

    - [Course on Document Type Layouts with Studio Designer](https://university.hyland.com/courses/e4040)
    - [Video on a simple Nuxeo Project Creation](https://university.hyland.com/courses/e4114)
    - [Exercises on Nuxeo Studio](https://university.hyland.com/courses/e4127)

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/university/university-studio-exercises.png" alt="image" width="450"> -->



## Introduction

When you want to create a new document in your application, you need to select the type of document you want to create:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/DM-user-interface-WebUI.png" alt="image" width="650"> -->

Nuxeo Studio enables to create as many [document types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_essential-nuxeo-platform-terminology_index) as needed. This how-to explains every step to create your own.

Since content is at the center of our configuration, the definition of a new document type is related to many other features of the Nuxeo Platform.

## Nuxeo Studio Modeler and Designer

Nuxeo Studio consists in:

- **Nuxeo Studio Modeler**: which defines all your custom core components (workflows, lifecycles, document structure, automations...) such as building the definition and structure of your document types.
- **Nuxeo Studio Designer**: which allows you to configure the layouts associated to your document types. It is dedicated to all configuration items linked to the user interface.

## Defining a Document Type

1. Open **Nuxeo Studio Modeler**.
2. Go to **Content Model** > **Document Types** and click on the **New** button.
3. On the creation form:

    1. Fill in the ID, label and description of your document type.

        !!! Tip
            You can override built-in types definition (File, Folder, ...) by creating a type with the same name. See the [dedicated how to override existing document types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-override-existing-document-types_index).


    2. In **Extends**, select the document type to inherit characteristics from.

        !!! Tip
            Common inheritance choices are Folder for a folderish document type and File for a "file-based" document type.


    3. Click **OK**.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/doc_type_creation.png" alt="image" width="350"> -->

        Your document type is created. Now, you need to configure its characteristics: schema, lifecycle, etc.

4. Fill in the [**Definition** tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index).

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-document-layouts/definition_contract.png" alt="image" width="600"> -->

    !!! Tip
        For more information on each parameter, click on the question mark.


5. To customize icons, click on **Select Resource** button to select any PNG/SVG file available in the Studio project resources or upload your own.

    In order for an icon to work on every different views, you need:

    - A .png icon for the **Icon** and **Large Icon** fields.
    - An .svg icon next to the **SVG Icon** field.<br>

    !!! Tip
        If the icons and lifecycle resources for your document type do not exist yet, you can create them from:

        - for Icons: [**Resources**](https://docs.hyland.com/access?ft:originId=nuxeo_studio_resources_index).
        - for Lifecycle: [**Content Model** > **Life Cycles**](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index).

            <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/lifecycle.png" alt="image" width="450"> -->



6. Fill in the [**Schema**](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index) tab with specific properties you need:

    1. Name your schema. By default, it will be named after the document type id.
    2. Add your properties fields. To create fields, you need to enter at least the name and the type of the metadata.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/doc_type_schema_tab.png" alt="image" width="650"> -->


## Configuring Document Type Layouts

1. Open Nuxeo Studio Designer.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/OpenNuxeoStudioDesigner.png" alt="image" width="300"> -->

2. Go to **UI** > **Layouts** > **Local types**. You should find your document type here.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/local_type_designer.png" alt="image" width="300"> -->

3. To edit the creation layout, select the **create** entry and click on **Configure**.
4. Drag and drop all the properties you need into the main view.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/doc_type_designer_layout_creation.png" alt="image" width="650"> -->

5. Save your configuration and repeat with the edit, import, metadata and view layouts.

    !!! Tip
        Use the *edit* mode of the properties for editable value, and the *view* mode for read-only values).

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/doc_type_edit_view_mode_designer.png" alt="image" width="100"> -->



Click **Configure Missing Layouts** to configure by default the rest of the layouts for this document type. The configured layouts will consist in the title, description and required fields of your document type.

1. Go to **UI** tab, and open the **Translations** menu.
2. To translate your document type properties, click **Edit** on the `messages.json` file and enter:

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/doc_type_translations_1.png" alt="image" width="650"> -->

    1. For **document type labels**:<br> `"label.document.type.<name_of_your_doctype>":"<label_of_your_document_type>"`
    2. For a **document type property**:<br> `"label.doctype.<name_of_your_doctype>.<name_of_your_property>":"<label_of_your_document_type_property>"`

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/doc_type_translations_2.png" alt="image" width="650"> -->


## Deploying a Document Type

1. Click on **Save** to save your configuration.
2. [Deploy your configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-dev-tools-extension_index) on your Nuxeo Platform instance.
3. Start your Nuxeo Server. Your new document type is displayed in the **Available document Types** popup window.

To create a document, click on the Create button and select your document type.

## Content Type Layouts Configuration with JSF UI (deprecated)

If you need to a create a document type layout for JSF UI, then you have to use Nuxeo Studio Modeler. In this case, you need to ensure that Nuxeo JSF UI is selected as one of the target packages of your **Settings** > **Application Definition**.

1. Open **Nuxeo Studio Modeler**.
2. Go to **Content Model** > **Document Types** and click your document type.
3. In **Tabs**:

    1. Check the views you want to disable for your document type.
    2. If you created new content views, go to **Content views** and add them.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/doc_type_tabs_tab.png" alt="image" width="650"> -->

4. Specify the [creation, edition and view forms layouts](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index) in the corresponding tabs:

    1. Drag and drop fields names from the right to the grid.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/creation_layout_form.png" alt="image" width="650"> -->

    2. Edit the corresponding widget properties.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-define-a-document-type/doc_type_layout_widget_editor.png" alt="image" width="350"> -->

        !!! Tip
            If the vocabularies you want to use in your layouts don't exist, you can [create them in **Vocabularies**](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-a-new-vocabulary_index).



**Popular How-Tos**

- [Customize Document Layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-document-layouts_index)
- [How to Override Existing Document Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-override-existing-document-types_index)
- [How to Add Complex Fields on Your Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-complex-fields-on-your-document-type_index)
- [How to use Trash Feature](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-use-trash-feature_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Documents in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index)
- [Data Modeling](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_data-modeling_index)
- [Available Facets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_available-facets_index)
- [Lifecycle](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index)
- [Schemas](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index)
