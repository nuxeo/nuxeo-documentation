---
"ft:title": "Thumbnails Endpoint"
"ft:originId": "nuxeo_rest-api_1_thumbnails-endpoint_index"
---
<!-- source: rest-api\1\thumbnails-endpoint\index.html -->

## Recompute Thumbnails

```
POST /management/thumbnails/recompute
```

### Body Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Type</th>
<th>Description</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>query</strong></td>
<td><strong>string</strong></td>
<td>An NXQL query to select a set of documents.</td>
<td>Optional</td>
</tr>
</tbody>
</table>

The `query` defaults to:

```
SELECT * FROM Document
  WHERE ecm:mixinType = 'Thumbnail' AND thumb:thumbnail/data IS NULL
    AND ecm:isVersion = 0 AND ecm:isProxy = 0 AND ecm:isTrashed = 0
```

### Response

If successful, returns a [bulk status entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-status-entity-type_index) representing the bulk action status of the recompute bulk action.

The recompute status can be monitored using the [Bulk Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-endpoint_index).

### Status Codes

- 200 *OK* - Success.
- 409 *Conflict* - A recompute with an empty query is already in progress.

### Sample

To recompute the thumbnails for the documents matching a given query:

```
curl -X POST -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/thumbnails/recompute \
-d 'query=SELECT * FROM Document WHERE ecm:mixinType = "Thumbnail"'
```

```
{
  "entity-type": "bulkStatus",
  "commandId": "0e1e6800-631a-4e04-a47c-241ea7b3596a",
  "state": "SCHEDULED",
  "processed": 0,
  "error": false,
  "errorCount": 0,
  "total": 0,
  "action": "recomputeThumbnails",
  "username": "system",
  "submitted": "2019-07-26T12:13:31.361Z",
  "scrollStart": null,
  "scrollEnd": null,
  "processingStart": null,
  "processingEnd": null,
  "completed": null,
  "processingMillis": 0
}
```

## Remove Thumbnails

```
DELETE /management/thumbnails/remove
```

Removes the thumbnail blob and the `Thumbnail` facet from documents matching the given query. Available since `2025.22`.

This endpoint is intended to reclaim storage. Typical use cases include:

- Purging thumbnails from archive workspaces or any set of documents that no longer needs them.
- Cleaning up existing thumbnails on repositories where thumbnail auto-generation has been disabled (see the nuxeo.thumbnail.enabled configuration property and the thumbnailConfiguration extension point on the `ThumbnailService`).

!!! Caution
    **Heavy operation:**

    This is a heavy `DELETE` operation, backed by the [Bulk Action Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_bulk-action-framework_index):

    - The NXQL `query` should be carefully scoped to the documents actually targeted.
    - The underlying `removeThumbnails` bulk action can be tuned in `nuxeo.conf` through the standard bulk action parameters (`nuxeo.bulk.action.removeThumbnails.defaultConcurrency` and `nuxeo.bulk.action.removeThumbnails.defaultPartitions`).
    - The blob garbage collector will be stressed by the resulting orphaned blobs.


### Query Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Type</th>
<th>Description</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>query</strong></td>
<td><strong>string</strong></td>
<td>An NXQL query to select the documents whose thumbnail to remove.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>queryLimit</strong></td>
<td><strong>long</strong></td>
<td>Maximum number of documents to process.</td>
<td>Optional, default is unlimited</td>
</tr>
</tbody>
</table>

The `query` defaults to:

```
SELECT * FROM Document
  WHERE ecm:mixinType = 'Thumbnail' AND thumb:thumbnail/data IS NOT NULL
    AND ecm:isProxy = 0
```

Versioned and trashed documents are intentionally included in the default query to maximize storage reclamation.

### Response

If successful, returns a [bulk status entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-status-entity-type_index) representing the bulk action status of the remove bulk action.

The remove status can be monitored using the [Bulk Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-endpoint_index).

### Status Codes

- 200 *OK* - Success.
- 409 *Conflict* - A remove with an empty query is already in progress.

### Sample

To remove the thumbnails for all eligible documents in the repository:

```
curl -X DELETE -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/thumbnails/remove
```

```
{
  "entity-type": "bulkStatus",
  "commandId": "1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
  "state": "SCHEDULED",
  "processed": 0,
  "error": false,
  "errorCount": 0,
  "total": 0,
  "action": "removeThumbnails",
  "username": "system",
  "submitted": "2026-06-30T10:00:00.000Z",
  "scrollStart": null,
  "scrollEnd": null,
  "processingStart": null,
  "processingEnd": null,
  "completed": null,
  "processingMillis": 0
}
```

To remove the thumbnails for a custom set of documents, capped at 10,000 documents:

```
curl -X DELETE -u Administrator:Administrator \
"http://localhost:8080/nuxeo/api/v1/management/thumbnails/remove?query=SELECT+*+FROM+Document+WHERE+ecm:path+STARTSWITH+'/default-domain/workspaces/archived'&queryLimit=10000"
```
