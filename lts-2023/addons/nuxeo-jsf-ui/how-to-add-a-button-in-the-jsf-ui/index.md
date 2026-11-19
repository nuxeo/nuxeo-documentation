---
"ft:title": "HOWTO: Add a Button - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-add-a-button-in-the-jsf-ui_index"
---
<!-- source: nxdoc\2023\how-to-add-a-button-in-the-jsf-ui\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


Users actions are UI elements that the user will use to do an action in the application. It can be a link, an icon, a button. There are different categories of actions, that determine where they are displayed and under which form (button, icon, etc.). Clicking a user action will then trigger an automation chain.

## Adding a Button in the JSF UI

Let's add a new button to approve a document. This button should be displayed with the other icons in the top right corner of a document view. This is the user action category Contextual tools (see the page [Actions Display](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_actions-display_index) for all categories). When the clicks that icon, the document should change lifecycle state to Approved and its version should be incremented and its description updated with "Hello World".

**To add a new button in the Nuxeo Platform JSF UI:**

1. In Nuxeo Studio, click on **Automation** > **User Actions**.
2. Click on **New** and fill in the creation pop-up:

    - Feature ID: custom_validation_action
    - Label: Custom Validation
    - Category: Contextual ToolsThe user action is created. You now need to indicate when it should be available and link it to an automation chain.

3. Edit the action properties:

    - Current user has one of the permissions: Edit
    - Current document has life cycle: project

4. In the Action execution section, click on the **Create** button to create a new automation chain.

    !!! Tip
        If you are not already familiar with User Actions and Automation Chains, you might want to take a look at the [How to Create an Automation Chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-create-an-automation-chain_index) how-to first.


5. Name the automation chain `custom_validation_chain`.
6. Build the following chain and save.

        - Context.FetchDocument
        - Document.SetProperty:
            xpath: "dc:description"
            save: "true"
            value: Hello World
        - Document.CreateVersion:
            increment: Major
            saveDocument: "true"
        - Document.SetLifeCycle:
            value: approve
        - Seam.Refresh

7. [Deploy your changes](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index) on your Nuxeo Platform. Here is the action on a Project document.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-a-button-in-the-jsf-ui/custom-validation-action.png" alt="image" width="600"> -->

    And this is the same document after clicking the action.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-a-button-in-the-jsf-ui/custom_validation_result.png" alt="image" width="600"> -->


## Adding a Button on the Edit Form

Adding a new button on the Edit form of a document takes the same configuration steps in Nuxeo Studio as in the previous section. The mandatory and specific elements to this use case are described below.

- On the user action side, you must select the category Document Edition Form.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-a-button-in-the-jsf-ui/studio_user_action_categories.png" alt="image" width="400"> -->

- Your chain must hold the following two mandatory operations:

        - Seam.GetChangeableDocument
        - Seam.SaveDocumentInUI


This is what you get after deploying your Studio configuration:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-a-button-in-the-jsf-ui/studio_custom_edit_action.png" alt="image" width="600"> -->

## Adding a Button on the Creation Form

You can also add buttons on the creation form. After you created the user action, create the automation chains and use the operation **UI** > **Create Document in UI**.

If you want to filter the button you are adding to the form only for a specific document type, you can use an advanced filtering condition on the user action:

```
#{navigationContext.getChangeableDocument().getType().equals("myDocumentType")}
```

## Removing the Default Create or Edit Button

You can [contribute an XML extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index) to remove the default button:

```
<extension point="actions" target="org.nuxeo.ecm.platform.actions.ActionService">
  <action id="CREATE_DOCUMENT">
    <filter-id>is_not_creating_for_type_T</filter-id>
  </action>
</extension>

<extension point="filters" target="org.nuxeo.ecm.platform.actions.ActionService">
  <filter id="is_not_creating_for_type_T">
    <rule grant="false">
      <condition>#{navigationContext.getChangeableDocument().getType().equals("T")}</condition>
    </rule>
  </filter>
</extension>
```

**Popular How-Tos**

- [How to Hide a Tab, a Link or a Button for a Group or a User](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-hide-a-tab-a-link-or-a-button-for-a-group-or-a-user_index)
- [How to Make the New Button Appear on a Custom Folderish Document](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-make-the-new-button-appear-on-a-custom-folderish-document_index)
- [How to Add a New Action Category on a Document Tab](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-a-new-action-category-on-a-document-tab_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Standard Action Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_standard-action-types_index)
- [How to Create an Automation Chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-create-an-automation-chain_index)
- [User Actions in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions_index)
- [User actions categories](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions-categories_index)
