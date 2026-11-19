---
"ft:title": "HOWTO: Add Complex Fields on Your Document Type"
"ft:originId": "nuxeo_nxdoc_2023_how-to-add-complex-fields-on-your-document-type_index"
---
<!-- source: nxdoc\2023\how-to-add-complex-fields-on-your-document-type\index.html -->

Nuxeo Studio enables you to create your own document types, with their associated metadata. Metadata can be simple text fields, dates, text areas, etc. They can also be more complex with several related informations. A typical example would be a "Sender" metadata, that would be composed of four pieces of information: The sender's last name, his/her first name, the company and the company's logo.

Let's see how this metadata is defined.

## Step 1: Defining a Complex Field in Your Document Type Schema

1. On your document type **Schema** tab, add a field and select the type **Complex**.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-complex-fields-on-your-document-type/schema_complex_field.png" alt="image" width="600"> -->

    An **Edit** link is displayed next to the Type drop-down list.

2. Click on the **Edit** link to define the subfields that compose the complex metadata.
3. Add the different subfields and select their type.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-complex-fields-on-your-document-type/complex_field_editor.png" alt="image" width="600"> -->

4. Click on **Save**. The **Schema** is displayed. You can see a summary of your complex type definition below its name.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-complex-fields-on-your-document-type/complex_field_saved.png" alt="image" width="600"> -->


## Step 2: Using the Complex Field on the Document Type Layouts

1. [Compose your layout](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index). The cell in which you dropped the complex field has an additional icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/layout_table_subwidgets_edit.png) -->.
2. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/editor_area.gif) --> to edit the complex field presentation and parameters. Typically, you can choose between two presentations:

    - table: subfields are presented on top of each other,
    - inline: subfields are displayed one after the other on the same line.

3. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/layout_table_subwidgets_edit.png) --> to edit the subfields widgets.
4. Edit each sub-field widget and click on **Save**.

    <!-- <img src="https://doc.nuxeo.com/assets/studio/2023/form-layouts/edit_subwidget.png" alt="image" width="600"> -->

    Modifications are saved.


**Popular How-Tos**

- [How to Override Existing Document Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-override-existing-document-types_index)
- [How to use Trash Feature](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-use-trash-feature_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Documents in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index)
- [Data Modeling](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_data-modeling_index)
- [Available Facets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_available-facets_index)
- [Lifecycle](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index)
- [Schemas](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index)
