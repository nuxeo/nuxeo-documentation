---
"ft:title": "Workflow"
"ft:originId": "nuxeo_rest-api_1_workflow-entity-type_index"
---
<!-- source: rest-api\1\workflow-entity-type\index.html -->

Representation of a [Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_workflow_index).

## Resource Representation

```
{
  "entity-type": "workflow",
  "id": string,
  "name": string,
  "title": string,
  "state": string,
  "workflowModelName": string,
  "initiator": string | User entity,
  "attachedDocumentIds": [
    { "id": string } | Document entity
  ],
  "variables": object,
  "graphResource": string,
  "contextParameters": object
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
<td><strong>entity-type</strong></td>
<td><strong>string</strong></td>
<td>The entity type name. Value: the fixed string <code>&quot;workflow&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>id</strong></td>
<td><strong>string</strong></td>
<td>The workflow id.</td>
<td></td>
</tr>
<tr>
<td><strong>name</strong></td>
<td><strong>string</strong></td>
<td>The workflow name.</td>
<td></td>
</tr>
<tr>
<td><strong>title</strong></td>
<td><strong>string</strong></td>
<td>The workflow title.</td>
<td></td>
</tr>
<tr>
<td><strong>state</strong></td>
<td><strong>string</strong></td>
<td>The workflow life cycle state.</td>
<td></td>
</tr>
<tr>
<td><strong>workflowModelName</strong></td>
<td><strong>string</strong></td>
<td>The workflow model name.</td>
<td></td>
</tr>
<tr>
<td><strong>initiator</strong></td>
<td><strong>string</strong> <br> or <strong>object</strong></td>
<td>The workflow initiator id.<br> Or the workflow initiator user entity, if the fetch property <code>initiator</code> is set.</td>
<td></td>
</tr>
<tr>
<td><strong>attachedDocumentIds</strong></td>
<td><strong>list</strong></td>
<td>The list of attached document ids.<br> Or the list of attached document entities, if the fetch property <code>attachedDocumentIds</code> is set.</td>
<td></td>
</tr>
<tr>
<td><strong>variables</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of workflow variables.</td>
<td>Optional, present if the workflow is an instance.</td>
</tr>
<tr>
<td><strong>graphResource</strong></td>
<td><strong>string</strong></td>
<td>The workflow graph resource URL.</td>
<td>Optional, present if the workflow is an instance.</td>
</tr>
<tr>
<td><strong>contextParameters</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs filled by enabled enrichers.</td>
<td>Optional</td>
</tr>
</tbody>
</table>
