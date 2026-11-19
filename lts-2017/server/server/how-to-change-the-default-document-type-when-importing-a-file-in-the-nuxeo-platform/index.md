---
"ft:title": "How to Change the Default Document Type When Importing a File in the Nuxeo Platform?"
"ft:originId": "nuxeo_nxdoc_910_how-to-change-the-default-document-type-when-importing-a-file-in-the-nuxeo-platform_index"
---
<!-- source: nxdoc\910\how-to-change-the-default-document-type-when-importing-a-file-in-the-nuxeo-platform\index.html -->

In this how-to, [importing a file](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_910_creating-content_index) can correspond to using the drag and drop, using the Import button, or adding a file from [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-drive_index) or a [WebDAV drive](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_910_working-with-webdav_index).

The mechanism to create a Nuxeo document with an import is tight to the [plugins](http://explorer.nuxeo.org/nuxeo/site/distribution/9.10/viewExtensionPoint/org.nuxeo.ecm.platform.filemanager.service.FileManagerService--plugins) extension point from the `FileManager` service.

According to the MIME type of the file you try to import, a specific plugin will be called. And most of the time, it's the `DefaultFileImporter` plugin that will be used.

So, to create a document of your own type, you have to set the `docType` attribute when overwriting the default contribution:

```
<require>org.nuxeo.ecm.platform.filemanager.service.FileManagerService.Plugins</require>

<extension target="org.nuxeo.ecm.platform.filemanager.service.FileManagerService" point="plugins">
    <plugin name="DefaultFileImporter" merge="true" docType="MyCustomFileType" />
</extension>
```

!!! Tip
    **Go further:** This mechanism is also valid with any document type inherited from File, as Picture, Audio or Video.


!!! Tip
    **Learn more:**

    - [DAM Configuration](https://university.hyland.com/courses/e4031) video on Hyland University : Learn how to type a file as Picture according to its file extension.


**Related topics in developer documentation**

- [Nuxeo Core Import / Export API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-core-import-export-api_index)
- [Nuxeo CSV](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-csv_index)
- [Drag and Drop Service for Content Capture (HTML5-Based)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_drag-and-drop-service-for-content-capture-html5-based_index)
