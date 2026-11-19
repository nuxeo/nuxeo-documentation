---
"ft:title": "HOWTO: Customize Workflow Tasks"
"ft:originId": "nuxeo_nxdoc_2023_web-ui-workflow-tasks_index"
---
<!-- source: nxdoc\2023\web-ui-workflow-tasks\index.html -->

Learn how to create a custom workflow tasks layout in Studio Designer. We'll be using a custom validation workflow template linked to the Contract document type.

!!! Tip
    **Hyland University:** Watch the related courses on Hyland University:<br> [Course on Document type layouts](https://university.hyland.com/courses/e4040).

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/university/university-doc-layout.png" alt="image" width="450"> -->


## Prerequisites

- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index) created in Studio Modeler.
- Make sure that the [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index) addon is installed on your instance.

## Create a Workflow Template

First, we need to create a new workflow template in Studio Modeler. This workflow will be applied to the Contract document type.

1. Go to **Workflow** > **Process Definitions** and click on **New**.

    <img src="../images/4d5272f1-a220-4af3-ae76-7bd3d916f446.png" alt="create-wf-studio.png" width="450">

2. On the **Activation** tab, next to the field **Current document has one of the types**, select the Contract local type and move it from left to right.<br> Now we will add a custom workflow variable called **Type** to specify which type of contract you are validating.
3. On the **Variables** tab, add a field `type` as a string.
4. On the **Graph** tab, select an **Accept/Reject** user task and drag and drop it on the graph.
5. Click on the **Edit** button next to the task.
6. Fill in the **General** tab as shown below:

    <img src="../images/905350af-8553-4096-9661-e282f87ece4d.png" alt="general-tab-custom-wf.png" width="450">

7. On the **Variables** tab, activate the `type` custom variable by moving it to the right box.
8. Save your changes. You should end up with a graph like this:

    <img src="../images/dff4bfee-121d-46c1-a4ea-ed2bed5e7f75.png" alt="graph-custom-wf.png" width="450">


We will finish our Studio Modeler configuration by creating a vocabulary for the `type` variable, to be able to select the type from a drop down list during the workflow process. The vocabulary will be composed of three different types of employment contract.

1. Go to **Vocabularies** and click on **New**

    <img src="../images/24a390bd-bcaf-4556-b604-3f8229281d05.png" alt="create-voc-studio.png" width="450">

2. Fill in the rows like this:

    <img src="../images/a60d0e4e-58d7-44ed-8101-2cf5ca40b4df.png" alt="voc-created-studio.png" width="450">

3. Save your modifications.

## Create a Task layout

We can now configure our layout on Studio Designer.

1. In **UI**, go to the **Layouts** > **Workflows** menu and click on *Contract Validation task* and then on **CONFIGURE**. The workflow layout works as the document type layout, you can browse the element catalog and switch editors between code and visual.
2. You can start by reordering the properties on the visual editor to end up with something like this:

    <img src="../images/b24e91cb-f932-4164-89c1-8d42334d42b5.png" alt="workflow-process-VD.png" width="350">

3. Switch to editor from visual to code and change the line corresponding to the type field to turn it into a `nuxeo-directory-suggestion` to link the type property to the associated directory:

        <nuxeo-directory-suggestion role="widget" label="Type"
         placeholder="Select the contract type..."
         value="{{task.variables.type}}"
         directory-name="type"
         min-chars="0">
        </nuxeo-directory-suggestion>

4. Save your changes.

You can now [deploy your project](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index) on your instance and see what it looks like!

<img src="../images/e3f3a367-21f8-4b70-b306-552ae590220f.png" alt="contract-validation-process-web-ui.png" width="350">

<img src="../images/3b855158-01e3-499c-b8b6-f3f4b27a4410.png" alt="validation-task-process.png" width="350">

<img src="../images/66f1206c-8515-4487-89a1-da37c1dcfd4f.png" alt="type-field-web-ui.png" width="350">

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
