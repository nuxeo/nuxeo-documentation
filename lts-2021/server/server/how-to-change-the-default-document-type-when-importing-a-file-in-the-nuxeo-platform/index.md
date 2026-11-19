---
"ft:title": "HOWTO: Change the Default Document Type When Importing a File in the Nuxeo Platform?"
"ft:originId": "nuxeo_nxdoc_2021_how-to-change-the-default-document-type-when-importing-a-file-in-the-nuxeo-platform_index"
---
<!-- source: nxdoc\2021\how-to-change-the-default-document-type-when-importing-a-file-in-the-nuxeo-platform\index.html -->

In this how-to, [importing a file](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_content-create_index) can correspond to using the drag and drop, using the Import button, or adding a file from [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index) or a WebDAV drive.

When we drag and drop a file on a folder or workspace, a new document of type (File, Image, Picture, Contract...) is automatically created depending on the MIME Type and file extension. For example, dragging a .png file creates a Picture.

The mechanism to create a Nuxeo document with an import is tight to the [plugins](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.filemanager.service.FileManagerService--plugins) extension point from the `FileManager` service.

According to the MIME type of the file you try to import, a specific plugin will be called. And most of the time, it's the `DefaultFileImporter` plugin that will be used.

So, to create a document of your own type, you have to set the `docType` attribute when overwriting the default contribution. In this example, uploading a MS Word or a PDF document (.doc, .docx and .pdf) will automatically create a new **Contract** document:

```
<require>org.nuxeo.ecm.platform.picture.filemanager.contrib</require>

<extension target="org.nuxeo.ecm.platform.filemanager.service.FileManagerService" point="plugins">
  <plugin class="org.nuxeo.ecm.platform.filemanager.service.extension.DefaultFileImporter" name="ContractImporter" order="1" docType="Contract">
      <filter>application/msword</filter>
      <filter>application/vnd.openxmlformats-officedocument.wordprocessingml.document</filter>
      <filter>application/pdf</filter>
  </plugin>

  <plugin class="org.nuxeo.ecm.platform.filemanager.service.extension.DefaultFileImporter" name="DefaultFileImporter" order="100">
    <filter>.*</filter>
  </plugin>
</extension>
```

It is necessary to pay attention to the following settings:

- Order attribute: Indicates the order to load the plugin. Nuxeo starts loading the highest number first. The lowest at the end, so using 1 as order your configuration prevails in case of coincidence.
- DocType attribute: Indicates the type of document to generate. In this case, a Contract type document
- Tags filter: Define the types

<img src="../images/644d8570-48ee-4200-b452-ca24a5e604f1.png" alt="contract.png" width="650">

## Going Further

This mechanism is also valid with any document type inherited from File, as Picture, Audio or Video.

!!! Tip
    **Learn more:** [DAM Configuration](https://university.hyland.com/courses/e4031) video on Hyland University: Learn how to type a file as Picture according to its file extension.


**Related topics in developer documentation**

- [Nuxeo Core Import / Export API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-core-import-export-api_index)
- [Nuxeo CSV](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-csv_index)
- [Drag and Drop Service for Content Capture (HTML5-Based)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_drag-and-drop-service-for-content-capture-html5-based_index)
