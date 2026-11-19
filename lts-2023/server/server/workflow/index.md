---
"ft:title": "Workflow"
"ft:originId": "nuxeo_nxdoc_2023_workflow_index"
---
<!-- source: nxdoc\2023\workflow\index.html -->

## Concept

The [Nuxeo workflow engine](https://www.nuxeo.com/content-services-platform/features/workflows/) provides the usual features you would expect from a workflow engine and leverages the main modules of the platform: the repository, the Automation service, layouts for all the user interactions and process implementations. It provides high level features regarding task management such as filterable tasks lists, reminders, task reassignment, task delegation, task reminders. You need to understand correctly those concepts before playing with the workflow engine.

A workflow is conceptually defined using a graph. Workflow graphs are [configured from Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index).

The workflow engine provides means to implement most of BPMN concepts: Fork, merge, decision, branching point, exclusiveness, inclusiveness, looping, human tasks, services tasks, multiple instances, events, data objects, subprocess, join. Note that those standard concepts are not all exposed as is on the graph editor, but can still be implemented leveraging what is provided.

**Understanding Workflow:**

- [Useful Definitions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_useful-definitions_index)
- [Workflow Engine FAQ](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow-engine-faq_index)
- [Workflow How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow-how-to-index_index)

## Default Available Workflows

The Nuxeo Platform offers two default workflows that showcase the possibilities of the Workflow.

- **The default serial workflow**, called "Serial document review", is an ordered workflow. This means that participants can review the document only when the previous participant in the list has approved the document. It can be used either to approve the document or simply to review it.
- **The default parallel workflow**, called "Parallel document review", is an unordered workflow that enables to change the document's state after a consultation step. This means that participants can give their opinion on the document without having to wait for a previous participant to approve it.

They are also available as an application template in Nuxeo Studio so as to enable you to see how they are configured. This application template is called **Default Nuxeo Platform Workflows Configuration**.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/workflow/Screenshot 2015-06-02 11.27.17.png" alt="image" width="600"> -->

It is possible to import this package from your Studio project: Go to **Configuration** > **External Templates** > **Default** **Nuxeo Platform Workflows Configuration** and click on **Import**.

See the pages [Serial Document Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_task_index) and [Parallel Document Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_task_index) for more details about showcased default workflows.

## Configuring a New Workflow

To create a new workflow, simply go to the workflow section of Studio, click **New** and choose a name.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/workflow/Screenshot 2015-06-02 12.04.21.png" alt="image" width="650"> -->

A workflow can be configured through four tabs:

- **Definition**: Where you select the name and label of the workflow.
- **Variables**: Where you can manage the Workflow variables that will be used through-out the different steps of the workflow, like comments, user inputs...
- **Availability**: Where you define the filter to enable or not the workflow.
- **Graph**: Where you define all the workflow steps and their transitions. This is the most important tab. After you create your workflow, it's normal you get validation error, pending the creation of the graph.

### Starting the Workflow

A workflow must start with a node for which the "start node" property is checked and have at least one end node with the "end node" property checked. To make it simpler, Studio provides a node template library (on the left), from which a Start node and an Stop node are available.

To start the workflow graph:

1. Click on the **Graph** tab.
2. Drag the Start node and drop it on the graph.

    <img src="https://www.lucidchart.com/publicSegments/view/54ede03e-bcb8-4715-a9f3-1f500a008a99/image.png" alt="image" width="250">

3. Repeat this operation for every node and transition that you need to create your own workflow. Click on one node to open the editor to edit its properties and add possible transitions. Each possible transition is represented as an endpoint on the node.

**Working with Workflow:**

- [Workflow Variables](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_variables-available-in-the-automation-context_index)
- [Instance Properties -](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow-instance-properties_index) [Workflow Node Properties](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow-node-properties_index)
- [Node General Tab in Studio Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_studio_node-general-tab_index)
- [Workflow Naming Conventions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow-naming-conventions_index)

**Workflow How-Tos**

- [HOWTO: Query Workflow Objects](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-query-workflow-objects_index)
- [HOWTO: Complete a Workflow Task Programmatically](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-complete-a-workflow-task-programmatically_index)
- [HOWTO: Set Up a Tasks Dashboard](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-set-up-a-tasks-dashboard_index)

**Advanced Features and Understanding**

- [Escalation Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_escalation-service_index)
- [Workflow Models Packaging](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow-models-packaging_index)
- [Runtime Instantiation & Execution Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_runtime-instantiation-and-execution-logic_index)

**Nuxeo Studio Community Cookbook**

- [Monitor Workflow Instances Status](https://github.com/nuxeo/nuxeo-studio-community-cookbook/blob/master/modules/nuxeo/workflow-status)
- [Bulk Workflow Reassignment](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/bulk-workflow-reassignment)
