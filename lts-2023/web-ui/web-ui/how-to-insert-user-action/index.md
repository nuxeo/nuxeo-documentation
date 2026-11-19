---
"ft:title": "HOWTO: Insert a Button"
"ft:originId": "nuxeo_nxdoc_2023_how-to-insert-user-action_index"
---
<!-- source: nxdoc\2023\how-to-insert-user-action\index.html -->

In this tutorial you will learn how to insert a user action on your instance using Studio Designer, to easily validate documents.

!!! Tip
    **Hyland University:** Watch the related courses on Hyland University:<br> [Video on a simple Nuxeo Project Creation](https://university.hyland.com/courses/e4114)

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/university/university-quickstart-studio-project.png" alt="image" width="450"> -->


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

    <img src="../images/3dd4b28e-363b-4d23-b2aa-e5b5387f22e6.png" alt="NXS-automation-create.png" width="350">

    The automation chain editor is displayed. The **Fetch** > **Context Document(s)** is automatically added as the first operation of the chain.

4. Drag and drop the operation **Document** > **Follow Life Cycle Transition** and set the transition as `approve`.
5. Click on **Save**.

    You should end up with something like this:

    <img src="../images/e6da24c4-83da-4127-a93e-a93016bf89c9.png" alt="validateDocument-chain-studio.png" width="650">


## Bind the Action to an Element

Now that your automation chain is ready, you will need to bind it to an action.

1. On Studio Designer, go to the **UI** tab.
2. In **Buttons**, hover over the **Create** button and select **Button**.
3. Fill in the creation form as shown below:

    <img src="../images/cc7f7edd-02cb-44b0-9985-823ee0259a54.png" alt="validate-action-button-VD-identity.png" width="500">

    <img src="../images/3abb7e91-80ed-46e6-8f1a-c8184cc808ba.png" alt="validate-action-button-VD.png" width="500">

4. Fill in the **Filters** section as shown below:

    <img src="../images/f86b019d-a9dc-4715-86cd-71059b78079e.png" alt="filters-action-VD.png" width="500">

    Only the users who have Manage Everything permission will see the button.

5. Save your changes and deploy your project.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-insert-user-action/drop-down-menu-validate.png" alt="image" width="200"> -->

On a Contract document type that you want to validate (change status from Project to Approved), click on your brand new **Validate** button in the action toolbar and refresh your page. Your contract is approved! The button disappeared as the status has changed.
