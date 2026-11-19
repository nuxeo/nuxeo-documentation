---
"ft:title": "Versions Endpoint"
"ft:originId": "nuxeo_rest-api_1_versions-endpoint_index"
---
<!-- source: rest-api\1\versions-endpoint\index.html -->

## Garbage Collect Orphaned Versions

```
DELETE /management/versions/orphaned
```

### Response

If successful, returns a [bulk status entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-status-entity-type_index) representing the bulk action status of the garbage collection bulk action.

The status can be monitored using the [Bulk Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-endpoint_index).

### Status Codes

- 200 *OK* - Success.
- 409 *Conflict* - A garbage collect is already in progress.

### Sample

```
curl -X DELETE -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/versions/orphaned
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
  "action": "garbageCollectOrphanVersions",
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
