---
"ft:title": "File Manager"
"ft:originId": "nuxeo_nxdoc_810_file-manager_index"
---
<!-- source: nxdoc\810\file-manager\index.html -->

The File Manager is used to create documents from simple binaries.

From a user perspective, the Nuxeo Platform offers many ways to capture a binary so as to make it a document with a binary property. It can be done from the browser's [drag and drop](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_creating-content_index), from the [upload REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_howto-upload-file-nuxeo-using-rest-api_index), from [WebDAV](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_working-with-webdav_index), from [CMIS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_cmis_index), from [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-drive_index), ...

The File Manager service is a traditional Nuxeo Platform service that offers some methods that help standardize what happens when a file is captured in the Platform, in regard to:

- What document type should be created.
- What is the property mapping logic.
- What is the versioning policy.
- How should the binary be processed (exploding a zip, doing some pre-persistence conversions).

## Customising and Using the File Manager Service

- The File Manager service has a plugin architecture, so that it is possible to contribute different policies depending on the MIME type of the file and the context. The default Nuxeo Platform use cases of the File Manager can be customised reading the documentation of the [file manager service extension point](http://explorer.nuxeo.org/nuxeo/site/distribution/Nuxeo%20Platform-8.10/viewExtensionPoint/org.nuxeo.ecm.platform.filemanager.service.FileManagerService--plugins). There are also means of [controlling the versioning policy](http://explorer.nuxeo.org/nuxeo/site/distribution/Nuxeo%20Platform-8.10/viewExtensionPoint/org.nuxeo.ecm.platform.filemanager.service.FileManagerService--versioning) of documents updated via this channel. Finally, there is a helper for [implementing binary unicity checks](http://explorer.nuxeo.org/nuxeo/site/distribution/Nuxeo%20Platform-8.10/viewExtensionPoint/org.nuxeo.ecm.platform.filemanager.service.FileManagerService--unicity).
- The File Manager can be called and used in your custom Java code with the standard service call pattern:

        ... fileManager = Framework.getService(FileManager.class);
        DocumentModel createdDoc = fileManager.createDocumentFromBlob(coreSession, blob, path, true, fileName);

- And you can also use the [dedicated](http://explorer.nuxeo.org/nuxeo/site/distribution/Nuxeo%20Platform-8.10/viewOperation/FileManager.Import) Automation operation, which provides a way to create in one REST call a document from a binary, or to create easily a document from a blob in an Automation chain.

## Implementing Your Own Plugin

Let's take a simple example where the document type depends on the parent folder type. In order to do that in a fully automated way, you'll need to implement your own plugin. For example, we have a folder type `PurchaseOrderFolder` which accepts only `PurchaseOrder` documents as children, and an `InvoiceFolder` which accepts only `Invoice` documents.

1. Write a class which extends `org.nuxeo.ecm.platform.filemanager.service.extension.AbstractFileImporter`.

        public class SampleFilemanagerPlugin extends AbstractFileImporter {

            private static final long serialVersionUID = 1876876876L;

            private static final Log log = LogFactory.getLog(SampleFilemanagerPlugin.class);

            @Override
            public DocumentModel create(CoreSession session, Blob content, String path, boolean overwrite, String filename, TypeManager typeService)
                    throws ClientException, IOException {

                PathRef root = new PathRef(path);
                DocumentModel rootDoc = session.getDocument(root);
                DocumentModel doc = null;
                switch (rootDoc.getType()) {
                    case "PurchaseOrderFolder":
                      doc = createDocType(session, path, content, filename,"PurchaseOrder");
                      break;
                    case "InvoiceFolder":
                      doc = createDocType(session, path, content, filename,"Invoice");
                      break;
                    default:
                      break;
                }
                if (doc!=null) {
                  doc = session.createDocument(doc);
                }
                return doc;
            }

            private DocumentModel createDocType(CoreSession session, String path, Blob content, String filename, String type) {
                DocumentModel doc = session.createDocumentModel(path,type,type);
                doc.setPropertyValue("dc:title",filename);
                doc.setPropertyValue("file:content", (Serializable) content);
                doc.setPropertyValue("file:filename",filename);
                return doc;
            }
        }

    The created method returns either a `DocumentModel` object or `null`. If `null` is returned, then the File Manager service will try with the next plugin. Within this method, we have access to the destination path which enables us to determine the type of the folder and thus create a document with the relevant type.

2. Add a new contribution to the File Manager service.

        <component name="org.nuxeo.sample.filemanager">
            <extension target="org.nuxeo.ecm.platform.filemanager.service.FileManagerService" point="plugins">
                <plugin name="SampleImporter" class="org.nuxeo.sample.SampleFilemanagerPlugin" order="0">
                    <filter>.*</filter>
                </plugin>
            </extension>
        </component>

    That's it!


See also the tutorial on [how to change the default document type used when importing files in the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-change-the-default-document-type-when-importing-a-file-in-the-nuxeo-platform_index).

**Related Documentation**

- [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_rest-api_index)
- [Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_automation_index)
- [Versioning](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_versioning_index)
- [How to Change the Default Document Type When Importing a File in the Nuxeo Platform?](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-change-the-default-document-type-when-importing-a-file-in-the-nuxeo-platform_index)
