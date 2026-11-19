---
"ft:title": "WorkManager Endpoint"
"ft:originId": "nuxeo_rest-api_1_workmanager-endpoint_index"
---
<!-- source: rest-api\1\workmanager-endpoint\index.html -->

## Run Works in Failure

```
POST /management/work-manager/run-works-in-failure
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
<td><strong>timeoutSeconds</strong></td>
<td><strong>int</strong></td>
<td>The work execution timeout in seconds.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>categoryFilter</strong></td>
<td><strong>stringList</strong></td>
<td>Filter by work category</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>dryRun</strong></td>
<td><strong>boolean</strong></td>
<td>Do not effectively run works</td>
<td>Optional, default is false</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a JSON representation of the reprocessed works status.

### Status Codes

- 200 *OK* - Success.

### Sample

To specify an execution timeout:

```
curl -X POST -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/work-manager/run-works-in-failure
-d "timeoutSeconds=10&dryRun=true&categoryFilter=foo"
```

```
{
  "total": 0,
  "success": 0,
  "filtered": 0
}
```

## Learn More

- [WorkManager Dead Letter Queue](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_workmanager-dlq_index).
