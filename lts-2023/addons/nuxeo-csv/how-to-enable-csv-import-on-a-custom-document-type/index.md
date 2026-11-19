---
"ft:title": "How to Enable CSV Import on a Custom Document Type"
"ft:originId": "nuxeo_nxdoc_2023_how-to-enable-csv-import-on-a-custom-document-type_index"
---
<!-- source: nxdoc\2023\how-to-enable-csv-import-on-a-custom-document-type\index.html -->

!!! Tip
    Watch the related courses on Hyland University

    - [Nuxeo CSV Importer](https://university.hyland.com/courses/e4097) on Hyland University.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/university/university-csv.png" alt="image" width="450"> -->



If you installed the Nuxeo CSV addon from the Nuxeo Marketplace, you'll probably want to enable CSV import on the document types you defined, either in Studio or with some code. Here is how to do that.

1. In [Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_index), on the left side, under **Configuration**, in the **Advanced Settings** menu, click on **XML Extensions**.
2. Click on **New** to create a new extension.
3. Give it an ID and click on **Next**.

    !!! Tip
        You may want to check the [Studio naming conventions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_naming-conventions_index).


4. Paste the following content in the text area and fill in the `<type>` tag with the ID of the document type on which you want to enable CSV import.

        <require>org.nuxeo.ecm.platform.actions.ActionService</require>
        <extension target="org.nuxeo.ecm.platform.actions.ActionService"
          point="filters">
          <filter id="importFile" append="true">
            <rule grant="true">
              <permission>AddChildren</permission>
              <type>YourCustomTypeID</type>
            </rule>
          </filter>
        </extension>

5. In the XML extension, put as many `<type>` tags as documents types on which CSV import should be enabled.
6. Click on **Save**. After you update your Nuxeo Platform instance, your document type(s) will have the **Import a CSV file** button.

!!! Tip
    If you don't want to use Studio and prefer using your IDE, you can just [add a contribution](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index) with the XML above.


**Related Documentation**

- [Nuxeo CSV](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-csv_index)
- Marketplace Add-Ons
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)
