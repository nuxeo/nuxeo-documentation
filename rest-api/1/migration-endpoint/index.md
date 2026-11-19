---
"ft:title": "Migration Endpoint"
"ft:originId": "nuxeo_rest-api_1_migration-endpoint_index"
---
<!-- source: rest-api\1\migration-endpoint\index.html -->

## Get All Migration Objects

```
GET /management/migration
```

### Response

If successful, returns a JSON representation of all migration objects.

### Status Codes

- 200 _OK_ - Success.

### Sample

```
curl -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/migration
```

```
{
  "entity-type": "migrations",
  "entries": [
    {
      "entity-type": "migration",
      "id": "trash-storage",
      "description": "Migration of in the trash storage model",
      "descriptionLabel": "migration.trash-storage",
      "status": {
        "state": "property",
        "step": null,
        "startTime": 0,
        "pingTime": 0,
        "progressMessage": null,
        "progressNum": 0,
        "progressTotal": 0,
        "running": false
      },
      "steps": []
    },
    ...and so on...
  ]
}
```

## Get Migration Object

```
GET /management/migration/MIGRATION_ID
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
<td><strong>MIGRATION_ID</strong></td>
<td><strong>string</strong></td>
<td>The migration id.</td>
</tr>
</tbody>
</table>

If no `MIGRATION_ID` is passed, returns all migration objects, see Get All Migrations.

### Response

If successful, returns a JSON representation of the requested migration object.

### Status Codes

- 200 _OK_ - Success.
- 404 *Not Found* - Migration with the given `MIGRATION_ID` does not exist.

### Sample

```
curl -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/migration/trash-storage
```

```
{
  "entity-type": "migration",
  "id": "trash-storage",
  "description": "Migration of in the trash storage model",
  "descriptionLabel": "migration.trash-storage",
  "status": {
    "state": "property",
    "step": null,
    "startTime": 0,
    "pingTime": 0,
    "progressMessage": null,
    "progressNum": 0,
    "progressTotal": 0,
    "running": false
  },
  "steps": []
}
```

## Probe a Migration Object

```
POST /management/migration/MIGRATION_ID/probe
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
<td><strong>MIGRATION_ID</strong></td>
<td><strong>string</strong></td>
<td>The migration id.</td>
</tr>
</tbody>
</table>

### Response

If successful, probes the current state of a migration by analyzing persistent data, sets it as the new current state, then returns a JSON representation of the requested migration object.

### Status Codes

- 200 _OK_ - Success.
- 404 *Not Found* - Migration with the given `MIGRATION_ID` does not exist.

### Sample

```
curl -X POST -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/migration/trash-storage/probe
```

```
{
  "entity-type": "migration",
  "id": "trash-storage",
  "description": "Migration of in the trash storage model",
  "descriptionLabel": "migration.trash-storage",
  "status": {
    "state": "property",
    "step": null,
    "startTime": 0,
    "pingTime": 0,
    "progressMessage": null,
    "progressNum": 0,
    "progressTotal": 0,
    "running": false
  },
  "steps": []
}
```

## Run a Migration

```
POST /management/migration/MIGRATION_ID/run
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
<td><strong>MIGRATION_ID</strong></td>
<td><strong>string</strong></td>
<td>The migration id.</td>
</tr>
</tbody>
</table>

### Response

If successful, probes the current state of a migration by analyzing persistent data, sets it as the new current state, then runs the migration asynchronously.

### Status Codes

- 202 *Accepted* - Success.
- 400 *Bad Request* - Migration with the given `MIGRATION_ID` does not exist.

### Sample

```
curl -X POST -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/migration/trash-storage/run
```

## Run a Migration Step

```
POST /management/migration/MIGRATION_ID/run/MIGRATION_STEP_ID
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
<td><strong>MIGRATION_ID</strong></td>
<td><strong>string</strong></td>
<td>The migration id.</td>
</tr>
<tr>
<td><strong>MIGRATION_STEP_ID</strong></td>
<td><strong>string</strong></td>
<td>The migration step id.</td>
</tr>
</tbody>
</table>

### Response

If successful, runs the migration step asynchronously.

### Status Codes

- 202 *Accepted* - Success.
- 400 *Bad Request* - Migration with the given `MIGRATION_ID` or `MIGRATION_STEP_ID` does not exist.

### Sample

```
curl -X POST -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/migration/comment-storage/run/property-to-secured
```
