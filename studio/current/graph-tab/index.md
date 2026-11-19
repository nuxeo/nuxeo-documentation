---
"ft:title": "Graph Tab"
"ft:originId": "nuxeo_studio_graph-tab_index"
---
<!-- source: studio\graph-tab\index.html -->

<img src="../images/722153f8-ec36-4e2d-9a47-2c7f57317c56.png" alt="Workflow Graph Tab" width="500">

The Graph tab is where you define how steps of your workflow are ordered, by dropping nodes and pulling transitions between them. If you hover over a node, an **Edit** button will be displayed. It allows you to edit the properties of the node, in a [multi-tab pop-up](https://docs.hyland.com/access?ft:originId=nuxeo_studio_node-popup_index).

Two kinds of nodes are available, one creates a user task, the other is automatic (the workflow engine goes over it and immediately follows the output transitions).

On the left side menu of the graph tab, you will find the items below:

- **Resize graph editor**: It is possible that your graph does not fit in the default allocated design area. Click on **Resize graph editor** to make it larger. A **Reduce size** button will be added in a future version of Nuxeo Studio. Click on **Discard changes** to go back to the current size.
- **Clear graph**: Beware, this button will delete all your graph after a warning.
- **Node library**: Lists different pre-configured nodes. You can drag'n'drop and modify them in the design area.

## Node library

### Automated Tasks

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Type</th>
<th>Role</th>
</tr>
</thead>
<tbody>
<tr>
<td>Node</td>
<td>Creates an automated task ran by the workflow engine according to an input and an output automation chains.</td>
</tr>
</tbody>
</table>

### User Tasks

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Type</th>
<th>Role</th>
</tr>
</thead>
<tbody>
<tr>
<td>Accept/Reject</td>
<td>Creates a node with two transitions: accept and reject.</td>
</tr>
<tr>
<td>Approve</td>
<td>Creates a node and an approve transition.</td>
</tr>
<tr>
<td>Multiple Tasks</td>
<td>Creates a task that has to be fulfilled by every assignee. The workflow is resumed only when all tasks created by this node are completed.</td>
</tr>
<tr>
<td>Simple task</td>
<td>Creates a task that can be fulfilled by any of the assignees.</td>
</tr>
</tbody>
</table>

### Structural Nodes

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Type</th>
<th>Role</th>
</tr>
</thead>
<tbody>
<tr>
<td>Fork 2 ways</td>
<td>Creates two transitions from one node.</td>
</tr>
<tr>
<td>Fork 3 ways</td>
<td>Creates three transitions from one node.</td>
</tr>
<tr>
<td>Merge</td>
<td>Merges two transitions into one output node.</td>
</tr>
<tr>
<td>Start</td>
<td>Creates a starting node. Only one starting node must be inserted in the workflow.</td>
</tr>
<tr>
<td>Stop</td>
<td>Creates an ending node. Stops the execution of the workflow.</td>
</tr>
<tr>
<td>Sub workflow</td>
<td>Calls another workflow in the workflow. The main workflow is suspended while the sub workflow runs, and resumes when the sub workflow ends.</td>
</tr>
</tbody>
</table>

For more information on sub workflows, see Sub workflow example.
