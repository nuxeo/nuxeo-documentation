---
"ft:title": "Sequencers Endpoint"
"ft:originId": "nuxeo_rest-api_1_sequencers-endpoint_index"
---
<!-- source: rest-api\1\sequencers-endpoint\index.html -->

## Get Sequencers

```
GET /management/sequencers
```

### Response

If successful, returns a JSON representation of the configured sequencers.

### Status Codes

- 200 _OK_ - Success.

### Sample

To recompute the video conversions for the documents matching a given query:

```
curl -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/sequencers
```

```
{
  "entity-type": "sequencers",
  "entries": [
    {
      "entity-type": "sequencer",
      "name": "default",
      "implementation": "org.nuxeo.ecm.core.uidgen.KeyValueStoreUIDSequencer",
      "keyValues": [
        {
          "key": "audit",
          "value": 13
        }
      ]
    }
  ]
}
```

## Init Sequencer

```
POST /management/sequencers/SEQUENCER_NAME
```

### Path Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>SEQUENCER_NAME</strong></td>
<td><strong>string</strong></td>
<td>The sequencer name.</td>
</tr>
</tbody>
</table>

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
<td><strong>key</strong></td>
<td><strong>string</strong></td>
<td>The sequencer key to init</td>
<td>Required</td>
</tr>
<tr>
<td><strong>value</strong></td>
<td><strong>number</strong></td>
<td>The sequencer value to init</td>
<td>Required</td>
</tr>
</tbody>
</table>

### Response

If successful, init the sequencer with the given `key` and `value`.

### Status Codes

- 200 _OK_ - Success.
- 400 *Bad Request* - Given key or value is null

### Sample

To init a specific sequence:

```
curl -X POST -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/sequencers/default \
-d 'key=mySequence&value=10'
```
