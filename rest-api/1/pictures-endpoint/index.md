---
"ft:title": "Pictures Endpoint"
"ft:originId": "nuxeo_rest-api_1_pictures-endpoint_index"
---
<!-- source: rest-api\1\pictures-endpoint\index.html -->

## Recompute Picture Views

```
POST /management/pictures/recompute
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
<td>An NXQL query.</td>
<td>Optional</td>
</tr>
</tbody>
</table>

The `query` defaults to:

```
SELECT * FROM Document
  WHERE ecm:mixinType = 'Picture' AND picture:views/*/title IS NULL
```

### Response

If successful, returns a [bulk status entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-status-entity-type_index) representing the bulk action status of the recompute bulk action.

The recompute status can be monitored using the [Bulk Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-endpoint_index).

### Status Codes**

- 200 *OK* - Success.
- 409 *Conflict* - A recompute with an empty query is already in progress.

### Sample

To recompute the picture views for the documents matching a given query:

```
curl -X POST -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/pictures/recompute \
-d 'query=SELECT * FROM Document WHERE ecm:mixinType = "Picture"'
```

```
{
   "entity-type": "bulkStatus",
   "commandId": "93baf453-5d34-4bb9-9370-54ec4ffe78b2",
   "state": "SCHEDULED",
   "processed": 0,
   "error": false,
   "errorCount": 0,
   "total": 0,
   "action": "recomputeViews",
   "username": "system",
   "submitted": "2019-07-26T12:10:07.567Z",
   "scrollStart": null,
   "scrollEnd": null,
   "processingStart": null,
   "processingEnd": null,
   "completed": null,
   "processingMillis": 0
}
```
