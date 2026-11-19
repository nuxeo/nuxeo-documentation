---
"ft:title": "Batch Upload Resource Endpoint"
"ft:originId": "nuxeo_nxdoc_2023_batch-upload-endpoint_index"
---
<!-- source: nxdoc\2023\batch-upload-endpoint\index.html -->

This endpoint allows to upload a batch of files to a Nuxeo server. The uploaded files can then be used as the input of an Automation operation or a property of a document through the REST API.

!!! Tip
    **Hyland University:** Watch the related courses on Hyland University:<br> [Nuxeo REST API Import](https://university.hyland.com/courses/e4120).

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/university/university-rest-api-importer.png" alt="image" width="450"> -->


## Batch Upload Endpoint

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2"><strong>Uploading a File</strong></td>
</tr>
<tr>
<td>GET <code>/api/v1/upload/handlers</code></td>
<td>Lists all registered batch upload handlers</td>
</tr>
<tr>
<td>POST <code>/api/v1/upload/new/{handler}</code></td>
<td>Initializes a new batch associated with the specified handler</td>
</tr>
<tr>
<td>POST <code>/api/v1/upload/{batchId}/{fileIdx}</code></td>
<td>Uploads a file (see below for details on the necessary headers)</td>
</tr>
<tr>
<td>POST <code>/api/v1/upload/{batchId}/{fileIdx}/complete</code></td>
<td>Notifies Batch Upload Handler that a file has been uploaded, JSON structure down below</td>
</tr>
<tr>
<td>GET <code>/api/v1/upload/{batchId}</code></td>
<td>Gets information about a batch file</td>
</tr>
<tr>
<td>GET <code>/api/v1/upload/{batchId}/info</code></td>
<td>Gets JSON structured information about a batch file</td>
</tr>
<tr>
<td>GET <code>/api/v1/upload/{batchId}/complete</code></td>
<td>Notifies the Upload Handler that an upload was complete (not used in default handler)</td>
</tr>
<tr>
<td>GET <code>/api/v1/upload/{batchId}/{fileIdx}</code></td>
<td>Gets information about a specific batch file</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/upload/{batchId}</code></td>
<td>Drops a batch</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/upload/{batchId}/{fileId}</code></td>
<td>Deletes a file from a batch</td>
</tr>
<tr>
<td colspan="2"><strong>Uploading a File in Chunks</strong></td>
</tr>
<tr>
<td>POST <code>/api/v1/upload/{batchId}/{fileIdx}</code></td>
<td>Uploads a chunk (see below for details on the necessary headers)</td>
</tr>
<tr>
<td>GET <code>/api/v1/upload/{batchId}/{fileIdx}</code></td>
<td>Gets information about a chunked file</td>
</tr>
<tr>
<td colspan="2"><strong>Using File from a Batch</strong></td>
</tr>
<tr>
<td>POST <code>/api/v1/upload/{batchId}/execute/{operationId}</code></td>
<td>Executes an Automation chain or operation using the blobs associated to a batch as input</td>
</tr>
<tr>
<td>POST <code>/api/v1/upload/{batchId}/{fileIdx}/execute/{operationId}</code></td>
<td>Executes an Automation chain or operation using a specific file inside the batch as input</td>
</tr>
<tr>
<td colspan="2"><strong>Deprecated Endpoints (Maintained for Historical reasons)</strong></td>
</tr>
<tr>
<td>POST <code>/api/v1/upload/</code></td>
<td>Initializes a batch with the default handler</td>
</tr>
</tbody>
</table>

## Uploading Files

### Batch Initialization

Before uploading any file, you need to initialize a batch, even if there is only one file to upload.

This handshake phase is mandatory to acquire a server-side generated batch ID to be used in subsequent requests as part of the REST resource path.

```
POST http://NUXEO_SERVER/nuxeo/api/v1/upload/new/default
```

This request initializes a new batch associated with the `default` handler and returns a 200 OK status code with the following JSON data:

```
{"provider": "default", "fileEntries": [], "batchId": batchId}
```

The batch id can be seen as an upload session id, especially for a [resumable upload](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_howto-upload-file-nuxeo-using-rest-api_index).

#### Batch Upload Handler Architecture

Example for Amazon Web Services S3

<!-- ![image](https://doc.nuxeo.com/assets/nxdoc/2023/batch-upload-endpoint/s3-direct-batch-upload.png) -->

1. Client initiates batch
2. Request Temporary Credentials and S3 Data
3. Upload file to S3 Bucket
4. POST file information to Nuxeo
5. Attach to Document

#### Using a Different Upload Handler

On batch initialization you call:

```
POST http://NUXEO_SERVER/nuxeo/api/v1/upload/new/<provider>
```

This will associate all the upload mechanism to this specific provider. We recommend reading documentation regarding the specified provider. To upload several files using different providers, you need to use different batches with different providers.

### Uploading a File

You can do a simple POST with the payload containing your file.

```
POST http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}/{fileIdx}
```

The `batchId` is the batch identifier. You need to use the one returned by the batch initialization request, otherwise you will get a 404 Not Found status code.

The `fileIdx` is the index of the file inside the batch. The file can be referenced later with this index and it keeps track of the client-side ordering, since the order in which the server receives the files may not be the same.

The batch identifier should be common to all the files you want to upload and attach to the same batch.

You also need to set some custom HTTP headers:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Header name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>X-File-Name</code></td>
<td>The name of the file</td>
</tr>
<tr>
<td><code>X-File-Type</code></td>
<td>The mime type of the file</td>
</tr>
<tr>
<td><code>Content-Type</code></td>
<td>Should be set to <code>application/octet-stream</code></td>
</tr>
<tr>
<td><code>Content-Length</code></td>
<td>The size of the file in bytes, required if your HTTP client doesn&#x27;t add this header, typically the Nuxeo <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_javascript-client_index">JavaScript Client</a></td>
</tr>
</tbody>
</table>

Returns a 201 CREATED status code with the following JSON data:

```
{"batchId": batchId, "fileIdx": fileIdx, "uploadType": "normal", "uploadedSize": xxx}
```

The value of the `uploadType` field is `normal` by default, it can be `chunked` if the file was uploaded in chunks.

### Getting Information about the Batch Files

Two options are available:

```
GET http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}
```

Returns a 200 OK status code if the batch contains at least one file and a 204 No Content status code if the batch doesn't contain any file.

JSON response data:

```
[{"name": file1, "size": yyy, "uploadType": "normal"}, {"name": file2, "size": zzz, "uploadType": "normal"}]
```

**Or**

```
GET http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}/info
```

Returns a 200 OK status code everytime and contains a structured JSON Object with batch information.

JSON response data:

```
{ "batchId": "<batchId>", "provider": "default", "fileEntries": [{"name": file1, "size": yyy, "uploadType": "normal"}, {"name": file2, "size": zzz, "uploadType": "normal"}] }
```

### Getting Information about a Specific Batch File

```
GET http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}/{fileIdx}
```

Returns a 200 OK status code if the batch contains a file with the given index and a 404 Not Found status code otherwise.

JSON response data:

```
{"name": xxx, "size": yyy, "uploadType": "normal"}
```

### Dropping a Batch

```
DELETE http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}
```

Returns a 204 No Content status code and drops (deletes) the batch.

By default, executing a batch will automatically remove it. You can prevent this behavior by executing it with the header `X-Batch-No-Drop` set to `true`. In such a case, you have to take care of dropping the batch manually after you're done with it.

### Deleting a File from a Batch

```
DELETE http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}/{fileId}
```

Returns a 204 No Content status code and removes the file from the batch.

## Uploading a File in Chunks

Using a [resumable upload](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_howto-upload-file-nuxeo-using-rest-api_index) is useful otherwise uploading large files over a broken connection could take days.

Chunking is a good idea because:

- It allows you to manage upload resumption with enough granularity (restart with chunk x).
- It allows multiplexing (upload on multiple TCP streams)
- It allows you to overcome the limitations of some reverse proxies (limits the risk of having a POST considered as too big).

### Sequence Diagrams

#### New Upload

This is the sequence diagram of the complete process of uploading a file in chunks:

<!--
@startuml nxdoc/rest-api/new-upload.png
scale 4.0
header New upload

Client -[#green]> Nuxeo: Ask for a batch ID
Client <[#green]-- Nuxeo: batch ID

loop chunks count
Client -[#blue]> Nuxeo: Upload chunk N
Client <[#blue]-- Nuxeo: Chunk N uploaded
end

Client -> Nuxeo: Attach the blob to the document
Client <-- Nuxeo: Response OK

@enduml
-->

<img src="../images/635e27b4-f190-4390-a076-3e01a0fe8281.png" alt="new-upload.png" width="650">

And this is the sequence diagram of the complete process of uploading a file in chunks using a different upload provider (here Amazon S3):

<!--
@startuml nxdoc/rest-api/new-upload-s3.png
scale 4.0
header New S3 upload

Client -[#green]> Nuxeo: Ask for bucket details and a batch ID
Client <[#green]-- Nuxeo: Bucket details and batch ID

Client -[#orange]> S3: Create a new multipart upload
note right: API: CreateMultipartUpload\nACL: s3:PutObject
Client <[#orange]-- S3: Response OK

loop chunks count
Client -[#blue]> S3: Upload chunk N
note right: API: UploadPart\nACL: s3:PutObject
Client <[#blue]-- S3: Chunk N uploaded
end

Client -[#orange]> S3: Complete the multipart upload
note right: API: CompleteMultipartUpload\nACL: s3:PutObject
Client <[#orange]-- S3: Response OK

Client -> Nuxeo: Complete the upload
Client <-- Nuxeo: Response OK

Client -> Nuxeo: Attach the blob to the document
Client <-- Nuxeo: Response OK

@enduml
-->

<img src="../images/74358530-4199-4278-9b14-ef2d94b8d5bc.png" alt="new-upload-s3.png" width="650">

#### Resume Upload

This is the sequence diagram of the complete process when resuming a chunked upload:

<!--
@startuml nxdoc/rest-api/resume-upload.png
scale 4.0
header Resume an upload

Client -[#green]> Nuxeo: Ask for uploaded chunks using a given batch ID
Client <[#green]-- Nuxeo: Uploaded chunks
Client --[#red]x Nuxeo: No such batch ID:\nstop now and start a new upload

loop missing chunks count
Client -[#blue]> Nuxeo: Upload chunk N
Client <[#blue]-- Nuxeo: Chunk N uploaded
end

Client -> Nuxeo: Attach the blob to the document
Client <-- Nuxeo: Response OK

@enduml
-->

<img src="../images/1538bb15-9095-4d85-83e5-b0fc4fea002a.png" alt="resume-upload.png" width="650">

And this is the sequence diagram of the complete process when resuming a chunked upload using a different upload provider (here Amazon S3):

<!--
@startuml nxdoc/rest-api/resume-upload-s3.png
scale 4.0
header Resume a S3 upload

Client -[#green]> S3: Ask for uploaded chunks using a given multipart upload ID
note right: API: ListParts\nACL: s3:ListMultipartUploadParts
Client <[#green]-- S3: Uploaded chunks
Client --[#red]x S3: No such multipart upload ID or  **no enough ACL**:\nstop now and start a new S3 upload

loop missing chunks count
Client -[#blue]> S3: Upload chunk N
note right: API: UploadPart\nACL: s3:PutObject
Client <[#blue]-- S3: Chunk N uploaded
end

Client -[#orange]> S3: Complete the multipart upload
note right: API: CompleteMultipartUpload\nACL: s3:PutObject
Client <[#orange]-- S3: Response OK

Client -> Nuxeo: Complete the upload
Client <-- Nuxeo: Response OK

Client -> Nuxeo: Attach the blob to the document
Client <-- Nuxeo: Response OK

@enduml
-->

<img src="../images/691283b9-0528-4074-a769-eaaba295c545.png" alt="resume-upload-s3.png" width="650">

### Uploading a Chunk

As for uploading a whole file, you can do a simple POST with the payload containing your chunk.

```
POST http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}/{fileIdx}
```

The `batchId` and `fileIdx` serve the same purpose as for uploading a whole file. They should be common to all the chunks you want to upload for a given file in the batch.

You need to set the same HTTP headers as for a whole file, adding some extra ones:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Header name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>X-Upload-Type</code></td>
<td><code>chunked</code></td>
</tr>
<tr>
<td><code>X-Upload-Chunk-Index</code></td>
<td>Index of the chunk</td>
</tr>
<tr>
<td><code>X-Upload-Chunk-Count</code></td>
<td>Total chunk count</td>
</tr>
<tr>
<td><code>X-File-Name</code></td>
<td>Name of the file</td>
</tr>
<tr>
<td><code>X-File-Size</code></td>
<td>Size of the file in bytes</td>
</tr>
<tr>
<td><code>X-File-Type</code></td>
<td>Mime type of the file</td>
</tr>
<tr>
<td><code>Content-Type</code></td>
<td>Should be set to <code>application/octet-stream</code></td>
</tr>
<tr>
<td><code>Content-Length</code></td>
<td>Size of the chunk in bytes, required if your HTTP client doesn&#x27;t add this header, typically the Nuxeo <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_javascript-client_index">JavaScript Client</a></td>
</tr>
</tbody>
</table>

`X-Upload-Chunk-Index` must be the number of the chunk in the ordered list of chunks, starting from 0.

For instance if the file is made of 5 chunks you will send 5 requests with the following headers and `i` between 0 and 4:

- `X-Upload-Chunk-Index: i`
- `X-Upload-Chunk-Count: 5`

Optionally depending on the HTTP client you are using you might need to add the `Content-Length` header to specify the size of the chunk in bytes.

For a file uploaded in one go, the chunks attached to the batch are stored on temporary disk storage until the batch is executed or dropped.

Returns a 201 CREATED status code for a complete chunked file and a 202 Accepted status code for an incomplete chunked file.

JSON response data:

```
{"batchId": batchId, "fileIdx": fileIdx, "uploadType": "chunked", "uploadedSize": xxx, "uploadedChunkIds": [0, 1, 2], "chunkCount": 5}
```

### Getting Information about a Chunked File

```
GET http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}/{fileIdx}
```

Returns a 200 OK status code for a complete chunked file and a 202 Accepted status code for an incomplete chunked file. It is this specific 202 Accepted status code that lets you know that you either need to upload the missing chunks or to resume an interrupted file upload.

If the batch doesn't contain any file with the given index, returns a 404 Not Found status code.

JSON response data:

```
{"name": xxx, "size": yyy, "uploadType": "chunked", "uploadedChunkIds": [0, 1, 2, 4], "chunkCount": 5}
```

## Using Files From a Batch

### Batch Execute

You can execute an Automation chain or an Automation operation using the blobs associated to a batch as input.

To place the blobs as input, call a specific batch operation by passing the `operationId` and `batchId` path parameters:

```
POST http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}/execute/{operationId}
Accept: application/json, */*
Content-Type: application/json; charset=UTF-8
```

```
{"params": {"operationParam": "value", ...}, "context": {...}}
```

Optionally you can use the `fileIdx` path parameter to specify the index of the file inside the batch that you want to use as input of the chain or operation to execute.

```
POST http://NUXEO_SERVER/nuxeo/api/v1/upload/{batchId}/{fileIdx}/execute/{operationId}
```

This way of calling an Automation operation is actually used in the default UI to manage drag and drop:

1. Files are progressively uploaded to the server:

    - You can drop several sets of files,
    - There is a maximum number of concurrent uploads.

2. When upload is finished you can select the operation or chain to execute.

More info about [Drag and Drop configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_drag-and-drop-service-for-content-capture-html5-based_index).

Sample code using the Java client:

```
// Get a Nuxeo client
NuxeoClient nuxeoClient = new NuxeoClient.Builder().url("http://NUXEO_SERVER/nuxeo")
                                                   .authentication("Administrator", "Administrator")
                                                   .connect();

// Upload a file
BatchUploadManager batchUploadManager = nuxeoClient.batchUploadManager();
BatchUpload batchUpload = batchUploadManager.createBatch();
File file = new File("/file/to/upload.txt");
batchUpload = batchUpload.upload("0", file, file.getName(), "text/plain", file.length());

// Execute an Automation operation with the uploaded file as input
Document doc = new Document("file", "File");
doc.set("dc:title", "new title");
doc = nuxeoClient.repository().createDocumentByPath("/folder_1", doc);
Blob blob = batchUpload.operation("Blob.AttachOnDocument").param("document", doc).execute();
```

### Referencing a Blob from a JSON Document Resource

You can reference a Blob by its batch id and file index in the JSON document you're sending to the REST API.

```
{
  "entity-type": "document",
  "properties": {
    "file:content": {
      "upload-batch":"batchId-50b2ccb2-ce69-4fdc-b24e-b4ea8c155a05",
      "upload-fileId":"0" // referencing the first file of the batch
    }
  }
}
```

Sample code using the Java client:

```
Document doc = nuxeoClient.repository().fetchDocumentByPath("/my/document/path");
doc.setPropertyValue("file:content", batchUpload.getBatchBlob());
doc = doc.updateDocument();
```

## Learn More

- Follow the course [Importing Documents / REST API Import](https://university.hyland.com/courses/e4058) at [Hyland University](https://university.hyland.com).
- Test these endpoints on your local instance with [Nuxeo API Playground](http://nuxeo.github.io/api-playground/) (see documentation to configure your local instance).

**Related Documentation**

- [HOWTO: Upload a File in Nuxeo Using REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_howto-upload-file-nuxeo-using-rest-api_index)
- [Transient Store](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_transient-store_index)
