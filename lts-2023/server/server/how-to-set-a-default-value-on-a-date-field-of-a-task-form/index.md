---
"ft:title": "HOWTO: Set a Default Value on a Date Field of a Task Form"
"ft:originId": "nuxeo_nxdoc_2023_how-to-set-a-default-value-on-a-date-field-of-a-task-form_index"
---
<!-- source: nxdoc\2023\how-to-set-a-default-value-on-a-date-field-of-a-task-form\index.html -->

Let's say we have a workflow variable in a workflow whose name is `due_date`. In the first node of the workflow, a task asks the workflow initiator to fill-in the participants. He/She also has to set the due date, but a value is already suggested: The current date plus seven days.

While desinging your workflow in [Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index), in order to pre-set the `due_date` value, you can use an `input automation chain` on the node (`General` tab of the `Node Properties` dialog). In this automation chain, you use the `Workflow Context>Set Workflow Variable`.

Fill in the following parameters:

- name: `due_date`
- value: `@{CurrentDate.days(7).date}`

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
