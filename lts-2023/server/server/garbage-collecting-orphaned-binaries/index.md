---
"ft:title": "Garbage-Collecting Orphaned Binaries (deprecated)"
"ft:originId": "nuxeo_nxdoc_2023_garbage-collecting-orphaned-binaries_index"
---
<!-- source: nxdoc\2023\garbage-collecting-orphaned-binaries\index.html -->

!!! Caution
    **Deprecated Garbage Collection:** This page refers to an old Garbage Collection implementation known to not scale on big repositories. Above a certain number of documents/binaries, this implementation fails in timeout or OutOfMemory errors. Please refer to the [new implementation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_garbage-collecting-orphaned-blobs_index).


The binary files attached to documents are not stored in the database but using a specialized binary store (typically filesystem-based or S3), and are not removed like documents (see [Trash Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_trash-service_index)).

Binary files are not immediately deleted when their containing document is deleted because the binary store uses a de-duplication strategy which means that the same binary file may be referenced by several documents. To avoid complex locking or reference counting strategies, they are simply garbage-collected when there remains no reference to them (they are orphaned).

## Usage with the Nuxeo Shell or Java Code

```
import org.nuxeo.ecm.core.blob.DocumentBlobManager;
import org.nuxeo.ecm.core.blob.binary.BinaryManagerStatus;

DocumentBlobManager docBlobManager = Framework.getService(DocumentBlobManager.class);
if (!docBlobManager.isBinariesGarbageCollectionInProgress()) {
    BinaryManagerStatus binaryManagerStatus = docBlobManager.garbageCollectBinaries(true);
    println("Orphaned binaries garbage collecting result: " + binaryManagerStatus);
} else {
    println("Orphaned binaries garbage collecting is already in progress.");
}
```

**Related Documentation**

- [Deleting Content](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_content-delete_index) (User documentation)
- [Trash Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_trash-service_index)
- [HOWTO: Use Trash Feature](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-use-trash-feature_index)

**Nuxeo Studio Community Cookbook**

- [Delete All Trashed Documents](https://github.com/nuxeo/nuxeo-studio-community-cookbook/blob/master/modules/nuxeo/delete-all-trashed-documents)
