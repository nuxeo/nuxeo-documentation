---
"ft:title": "HOWTO: Refresh the Task Widget on the Summary Tab"
"ft:originId": "nuxeo_nxdoc_2021_how-to-refresh-the-task-widget-on-the-summary-tab_index"
---
<!-- source: nxdoc\2021\how-to-refresh-the-task-widget-on-the-summary-tab\index.html -->

If you start a workflow automatically using the [Workflow > StartWorkflow](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewOperation/Context.StartWorkflow) operation and that your workflow's first node creates a task to the workflow initiator, you need to use in the input chain the **[User Interface > Raise Seam events](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewOperation/Seam.RaiseEvents)** operation, with the value `workflowNewProcessStarted` for the event name.

If you cancel a workflow automatically using the [Workflow > CancelWorkflow](http://explorer.nuxeo.com/nuxeo/site/distribution/server-10.10/viewOperation/WorkflowInstance.Cancel) operation, you need to use in the input chain the **[User Interface > Raise Seam events](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewOperation/Seam.RaiseEvents)** operation, with the value `WorkflowInstance.Cancel` for the event name.

**Related How-Tos**

- [HOWTO: Modify a Workflow Variable outside of Workflow Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-modify-a-workflow-variable-outside-of-workflow-context_index)
- [HOWTO: Make a Simple Task Assignment to One or Many Users](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-make-a-simple-task-assignment-to-one-or-many-users_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-index_index)

**Related Documentation**

- [Workflow in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index)
- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_full-text-queries_index)
- [NXQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nxql_index)
- [Variables Available in the Automation Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_variables-available-in-the-automation-context_index)
- [Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_workflow_index)
