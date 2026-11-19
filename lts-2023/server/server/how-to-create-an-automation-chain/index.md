---
"ft:title": "HOWTO: Create an Automation Chain"
"ft:originId": "nuxeo_nxdoc_2023_how-to-create-an-automation-chain_index"
---
<!-- source: nxdoc\2023\how-to-create-an-automation-chain\index.html -->

This guide explains how to create and configure an automation chain using Nuxeo Studio.

This is done in two steps:

1. Create the chain.
2. Bind it to a button, an [action](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions_index), or an [event handler](https://docs.hyland.com/access?ft:originId=nuxeo_studio_event-handlers_index).

## Create an Automation Chain

**To create an automation chain:**

1. In the left menu, click on **Automation** and then on **Automation Chains**.
2. Click on the **New** button.
3. Give your automation chain an ID and click on the **Next** button.

    <img src="../images/5553a6aa-ac63-4da1-8c1d-d44f49281f38.png" alt="NXS-automation-create.png" width="350">

    The automation chain editor is displayed.<br><br>The **Fetch > Context Document(s)** is automatically added as the first operation of the chain.

4. If needed, remove the **Fetch > Context Document(s)** and replace it with another Fetch operation. The Fetch operation feeds the chain with some document input, whether it is one document or a list of documents. There are various ways to fetch:

    - **Context document** will bring either the UI Current document, or the document attached to the event (depending on what you bound your operation chain, see later).
    - **Fetch Query** will bring back the result of the query as a document list.
    - **Get Document** fetches a document by its path.

5. Start to drag and drop operations in the flow, respecting their input and output types. Leverage context and scripting capabilities to capture and reuse information all along the flow.

    <img src="../images/e6da24c4-83da-4127-a93e-a93016bf89c9.png" alt="validateDocument-chain-studio.png" width="650">

    !!! Tip
        Click on the **Switch editor** button to write your chain in YAML or paste a chain copied from a how-to for instance.


6. Save your chain. You now need to bind your automation chain by creating a new action or a new event handler.

## Automation Chain Binding

Binding the automation chain to a button, an action or an event handler is done in the Buttons menu in Studio Designer.

### To an Action

**To bind the chain to a button/action:**

1. In Designer, go to **Actions** menu and hover over the `+` button and select **Operation**
2. On the creation form, on the Element Binding section:

    - Give your action a name, a slot type (the schema on the right will help you check where your action will be displayed), choose an icon, a label.

        <img src="../images/fa7ccf1f-470b-44fb-913a-cc6c649bec00.png" alt="NXS-action-edition-1.png" width="400">

    - On the **Operation** field select the automation chain to which you want the action to be bound.

        <img src="../images/554dd8db-3236-4cb2-9edb-ba35fd216c38.png" alt="NXS-action-edition-form-2.png" width="400">

    - On the **Activation filter** give the necessary filtering information, to target your action to the right context.

3. Click on **Save**.

### To an Event Handler

**To bind the chain to an event handler:**

1. On Studio Modeler side, go to **Automation** > **Event Handlers** and click on the **New**.<br> Give your Event Handler a name and click on **Ok**.

    <img src="../images/5b656cec-2655-4bd3-a537-952aa7b7e7f3.png" alt="NXS-event-handler-creation.png" width="350">

2. Choose to which events the event handler should be bound (documentCreated, documentUpdated...) and indicate whether the chain should be run synchronously or asynchronously.

    <img src="../images/e4b325ef-0605-401e-b1e9-459b289c7cc7.png" alt="NXS-event-handler-edition-form-1.png" width="350">

3. In the **Event handler Activation** section, fill in the filtering information, to target your event handler to the right context.

    <img src="../images/57d0e110-a85a-4b5c-81df-adb77c8b3fc8.png" alt="NXS-event-handler-edition-form-2.png" width="350">

4. Choose the automation chain to which you want the event handler to be bound.

    <img src="../images/3d2006cb-1b3e-4a0f-98f1-f1d8c476c09d.png" alt="NXS-event-handler-edition-form-3.png" width="350">

5. Click on the **Save** button.

**Popular How-Tos**

- [HOWTO: Export Data Using Document Template and Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-export-data-using-document-template-and-automation_index)
- [HOWTO: Fetch a Document by Its ID or Path](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-fetch-a-document-by-its-id-or-path_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Automation screen in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation_index)
- [Content Automation Concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-automation-concepts_index)
- [Event Handlers screens in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_event-handlers_index)
- [User Actions screens in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions_index)
