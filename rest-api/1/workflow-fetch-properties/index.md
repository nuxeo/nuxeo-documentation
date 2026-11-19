---
"ft:title": "Workflow Fetch Properties"
"ft:originId": "nuxeo_rest-api_1_workflow-fetch-properties_index"
---
<!-- source: rest-api\1\workflow-fetch-properties\index.html -->

## initiator

Fetch the `initiator` task property as a [User entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/workflow/WORKFLOW_ID
fetch.workflow: initiator
```

## attachedDocumentIds

Fetch the `attachedDocumentIds` task property as a list of [Document entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/workflow/WORKFLOW_ID
fetch.workflow: attachedDocumentIds
```
