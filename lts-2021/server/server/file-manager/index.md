---
"ft:title": "File Manager"
"ft:originId": "nuxeo_nxdoc_2021_file-manager_index"
---
<!-- source: nxdoc\2021\file-manager\index.html -->

The File Manager is used to create documents from simple binaries.

From a user perspective, the Nuxeo Platform offers many ways to capture a binary so as to make it a document with a binary property. It can be done from the browser's [drag and drop](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2021_content-create_index), from the [upload REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_howto-upload-file-nuxeo-using-rest-api_index), from [WebDAV](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_working-with-webdav_index), from [CMIS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_cmis_index), from [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index), ...

!!! Tip
    **Hyland University:** Watch the related expert session on Hyland University:<br> [File Manager Expert Session](https://university.hyland.com/courses/e4047)

    <img src="../images/63299896-c493-4ad3-9e78-d7ffdd32c0ff.png" alt="university-file-manager-expert-session" width="450">


The File Manager service is a traditional Nuxeo Platform service that offers some methods that help standardize what happens when a file is captured in the Platform, in regard to:

- What document type should be created.
- What is the property mapping logic.
- How should the binary be processed (exploding a zip, doing some pre-persistence conversions).

## Customising and Using the File Manager Service

- The File Manager service has a plugin architecture, so that it is possible to contribute different policies depending on the MIME type of the file and the context. The default Nuxeo Platform use cases of the File Manager can be customised reading the documentation of the [File Manager service extension point](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.filemanager.service.FileManagerService--plugins). There is also a helper for [implementing binary unicity checks](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.filemanager.service.FileManagerService--unicity).
- The File Manager can be called and used in your custom Java code with the standard service call pattern:

        ... fileManager = Framework.getService(FileManager.class);
        FileImporterContext context = FileImporterContext.builder(coreSession, blob, parentPath)
            .overwrite(true)
            .fileName(fileName)
            .build();
        DocumentModel createdDoc = fileManager.createDocument(context);

    The File Manager relies on the [FileImporterContext](https://github.com/nuxeo/nuxeo/blob/master/nuxeo-services/nuxeo-platform-filemanager-api/src/main/java/org/nuxeo/ecm/platform/filemanager/api/FileImporterContext.java) class that contains everything needed to create a document from a blob.

- You can also use the [`FileManager.Import` Automation operation](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewOperation/FileManager.Import), which provides a way to create in one REST call a document from a binary, or to create easily a document from a blob in an Automation chain.
- There is also the [`FileManager.ImportWithProperties` Automation operation](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewOperation/FileManager.ImportWithProperties), which provides a way to create in one REST call a document from a binary **and** set properties on it.

!!! Tip
    The versioning policies applied to the File Manager are the ones defined globally for the platform, see the [Automatic Versioning](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_versioning_index) section of the Versioning page.<br> Please note that if the file name of [FileImporterContext](https://github.com/nuxeo/nuxeo/blob/master/nuxeo-services/nuxeo-platform-filemanager-api/src/main/java/org/nuxeo/ecm/platform/filemanager/api/FileImporterContext.java) is missing then it will be filled with the [Blob's](https://github.com/nuxeo/nuxeo/blob/master/nuxeo-core/nuxeo-core-api/src/main/java/org/nuxeo/ecm/core/api/Blob.java) file name.


## Implementing Your Own Plugin

Let's take a simple example where the document type depends on the parent folder type. In order to do that in a fully automated way, you'll need to implement your own plugin. For example, we have a folder type `PurchaseOrderFolder` which accepts only `PurchaseOrder` documents as children, and an `InvoiceFolder` which accepts only `Invoice` documents.

1. Write a class which extends `org.nuxeo.ecm.platform.filemanager.service.extension.AbstractFileImporter`.

```
public class SampleFilemanagerPlugin extends AbstractFileImporter {

    private static final long serialVersionUID = 1L;

    @Override
    public DocumentModel createOrUpdate(FileImporterContext context) throws NuxeoException {
        CoreSession session = context.getSession();
        PathRef parentRef = new PathRef(context.getParentPath());
        DocumentModel parentDoc = session.getDocument(parentRef);
        DocumentModel doc = null;
        switch (parentDoc.getType()) {
        case "PurchaseOrderFolder":
            doc = createDocType(context, "PurchaseOrder");
            break;
        case "InvoiceFolder":
            doc = createDocType(context, "Invoice");
            break;
        default:
            break;
        }
        if (doc != null) {
            doc = session.createDocument(doc);
        }
        return doc;
    }

    protected DocumentModel createDocType(FileImporterContext context, String type) {
        String path = context.getParentPath();
        Blob blob = context.getBlob();
        String fileName = context.getFileName();
        DocumentModel doc = session.createDocumentModel(path, fileName, type);
        doc.setPropertyValue("dc:title", fileName);
        doc.setPropertyValue("file:content", (Serializable) blob);
        return doc;
    }
}
```

The `createdOrUpdate` method returns either a `DocumentModel` object or `null`. If `null` is returned, then the File Manager service will try with the next plugin. Within this method, we have access to the destination path which enables us to determine the type of the folder and thus create a document with the relevant type.

1. Add a new contribution to the File Manager service.

         <component name="org.nuxeo.sample.filemanager">
             <extension target="org.nuxeo.ecm.platform.filemanager.service.FileManagerService" point="plugins">
                 <plugin name="SampleImporter" class="org.nuxeo.sample.SampleFilemanagerPlugin" order="0">
                     <filter>.*</filter>
                 </plugin>
             </extension>
         </component>

    That's it!


See also the tutorial on [how to create an empty bundle](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-create-an-empty-bundle_index). See also the tutorial on [how to change the default document type used when importing files in the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-change-the-default-document-type-when-importing-a-file-in-the-nuxeo-platform_index).

**Related Documentation**

- [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_rest-api_index)
- [Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_automation_index)
- [Versioning](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_versioning_index)
- [How to Change the Default Document Type When Importing a File in the Nuxeo Platform?](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-change-the-default-document-type-when-importing-a-file-in-the-nuxeo-platform_index)
