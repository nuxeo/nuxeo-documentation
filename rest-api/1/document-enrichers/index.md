---
"ft:title": "Document Enrichers"
"ft:originId": "nuxeo_rest-api_1_document-enrichers_index"
---
<!-- source: rest-api\1\document-enrichers\index.html -->

## acls

Get the document ACLs.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: acls
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "acls": [
      {
        "name": string,
        "aces": [
          {
            "id": string,
            "username": string | User entity,
            "externalUser": boolean,
            "permission": string,
            "granted": boolean,
            "creator": string | User entity,,
            "begin": datetime,
            "end": datetime,
            "status": string,
            "notify": boolean,
            "comment": string
          }
        ]
      }
    ]
  }
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>name</strong></td>
<td><strong>string</strong></td>
<td>The ACL name.</td>
<td></td>
</tr>
<tr>
<td><strong>aces[]</strong></td>
<td><strong>list</strong></td>
<td>The list of the ACEs (Access Control Entry).</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].id</strong></td>
<td><strong>string</strong></td>
<td>The ACE id.</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].username</strong></td>
<td><strong>string</strong> <br> or <strong>object</strong></td>
<td>The ACE username.<br> Or the ACE username user entity, if the fetch property <code>username</code> is set.</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].externalUser</strong></td>
<td><strong>string</strong></td>
<td>The ACL name.</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].permission</strong></td>
<td><strong>string</strong></td>
<td>The ACE permission.</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].granted</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the ACE is granted.</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].creator</strong></td>
<td><strong>string</strong> <br> or <strong>object</strong></td>
<td>The ACE creator.<br> Or the ACE creator user entity, if the fetch property <code>creator</code> is set.</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].begin</strong></td>
<td><strong>datetime</strong></td>
<td>The ACE begin date (W3C date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].end</strong></td>
<td><strong>datetime</strong></td>
<td>The ACE end date (W3C date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].status</strong></td>
<td><strong>string</strong></td>
<td>The ACE status. Value: <code>pending</code>, <code>effective</code> or <code>archived</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>aces[].notify</strong></td>
<td><strong>boolean</strong></td>
<td>Whether to notify the user when the ACE becomes effective.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>aces[].comment</strong></td>
<td><strong>string</strong></td>
<td>The comment for the user when the ACE becomes effective.</td>
<td>Optional</td>
</tr>
</tbody>
</table>

## audit

Get the document latest log entries.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: audit
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "audit": [
      Log Entry entity,
    ]
  }
}
```

## breadcrumb

Get the list of all parent documents.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: breadcrumb
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "breadcrumb": {
      "entity-type": "documents",
      "entries": [
        Document entity
      ]
    }
  }
}
```

## children

Get the list of all children documents.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: children
```

### Resource Representation

```
{
  "entity-type": "document",
  "path": "/default-domain",
  ...
  "contextParameters": {
    "children": {
      "entity-type": "documents",
      "entries": [
        Document entity
      ]
    }
  }
}
```

## collections

Get the collections the document belongs to.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: collections
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "collections": [
      Document entity
    ]
  }
}
```

## documentURL

Get the document URL.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: documentURL
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "documentURL": string
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>documentURL</strong></td>
<td><strong>string</strong></td>
<td>The document URL.</td>
<td></td>
</tr>
</tbody>
</table>

## favorites

Add a Boolean flag indicating whether the document belongs to the user's Favorites.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: favorites
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "favorites": boolean
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>favorites</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the document belongs to the user&#x27;s Favorites.</td>
<td></td>
</tr>
</tbody>
</table>

## firstAccessibleAncestor

Get the closest accessible document's ancestor.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: firstAccessibleAncestor
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "firstAccessibleAncestor": Document entity
  }
}
```

## hasContent

Add a boolean flag indicating whether the document has children or members.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: hasContent
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "hasContent": boolean
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>hasContent</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the document has children or members.</td>
<td></td>
</tr>
</tbody>
</table>

## hasFolderishChild

Add a boolean flag indicating whether the document has folderish children.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: hasFolderishChild
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "hasFolderishChild": boolean
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>favorites</strong></td>
<td><strong>hasFolderishChild</strong></td>
<td>Whether the document has folderish children.</td>
<td></td>
</tr>
</tbody>
</table>

## highlight

Get the Elasticsearch highlights for a page provider.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/search/lang/pp/PAGE_PROVIDER_NAME
enrichers.document: highlight
```

### Resource Representation

```
{
  "entity-type": "documents",
  "entries" : [
    {
      "entity-type": "document",
      "contextParameters": {
        "highlight": [
          {
            "field": string,
            "segments": [
              string
            ]
          }
        ]
      }
    }
  ],
  ...
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>field</strong></td>
<td><strong>string</strong></td>
<td>The highlight field.</td>
<td></td>
</tr>
<tr>
<td><strong>segments</strong></td>
<td><strong>list</strong></td>
<td>The list of segments with highlighted text for the given field.</td>
<td></td>
</tr>
</tbody>
</table>

## pendingTasks

Get the document pending tasks for the current user.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: pendingTasks
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "pendingTasks": [
      Task entity
    ]
}
```

## permissions

Get the permissions available for the current user.

\###Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: permissions
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "permissions": [
      string
    ]
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>permissions</strong></td>
<td><strong>list</strong></td>
<td>The list of available permissions for the current user.</td>
<td></td>
</tr>
</tbody>
</table>

## preview

Get the preview URL.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: preview
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "preview": {
      "url": string
    }
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>url</strong></td>
<td><strong>string</strong></td>
<td>The document preview URL.</td>
<td></td>
</tr>
</tbody>
</table>

## publications

Get the document publications count.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: publications
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "publications": {
      "resultCount": long
    }
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>resultCount</strong></td>
<td><strong>long</strong></td>
<td>The document publications count.</td>
<td></td>
</tr>
</tbody>
</table>

## renditions

Get the document renditions.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: renditions
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "renditions": [
      {
        "name": string,
        "kind": string,
        "icon": string,
        "url": string
      }
    ]
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>name</strong></td>
<td><strong>string</strong></td>
<td>The rendition name.</td>
<td></td>
</tr>
<tr>
<td><strong>kind</strong></td>
<td><strong>string</strong></td>
<td>The rendition kind.</td>
<td></td>
</tr>
<tr>
<td><strong>icon</strong></td>
<td><strong>string</strong></td>
<td>The rendition icon URL.</td>
<td></td>
</tr>
<tr>
<td><strong>url</strong></td>
<td><strong>string</strong></td>
<td>The rendition URL.</td>
<td></td>
</tr>
</tbody>
</table>

## runnableWorkflows

Get document runnable workflows for the current user.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: runnableWorkflows
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "runnableWorkflows": [
      Document entity
    ]
}
```

## runningWorkflows

Get document running workflows for the current user.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: runningWorkflows
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "runningWorkflows": [
      Workflow entity
    ]
}
```

## subscribedNotifications

Get the current user subscribed notifications for the document.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: subscribedNotifications
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "subscribedNotifications": [
      string
    ]
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>subscribedNotifications</strong></td>
<td><strong>list</strong></td>
<td>The list of subscribed notifications.</td>
<td></td>
</tr>
</tbody>
</table>

## subtypes

Get the document allowed subtypes.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: subtypes
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "subtypes": [
      {
        "type": string,
        "facets": [
          string,
        ]
      }
    ]
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>type</strong></td>
<td><strong>string</strong></td>
<td>The subtype type.</td>
<td></td>
</tr>
<tr>
<td><strong>facets</strong></td>
<td><strong>list</strong></td>
<td>The subtype facets.</td>
<td></td>
</tr>
</tbody>
</table>

## tags

Get the document tags.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: tags
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "tags": [
      string
    ]
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>tags</strong></td>
<td><strong>list</strong></td>
<td>The list of tags.</td>
<td></td>
</tr>
</tbody>
</table>

## thumbnail

Get the document thumbnail URL.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: thumbnail
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "thumbnail": {
      "url": string
    }
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>url</strong></td>
<td><strong>string</strong></td>
<td>The thumbnail URL.</td>
<td></td>
</tr>
</tbody>
</table>

## userVisiblePermissions

Get the document user visible permissions.

### Invokation

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
enrichers.document: userVisiblePermissions
```

### Resource Representation

```
{
  "entity-type": "document",
  ...
  "contextParameters": {
    "userVisiblePermissions": [
      string
    ]
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>userVisiblePermissions</strong></td>
<td><strong>list</strong></td>
<td>The document user visible permissions.</td>
<td></td>
</tr>
</tbody>
</table>
