---
"ft:title": "HOWTO: Follow a Transition If User Is Member of a Group"
"ft:originId": "nuxeo_nxdoc_2023_how-to-follow-a-transition-if-user-is-member-of-a-group_index"
---
<!-- source: nxdoc\2023\how-to-follow-a-transition-if-user-is-member-of-a-group\index.html -->

In workflows, you may want to have several paths on the workflow depending on the group of the user who launched to workflow.

The solution is to add the following test in the conditions of the transitions of a node

```
Fn.getPrincipal(workflowInitiator).isMemberOf("managers")
```

This expression will be true if the workflowInitiator is a member of the managers group. Replace the group by the one you need and "workflowInitiator" by any other user you would need. If you need to filter on the current user, you can use `CurrentUser.getActingUser()` as stated in the page [Variables Available in the Automation Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_variables-available-in-the-automation-context_index).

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
