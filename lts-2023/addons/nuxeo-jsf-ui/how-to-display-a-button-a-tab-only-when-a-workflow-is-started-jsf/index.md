---
"ft:title": "HOWTO: Display a Button/a Tab Only When a Workflow Is Started - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-display-a-button-a-tab-only-when-a-workflow-is-started-jsf_index"
---
<!-- source: nxdoc\2023\how-to-display-a-button-a-tab-only-when-a-workflow-is-started-jsf\index.html -->

You can use the following custom condition on the user action or the tab filtering conditions, on the field **"Custom EL expression"**:

```
#{routingActions.hasRelatedRoute()}
```

**Related How-Tos**

- [HOWTO: Display a Button/a Tab Only When a Workflow Is Started with Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-display-a-buttona-tab-only-when-a-workflow-is-started_index)
- [How to Make a Simple Task Assignment to One or Many Users](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-make-a-simple-task-assignment-to-one-or-many-users_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Workflow in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index)
- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_full-text-queries_index)
- [NXQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index)
- [Variables Available in the Automation Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_variables-available-in-the-automation-context_index)
- [Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow_index)
