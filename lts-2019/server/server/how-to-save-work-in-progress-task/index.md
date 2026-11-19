---
"ft:title": "HOWTO: Add a \"Save Work in Progress\" Option on a Task"
"ft:originId": "nuxeo_nxdoc_1010_how-to-save-work-in-progress-task_index"
---
<!-- source: nxdoc\1010\how-to-save-work-in-progress-task\index.html -->

While dealing with a workflow task, you may be interrupted, but you don't want to lose the review that you started. This how-to will teach you how to implement an option so that work in progress can be saved, giving more flexibility to users to complete it at their own pace.

## Prerequisites

Start by [creating a group](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_1010_administration_index) of users named `reviewers`; they will be in charge of reviewing the task.

## Create a Workflow

1. Go to **Workflow** > **Process Definitions** and click on **New**. Name it `importantReview` and click on **Ok**.
2. On the Variables tab, Add a new variable `reviewComment`. Click on **Edit** next to this new variable and click on "Required".

    <img src="../images/7c25a698-a9c1-4649-99f5-dffb7e5be429.png" alt="reviewComment-required.png" width="350">

3. On the Graph tab, select an Accept/Reject user task and drag and drop it on the graph.
4. Click on the **Edit** button next to the task. Fill in the General tab as shown below:

    <img src="../images/36f77e9a-97cf-44c1-aac3-ad4a17338280.png" alt="general-tab-node.png" width="350">

5. On the Variables tab, activate the `reviewComment` variable by moving it to the right box.

    <img src="../images/33abe3dc-dd24-4236-b405-4830b0287137.png" alt="variables-tab-node.png" width="350">

6. On the Task Buttons tab, add a task button:

    - id: `saveprogress`<br>
    - Label: save progress<br>
    - Uncheck the box **Validate Form** of this new button.

        <img src="../images/9fa0bc42-94fe-45c0-b32a-78a49b773be3.png" alt="validate-form-node.png" width="350">

7. Go to Transitions tab, to make sure that the 3 transitions are automatically created.
8. Click on **Save** on the popup.
9. On the graph, link the `saveProgress` transition back to the beginning of the Document Review task as you want to go back to it when you click on the Save Work in Progress button. You should end up with a graph like this:

    <img src="../images/916681fc-7e17-44c6-9302-908d57514bc9.png" alt="graph-document-review-done.png" width="350">


You can now click on **Configure layouts in Designer** at the top-right of your screen to go directly to the Designer side.

## Configure the Task Layout

1. Once you are on the Document Review layout, keep only the `Review Comment` property and delete the others by clicking on the trash icon next to each of them.

    <img src="../images/0eae005e-b513-467e-8318-24926377cc45.png" alt="document-review-layout-config.png" width="350">

2. Users may want to replace the text input (1 line max) with a textarea, made for larger text. It's just about changing the `<nuxeo-input>` element to `<nuxeo-textarea>` in the layout configuration after clicking on **switch to code** at the bottom of the editor screen. <br> It should look like this:

    <img src="../images/1b647c3c-74ae-4246-8cc0-95ff877168f7.png" alt="textarea-reviewComment-designer.png" width="350">

3. That's it! Save your changes and deploy your configuration.

<img src="../images/f5682958-8429-4530-950f-6228db7525ed.png" alt="task-save-progess-done.png" width="350">

!!! Tip
    When saving work in progress, it triggers again the output chain, input chain and the task assigned email.


**Related How-Tos**

- [HOWTO: Modify a Workflow Variable outside of Workflow Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-modify-a-workflow-variable-outside-of-workflow-context_index)
- [HOWTO: Set a Default Value on a Date Field of a Task Form](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-set-a-default-value-on-a-date-field-of-a-task-form_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-index_index)

**Related Documentation**

- [Workflow in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index)
- [Variables Available in the Automation Context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_variables-available-in-the-automation-context_index)
- [Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_workflow_index)
