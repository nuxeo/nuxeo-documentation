---
"ft:title": "HOWTO: Make a Simple Task Assignment to One or Many Users"
"ft:originId": "nuxeo_nxdoc_2021_how-to-make-a-simple-task-assignment-to-one-or-many-users_index"
---
<!-- source: nxdoc\2021\how-to-make-a-simple-task-assignment-to-one-or-many-users\index.html -->

Sometimes you want to assign a task to one or many users, without requiring a dedicated process model. You can [create a button, link or icon and bind it to an automation chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-create-an-automation-chain_index), that will use the "Create task" operation, in the "Services" category.

This operation will assign a task to users or groups of users, which are defined by the parameter "variable name for actors prefixed ids". This parameter either accepts:

- the user name,
- the group name (the syntax for groups is `group:groupname`),
- a context variable referring to them. This context variable can typically be defined in the "Get Users and Groups" operation that must be in the same automation chain. That operation stores a variable with some users and groups given the rights they have on an input document.

Once a user that is assigned the task accepts or rejects the task, the automation chain given in parameters of the `Create task` operation is executed.

**Related How-Tos**

- [HOWTO: Modify a Workflow Variable outside of Workflow Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-modify-a-workflow-variable-outside-of-workflow-context_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-index_index)

**Related Documentation**

- [Workflow in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index)
- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_full-text-queries_index)
- [NXQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nxql_index)
- [Variables Available in the Automation Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_variables-available-in-the-automation-context_index)
- [Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_workflow_index)
