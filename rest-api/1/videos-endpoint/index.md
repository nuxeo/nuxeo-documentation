---
"ft:title": "Videos Endpoint"
"ft:originId": "nuxeo_rest-api_1_videos-endpoint_index"
---
<!-- source: rest-api\1\videos-endpoint\index.html -->

## Recompute Video Conversions

```
POST /management/videos/recompute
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
<tr>
<td><strong>conversionNames</strong></td>
<td><strong>string</strong></td>
<td>One or several conversion names to recompute</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>recomputeAllVideoInfo</strong></td>
<td><strong>boolean</strong></td>
<td>Whether or not to recompute all video info. Only missing info will be recomputed if <code>false</code></td>
<td>Optional</td>
</tr>
</tbody>
</table>

The `query` defaults to:

```
SELECT * FROM Document
  WHERE ecm:mixinType = 'Video' AND ecm:isProxy = 0
    AND ecm:isVersion = 0 AND vid:transcodedVideos/0/name IS NULL
```

### Response

If successful, returns a [bulk status entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-status-entity-type_index) representing the bulk action status of the recompute bulk action.

The recompute status can be monitored using the [Bulk Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-endpoint_index).

### Status Codes

- 200 _OK_ - Success.
- 409 *Conflict* - A recompute with an empty query is already in progress.

### Sample

To recompute the video conversions for the documents matching a given query:

```
curl -X POST -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/videos/recompute \
-d 'query=SELECT * FROM Document WHERE ecm:mixinType = "Video"'
```

```
{
  "entity-type": "bulkStatus",
  "commandId": "93baf453-5d34-4bb9-9370-54ec4cce78b2",
  "state": "SCHEDULED",
  "processed": 0,
  "error": false,
  "errorCount": 0,
  "total": 0,
  "action": "recomputeVideoConversion",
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
