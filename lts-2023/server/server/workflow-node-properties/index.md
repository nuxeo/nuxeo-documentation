---
"ft:title": "Workflow Node Properties"
"ft:originId": "nuxeo_nxdoc_2023_workflow-node-properties_index"
---
<!-- source: nxdoc\2023\workflow-node-properties\index.html -->

This page lists all the properties of a node. A workflow instance is made of several nodes linked by some transitions.

## Node Variables

Node variables are persisted on the node document. These are metadata stored on a dynamic [facet](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_available-facets_index), in a schema named `var_$NodeId`.

## Node Properties

### Principle

At low level, there is only one type of node and the workflow engine behavior will change depending on the value of the properties of this node. In the [Nuxeo Studio Modeler](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index), you will find several kinds of node, that are actually just some sort of presets on top of the generic node. There are more than 40 parameters that can be configured on a node. They are all stored on the "route_node" schema of the "RouteNode" document.

Workflow variables are also available on the node properties, in a schema named `var_$WorkflowModelName`.

### Identification

`nodeId`: Id of the node, that is generated from Studio.

### Graph Behavior

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>start</code></td>
<td>Must be equal to <code>true</code> only on the node where the workflow engine should start to execute the given workflow.</td>
</tr>
<tr>
<td><code>stop</code></td>
<td>Sends a Stop workflow event. When the workflow arrives on such a node, it stops the execution of the workflow definitively.</td>
</tr>
<tr>
<td><code>merge</code></td>
<td>When this is &#x27;true&#x27;, this is a merge node: the workflow is suspended on this node, waiting for all incoming transitions to this node to be evaluated to &#x27;true&#x27;.</td>
</tr>
<tr>
<td><code>executeOnlyFirstTransition</code></td>
<td>Follows the first transition that is equal to <code>true</code>, and only that one.</td>
</tr>
<tr>
<td><code>subRouteModelExpr</code></td>
<td>When this one is filled, the workflow engine runs the given process model on the same bound document list. This is used for the &quot;sub workflow node&quot; template in Studio.</td>
</tr>
<tr>
<td><code>subRouteInstanceId</code></td>
<td>The id of the instance of the subworkflow once it has been launched.</td>
</tr>
<tr>
<td><code>subRouteVariables</code></td>
<td>The variables to pass to the subworkflow when starting it.</td>
</tr>
<tr>
<td><code>transitions</code></td>
<td>There must be at least one transition. Each transition has the following character <code>:</code></td>
</tr>
<tr>
<td><code>transition:chain</code></td>
<td>The chain to execute when going into a transition.</td>
</tr>
<tr>
<td><code>transition:condition</code></td>
<td>Workflow engine goes into that transition only if the condition is evaluated to <code>true</code>.</td>
</tr>
<tr>
<td><code>transition:name</code></td>
<td>The name of the transition.</td>
</tr>
<tr>
<td><code>transition:targetId</code></td>
<td>The id of the target node of the transition.</td>
</tr>
<tr>
<td><code>transition:label</code></td>
<td>The displayed name of the transition.</td>
</tr>
<tr>
<td><code>inputChain</code></td>
<td>The chain executed when the workflow engine starts running the node.</td>
</tr>
<tr>
<td><code>outputChain</code></td>
<td>The chain executed when the workflow engine quits the node, before entering a &quot;transition&quot;.</td>
</tr>
</tbody>
</table>

### Execution History

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>startDate</code></td>
<td>Workflow engines stores here when it started running the node. If the node is run multiple times in a workflow (in a loop for example), it stores the last date the workflow started running this node.</td>
</tr>
<tr>
<td><code>endDate</code></td>
<td>Workflow engines store here when it goes out of the node, the last time the node is run.</td>
</tr>
<tr>
<td><code>lastActor</code></td>
<td>The last actor having done an action on the node. Useful most of the time in the output Automation chain to know who resumed the node.</td>
</tr>
<tr>
<td><code>count</code></td>
<td>The number of times the workflow engine ran this node.</td>
</tr>
<tr>
<td><code>canceled</code></td>
<td>When the workflow is canceled, all nodes are marked as canceled.</td>
</tr>
<tr>
<td><code>tasksInfo</code></td>
<td>Holds information about all tasks created by a node. For every task: the life cycle state (ended or not), the user who ended the task, the comment if any and the id of the button the user clicked to complete the task (status).</td>
</tr>
</tbody>
</table>

### Tasks

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>hasTask</code></td>
<td>If true, the workflow engine creates a task when running this node. The workflow is resumed only when this task is completed.</td>
</tr>
<tr>
<td><code>hasMultipleTasks</code></td>
<td>If true, the workflow engine creates a task for each assignee. The workflow is resumed only when all tasks created by this node are completed.</td>
</tr>
<tr>
<td><code>taskDocType</code></td>
<td>The tasks created by the workflow engine (by calling the TaskService) are documents of type &quot;TaskDoc&quot;. You can change this if you need custom metadata on the task document (to be displayed on the task dashboard for example). Your document type must have the facets &quot;Task&quot; and &quot;RoutingTask&quot; and the &quot;task&quot; lifecycle.</td>
</tr>
<tr>
<td><code>taskDescription</code></td>
<td>Currently not used.</td>
</tr>
<tr>
<td><code>taskDirective</code></td>
<td>The directive of the task. Should put instructions here for the user to close his task.</td>
</tr>
<tr>
<td><code>taskDueDate</code></td>
<td>The due date for the task. The workflow engine does nothing with this information by default. Can be leveraged by an escalation rule.</td>
</tr>
<tr>
<td><code>taskDueDateExpr</code></td>
<td>The task dueDate will be dynamically computed from this MVEL expression.</td>
</tr>
<tr>
<td><code>taskAssignees</code></td>
<td>The assignees for the task. Users should be prefixed by &quot;<code>user:</code>&quot; and groups by &quot;<code>group:</code>&quot;</td>
</tr>
<tr>
<td><code>taskAssigneesExpr</code></td>
<td>Assignees are dynamically computed from this MVEL expression when the workflow is run.</td>
</tr>
<tr>
<td><code>taskAssigneesPermission</code></td>
<td>Grant specific permission to the task assignees on the documents following the workflow (automatically removed by the workflow engine once the task is completed).</td>
</tr>
<tr>
<td><code>allowTaskReassignment</code></td>
<td>When true, the reassign user action is displayed to the assignee.</td>
</tr>
<tr>
<td><code>taskNotificationTemplate</code></td>
<td>The template of the email that is sent to the assignee when she is assigned a task. If no template is selected, no notification is sent. <strong>workflowTaskAssigned</strong> is the default mail template.</td>
</tr>
<tr>
<td><code>taskLayout</code></td>
<td>The layout (form) that is displayed to the assignee for resolving the task.</td>
</tr>
<tr>
<td><code>taskButtons</code></td>
<td>The buttons that are displayed to the assignee for solving the task.</td>
</tr>
<tr>
<td><code>name</code></td>
<td>The id of the button, can be used in the transitions condition.</td>
</tr>
<tr>
<td><code>label</code></td>
<td>The label used for the button in the UI.</td>
</tr>
<tr>
<td><code>filter</code></td>
<td>Filtering information, used in the UI too (no low level control).</td>
</tr>
<tr>
<td><code>taskY</code></td>
<td>The position of the node on the Y axis.</td>
</tr>
<tr>
<td><code>taskX</code></td>
<td>The position of the node on the X axis.</td>
</tr>
</tbody>
</table>

### Escalation ( escalationRules )

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>name</code></td>
<td>The name of the escalation rule (technical id)</td>
</tr>
<tr>
<td><code>multipleExecution</code></td>
<td>When set to true, the rule is evaluated periodically, otherwise it is evaluated only once.</td>
</tr>
<tr>
<td><code>condition</code></td>
<td>The condition to know if the rule should be executed or not.</td>
</tr>
<tr>
<td><code>chain</code></td>
<td>The name of the chain that should be executed if the condition is true.</td>
</tr>
</tbody>
</table>
