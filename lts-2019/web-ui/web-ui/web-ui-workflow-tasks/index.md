---
"ft:title": "HOWTO: Customize Workflow Tasks"
"ft:originId": "nuxeo_nxdoc_1010_web-ui-workflow-tasks_index"
---
<!-- source: nxdoc\1010\web-ui-workflow-tasks\index.html -->

In this tutorial you will learn how to create a custom workflow tasks layout in Studio Designer. We'll be using a custom validation workflow template linked to the Contract document type.

!!! Tip
    **Hyland University:**

    Watch the related courses on Hyland University

    - [Course on Document type layouts](https://university.hyland.com/courses/e4040).

        <img src="../images/university-doc-layout.png" alt="image" width="450">



## Prerequisites

- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index) created in Studio Modeler.
- Make sure that the [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index) addon is installed on your instance.

## Create a Workflow Template

First, we need to create a new workflow template in Studio Modeler. This workflow will be applied to the Contract document type.

!!! Tip
    Jump between any Studio feature or menu in a snap by typing its name. This action can be triggered by clicking the **Jump To** option on the bottom left of your Studio project, or using the Ctrl + K / ⌘ + K shortcut.


1. Go to **Workflow** > **Process Definitions** and click on **New**.

    <img src="../images/create-wf-studio.png" alt="image" width="350">

2. On the **Activation** tab, next to the field **Current document has one of the types**, select the Contract local type and move it from left to right. Now we will add a custom workflow variable called **Type** to specify which type of contract you are validating.
3. On the **Variables** tab, add a field `type` as a string.
4. On the **Graph** tab, select an **Accept/Reject** user tasks and drag and drop it on the graph.
5. Click on the **Edit** button next to the task.
6. Fill in the **General** tab as shown below:

    <img src="../images/general-tab-custom-wf.png" alt="image" width="350">

7. On the **Variables** tab, activate the custom variable by moving it to the right box.
8. Save your changes. You should end up with a graph like this:

    <img src="../images/graph-custom-wf.png" alt="image" width="350">


We will finish our Studio Modeler configuration by creating a vocabulary for the Type variable, to be able to select the type from a drop down list during the workflow process. The vocabulary will be composed of three different types of employment contract.

1. Go to **Vocabularies** and click on **New**

    <img src="../images/create-voc-studio.png" alt="image" width="350">

2. Fill in the rows like this:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Id</th>
<th>Label</th>
</tr>
</thead>
<tbody>
<tr>
<td>full-time-part-time</td>
<td>Full-time and part-time</td>
</tr>
<tr>
<td>fixed-terms</td>
<td>Fixed-term</td>
</tr>
<tr>
<td>freelance-consultant-contractor</td>
<td>Freelancers, consultants, contractors</td>
</tr>
</tbody>
</table>

1. Save your modifications.

## Create a Task layout

We can now configure our layout on Studio Designer.

1. In **UI**, go to the **Layouts** > **Workflows** menu and click on *Contract Validation task* and then on **CONFIGURE**. The workflow layout works as the document type layout, you can browse the element catalog and switch editors between code and visual.
2. You can start by reorder the properties on the visual editor to end up with something like this:

    <img src="../images/workflow-process-VD.png" alt="image" width="350">

3. Switch to editor from visual to code and change the line corresponding to the type field to turn it into a `nuxeo-directory-suggestion` to link the type property to the associated directory:

        <nuxeo-directory-suggestion role="widget" label="Type"
         placeholder="Select the contract type..."
         value="{{task.variables.type}}"
         directory-name="type"
         min-chars="0">
        </nuxeo-directory-suggestion>

4. Save your changes.

You can now [deploy your project](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index) on your instance and see what it looks like!

<img src="../images/contract-validation-process-web-ui.png" alt="image" width="350">

<img src="../images/validation-task-process.png" alt="image" width="350">

<img src="../images/type-field-web-ui.png" alt="image" width="350">

For more information about tasks on Web UI, read the [related documentation](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_task_index).

## Technical Overview

### Workflow Tasks

Each workflow task has its own form defined by a dedicated element. This form is excluded from the [vulcanization process](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-deployment_index) and is therefore dynamically loaded.

In the `$NUXEO_SERVER/nxserver/nuxeo.war/ui/` directory, you can see:

```
└── workflow
    ├── nuxeo-document-task.html
    ├── nuxeo-document-task-review-result.html
    ├── paralleldocumentreview
    │   ├── nuxeo-task2169-layout.html
    │   ├── nuxeo-task2556-layout.html
    │   └── nuxeo-task328d-layout.html
    └── serialdocumentreview
        ├── nuxeo-task38e-layout.html
        ├── nuxeo-task542-layout.html
        └── nuxeo-task6d8-layout.html
```

By convention, a `$NUXEO_SERVER/nxserver/nuxeo.war/ui/workflow/{worfklowName}/nuxeo-{taskId}-layout.html` file defines the form layout of the task with task ID `{taskId}` for the workflow `{worfklowName}`.
