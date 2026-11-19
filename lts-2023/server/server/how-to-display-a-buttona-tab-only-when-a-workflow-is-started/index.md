---
"ft:title": "HOWTO: Display a Button/a Tab Only When a Workflow Is Started"
"ft:originId": "nuxeo_nxdoc_2023_how-to-display-a-buttona-tab-only-when-a-workflow-is-started_index"
---
<!-- source: nxdoc\2023\how-to-display-a-buttona-tab-only-when-a-workflow-is-started\index.html -->

## Web UI

When fetching a document through the [Rest API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api_index), you can use the [runningWorkflows enricher](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-enrichers_index) and check that `document.contextParameters.runningWorkflows` is not empty to conditionally display a [Tab](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-new-tab_index) or an [Action](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-insert-user-action_index).

**Related How-Tos**

- [HOWTO: Modify a Workflow Variable outside of Workflow Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-modify-a-workflow-variable-outside-of-workflow-context_index)
- [HOWTO: Make a Simple Task Assignment to One or Many Users](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-make-a-simple-task-assignment-to-one-or-many-users_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Workflow in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index)
- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_full-text-queries_index)
- [NXQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index)
- [Variables Available in the Automation Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_variables-available-in-the-automation-context_index)
- [Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow_index)
