---
"ft:title": "Connect Endpoint"
"ft:originId": "nuxeo_rest-api_1_connect-endpoint_index"
---
<!-- source: rest-api\1\connect-endpoint\index.html -->

## Get a Nuxeo Connect registration status

```
GET /management/connect/status
```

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
<td><strong>forceRefresh</strong></td>
<td><strong>boolean</strong></td>
<td>Refresh registration status from Connect server</td>
<td>Optional, default is false</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a JSON representation of the Connect registration status.

### Status Codes

- 200 _OK_ - Success.

### Sample

```
curl -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/connect/status
```

```
{
   "CLID" : "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
   "CTID" : "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy",
   "contractStatus" : "ok",
   "description" : "",
   "endDate" : "08/11/2027",
   "entity-type" : "connectStatus",
   "instanceType" : "dev",
   "message" : null,
   "registered" : true,
   "registrationExpiration" : "2027-11-08T23:59:00Z"
}
```
