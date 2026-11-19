---
"ft:title": "HOWTO: Create a Bulk Action Using Nuxeo Studio"
"ft:originId": "nuxeo_nxdoc_2023_how-to-create-bulk-actions-studio_index"
---
<!-- source: nxdoc\2023\how-to-create-bulk-actions-studio\index.html -->

In this tutorial you will learn how to insert a button that can execute logic on a large set of documents.

## Requirements

!!! Tip
    This capability is available since LTS 2021 with Web UI 3.0.6.


- Activate the `Select All and Bulk Actions` feature by adding the `nuxeo.selection.selectAllEnabled=true` property in your [nuxeo.conf](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuration-parameters-index-nuxeoconf_index) file.
- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index) created in Studio Modeler.
- Make sure that the [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index) addon is installed on your instance.

## Create Your Logic

!!! Tip
    Jump between any Studio feature or menu in a snap by typing its name. This action can be triggered by clicking the **Jump To** option on the bottom left of your Studio project, or using the Ctrl + K / ⌘ + K shortcut.


On Studio Modeler:

1. Go on **Configuration** > **Automation** and then on **Automation Scripting**,
2. Click on the **New** button,
3. Give your automation script an ID, e.g. `bulkValidation`,
4. Set the input type to **documents**,
5. Click on the **Next** button,
6. The automation scripting editor is displayed. Replace the existing code with the one below:

        function run(input, params) {

        var transition, allowedTransitions, iDoc;

        // Transition name we want to follow  
        // Could be moved to a parameter to make the script more flexible
        transition = "approve";

        // We're getting a list of documents in the input variable, so we need to loop over them
        for(iDoc = 0; iDoc < input.length; iDoc++) {
           allowedTransitions = input[iDoc].doc.getAllowedStateTransitions();
         // This is a Java Collection<String>
         if(allowedTransitions.contains(transition)) {
           input[iDoc] = Document.FollowLifecycleTransition(input[iDoc], {'value': transition});
         }
         else {
           Console.warn(input[iDoc].title + " cannot follow the transition <" + transition + "> from state <" + input.lifeCycle + ">");
         }
        }

        return;
        }

7. Click on **Save**.

This script will change the state of the selected documents to `approved` for the ones that are allowed to.

## Bind the Logic to a Button

Now that your logic is ready, you will need to bind it to a button.

1. Go to Studio Designer. You will start in the **UI** tab.
2. Open the **Buttons** menu, hover over the **Create** button and select **Button**.
3. Fill in the form as below:

    1. Name: `bulkValidationButton`
    2. Slot: `Results Selection Actions`
    3. Order: `1`
    4. Icon: select an icon or upload your own
    5. Label: `Validate Selection of Documents`
    6. Operation: `javascript.bulkValidation`
    7. Input: `selection`
    8. Event: `refresh`

4. Save your changes and deploy your project.

## Testing the Result

From any [Folderish](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_available-facets_index) document (e.g. a `Folder`, a `Workspace`) or in the results of a search, select one or several documents you want to validate. Click on your brand new button in the toolbar on top of the screen to execute the logic. When finished, the listing is updated to reflect the result.

## Executing Multiple Bulk Actions

In the example above, we used the [refresh event](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-use-events_index). Its particularity is that Web UI will request an update to the server once the logic is processed. As a result, the listing is updated and the current selection is lost.

In some cases, you may want the selection to be kept so that a user can execute multiple actions on the same selection. To do that, replace the `refresh` event used above with the `refresh-display` event. This one will keep the selection after the logic is executed, but comes with the downside that the results listing will not be updated: as such it's best to use it with actions that won't have an impact with what is currently displayed on screen to the user.

More information about Web UI events can be found in the [How to Use Web UI Internal Events](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-use-events_index) page.
