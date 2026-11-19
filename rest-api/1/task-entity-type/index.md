---
"ft:title": "Task"
"ft:originId": "nuxeo_rest-api_1_task-entity-type_index"
---
<!-- source: rest-api\1\task-entity-type\index.html -->

Representation of a [Task](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_workflow_index).

## Resource Representation

```
{
  "entity-type": "task",
  "id": string,
  "name": string,
  "workflowInstanceId": string,
  "workflowModelName": string,
  "workflowInitiator": string | User entity,
  "workflowTitle": string,
  "workflowLifeCycleState": string,
  "graphResource": string,
  "state": string,
  "directive": string,
  "created": datetime,
  "dueDate": datetime,
  "nodeName": string,
  "targetDocumentIds": [
    string | Document entity
  ],
  "actors": [
    { "id": string } | User entity
  ],
  "delegatedActors": [
    { "id": string } | User entity
  ],
  "comments": {
    "author": string,
    "text": string,
    "date": datetime
  },
  "variables": object,
  "taskInfo": {
    "allowTaskReassignment": boolean,
    "taskActions": [
      {
        "name": string,
        "url": string,
        "label": string,
        "validate": boolean
      }
    ]
  },
  "layoutResource": {
    "name": string,
    "url": string
  },
  "schemas": [
    {
      "name": string,
      "url": string
    }
  ],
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
<td>The entity type name. Value: the fixed string <code>&quot;task&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>id</strong></td>
<td><strong>string</strong></td>
<td>The task id.</td>
<td></td>
</tr>
<tr>
<td><strong>name</strong></td>
<td><strong>string</strong></td>
<td>The task name.</td>
<td></td>
</tr>
<tr>
<td><strong>workflowInstanceId</strong></td>
<td><strong>string</strong></td>
<td>The workflow instance id.</td>
<td></td>
</tr>
<tr>
<td><strong>workflowModelName</strong></td>
<td><strong>string</strong></td>
<td>The workflow model name.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>workflowInitiator</strong></td>
<td><strong>string</strong> <br> or <strong>object</strong></td>
<td>The workflow initiator id.<br> Or the workflow initiator user entity, if the fetch property <code>workflowInitiator</code> is set.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>workflowTitle</strong></td>
<td><strong>string</strong></td>
<td>The workflow title.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>workflowLifeCycleState</strong></td>
<td><strong>string</strong></td>
<td>The workflow life cycle state.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>graphResource</strong></td>
<td><strong>string</strong></td>
<td>The workflow graph resource URL.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>state</strong></td>
<td><strong>string</strong></td>
<td>The task life cycle state.</td>
<td></td>
</tr>
<tr>
<td><strong>directive</strong></td>
<td><strong>string</strong></td>
<td>The task directive.</td>
<td></td>
</tr>
<tr>
<td><strong>created</strong></td>
<td><strong>string</strong></td>
<td>The time at which the task was created (W3C date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>dueDate</strong></td>
<td><strong>string</strong></td>
<td>The time at which the task is due (W3C date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>nodeName</strong></td>
<td><strong>string</strong></td>
<td>The task node name.</td>
<td></td>
</tr>
<tr>
<td><strong>targetDocumentIds[]</strong></td>
<td><strong>list</strong></td>
<td>The list of target document ids.<br> Or the list of target document entities, if the fetch property <code>targetDocumentIds</code> is set.</td>
<td></td>
</tr>
<tr>
<td><strong>actors[]</strong></td>
<td><strong>list</strong></td>
<td>The list of actor ids.<br> Or the list of actor user entities, if the fetch property <code>actors</code> is set.</td>
<td></td>
</tr>
<tr>
<td><strong>delegatedActors[]</strong></td>
<td><strong>list</strong></td>
<td>The list of delegated actor ids.<br> Or the list of delegated actor user entities, if the fetch property <code>actors</code> is set.</td>
<td></td>
</tr>
<tr>
<td><strong>comments[]</strong></td>
<td><strong>list</strong></td>
<td>The list of comments.</td>
<td></td>
</tr>
<tr>
<td><strong>comments[].author</strong></td>
<td><strong>string</strong></td>
<td>The comment author id.</td>
<td></td>
</tr>
<tr>
<td><strong>comments[].text</strong></td>
<td><strong>string</strong></td>
<td>The comment text.</td>
<td></td>
</tr>
<tr>
<td><strong>comments[].date</strong></td>
<td><strong>datetime</strong></td>
<td>The comment date (W3C date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>variables</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of task variables.</td>
<td></td>
</tr>
<tr>
<td><strong>taskInfo</strong></td>
<td><strong>object</strong></td>
<td>The task information.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>taskInfo.allowTaskReassignment</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the task can be reassigned.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>taskInfo.taskActions[]</strong></td>
<td><strong>list</strong></td>
<td>The list of task actions.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>taskInfo.taskActions[].name</strong></td>
<td><strong>string</strong></td>
<td>The action name.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>taskInfo.taskActions[].url</strong></td>
<td><strong>string</strong></td>
<td>The action URL.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>taskInfo.taskActions[].label</strong></td>
<td><strong>string</strong></td>
<td>The action label.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>taskInfo.taskActions[].validate</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the action bypass validation.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>layoutResource</strong></td>
<td><strong>object</strong></td>
<td>The task layout resource.</td>
<td></td>
</tr>
<tr>
<td><strong>layoutResource.name</strong></td>
<td><strong>string</strong></td>
<td>The layout name.</td>
<td></td>
</tr>
<tr>
<td><strong>layoutResource.url</strong></td>
<td><strong>string</strong></td>
<td>The layout resource URL.</td>
<td></td>
</tr>
<tr>
<td><strong>schemas[]</strong></td>
<td><strong>list</strong></td>
<td>The list of task schemas.</td>
<td></td>
</tr>
<tr>
<td><strong>schemas[].name</strong></td>
<td><strong>string</strong></td>
<td>The schema name.</td>
<td></td>
</tr>
<tr>
<td><strong>schemas[].url</strong></td>
<td><strong>string</strong></td>
<td>The schema resource URL.</td>
<td></td>
</tr>
<tr>
<td><strong>contextParameters</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs filled by enabled enrichers.</td>
<td>Optional</td>
</tr>
</tbody>
</table>
