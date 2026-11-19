---
"ft:title": "HOWTO: Insert a User Action"
"ft:originId": "nuxeo_nxdoc_1010_how-to-insert-user-action_index"
---
<!-- source: nxdoc\1010\how-to-insert-user-action\index.html -->

In this tutorial you will learn how to insert a user action on your instance using Studio Designer, to easily validate documents.

!!! Tip
    **Hyland University:**

    Watch the related courses on Hyland University

    - [Video on a simple Nuxeo Project Creation](https://university.hyland.com/courses/e4114)

        <img src="../images/university-quickstart-studio-project.png" alt="image" width="450">



## Requirements

- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index) created in Studio Modeler.
- Make sure that the [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index) addon is installed on your instance.

## Create an Automation Chain

!!! Tip
    Jump between any Studio feature or menu in a snap by typing its name. This action can be triggered by clicking the **Jump To** option on the bottom left of your Studio project, or using the Ctrl + K / ⌘ + K shortcut.


On Studio Modeler:

1. Go on **Configuration** > **Automation** and then on **Automation Chains**.
2. Click on the **New** button.
3. Give your automation chain an ID `validateDocument` and click on the **Next** button.

    <img src="../images/NXS-automation-create.png" alt="image" width="350">

    The automation chain editor is displayed. The **Fetch** > **Context Document(s)** is automatically added as the first operation of the chain.

4. Drag and drop the operation **Document** > **Follow Life Cycle Transition** and set the transition as `approve`.
5. Click on **Save**.

    You should end up with something like this:

    <img src="../images/validateDocument-chain-studio.png" alt="image" width="650">


## Bind the Action to an Element

Now that your automation chain is ready, you will need to bind it to an action.

On Studio Designer, go on the **UI** tab:

1. In **Actions**, hover over the **Create** button and select the **Operation** button.
2. Fill in the creation form as shown below:

    <img src="../images/validate-action-button-VD.png" alt="image" width="650">

3. Fill in the **Filters** section as shown below:

    <img src="../images/filters-action-VD.png" alt="image" width="650">

    Only the users who have Manage Everything permission will see the button.

4. Save your changes and deploy your project.

<img src="../images/drop-down-menu-validate.png" alt="image" width="200">

On a Contract document type that you want to validate (change status from Project to Approved), click on your brand new **Validate** button in the action toolbar and refresh your page. Your contract is approved! The button disappeared as the status has changed.
