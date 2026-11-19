---
"ft:title": "HOWTO: Customize the HTML5 Drag and Drop Import with Metadata Form - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-customize-the-html5-drag-and-drop-import-with-metadata-form_index"
---
<!-- source: nxdoc\2023\how-to-customize-the-html5-drag-and-drop-import-with-metadata-form\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


!!! Tip
    Make sure that the Nuxeo JSF UI target package is checked in your project's Application Definition to get all the needed features in Nuxeo Studio.


HTML5 Drag and Drop enables users to [import documents in a folder](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_creating-content_index) and fill in their metadata at the same time.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/smartDnD_metadata.png" alt="image" width="650"> -->

Follow the steps to below to customize the import form.

1. In Nuxeo Studio, [create a new XML Extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index) with the following content:

        <extension target="org.nuxeo.ecm.platform.actions.ActionService"
          point="actions">
         <action id="Chain.FileManager.ImportWithMetaDataInSeam"
              link="/nuxeo/dndFormCollector.faces?schemas=yourschemas&#038;layouts=dndEdit%40create"
              order="30" label="label.smart.import.with.md"
              help="desc.smart.import.with.md">
              <category>ContentView</category>
              <filter-id>create</filter-id>
         </action>
        </extension>

2. In the& `link=` element, change `yourschemas` for your schema prefixes.

    !!! Tip
        Make sure to mention all the prefixes of the schemas concerned by the fields of the `dndEdit` form.


3. Go to **Listings & Views** > **Form Layouts** and click on **New**.
4. Name your layout `dndEdit`.
5. Drag and drop the widgets you need in the **Creation Layout** tab.
6. Click on **Save**.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-html5-drag-and-drop-import-with-metadata-form/dndEdit_layout.png" alt="image" width="600"> -->

7. [Deploy your changes](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index) and drag and drop documents to display the smart import with metadata form.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-html5-drag-and-drop-import-with-metadata-form/dndEdit_result.png" alt="image" width="600"> -->


**Notes about the Drag and Drop form**

It is currently not possible to use tags, collections or complex types on this form.

**Related How-Tos**

- [How to Customize the Bulk Import Form](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-customize-the-bulk-import-form_index)
- [How to Customize the Bulk Edit Form](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-customize-the-bulk-edit-form_index)
- [JSF UI How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_jsf-ui-how-to-index_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Drag and Drop Service for Content Capture (HTML5-Based)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_drag-and-drop-service-for-content-capture-html5-based_index)
- [Creating Content](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_creating-content_index)
