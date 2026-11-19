---
"ft:title": "Node Escalation Rules Tab"
"ft:originId": "nuxeo_studio_node-escalation-rules-tab_index"
---
<!-- source: studio\node-escalation-rules-tab\index.html -->

<img src="../images/986f1115-742d-4326-b735-4384b5018a32.png" alt="Workflow Escalation Tab" width="500">

Escalation rules allow to execute an [automation chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-automation-concepts_index), depending on a condition. A scheduler checks every five minutes the condition and executes the chain if the condition is evaluated to true. Please read the escalation service page for [more information and examples of rules](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_escalation-service_index).

!!! Note
    **Escalation rules and node types:** Please note that although this tab appears on every node, escalation rules only apply to nodes awaiting for a user action to be executed (corresponding to the suspended lifecycle state).


Multiple escalation rules can be added using the **Add escalation rule** button.

- **Id**: The unique id of the escalation rule.
- **Condition**: An [MVEL expression](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_use-of-mvel-in-automation-chains_index) to state when the escalation rule should be run.
- **Chain**: The automation chain to be executed. You may create a new chain or edit an existing one using the **Create** and **Edit** buttons.
- **Multiple execution**: The automation chain is only executed once by default. If you check this box, the automation chain will be run every time Nuxeo evaluates the condition to true.
