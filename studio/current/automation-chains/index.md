---
"ft:title": "Automation Chains"
"ft:originId": "nuxeo_studio_automation-chains_index"
---
<!-- source: studio\automation-chains\index.html -->

!!! Tip
    **Watch the related courses on Hyland University:** [Implement Business Logic](https://university.hyland.com/courses/e4055)

    <img src="../images/7c0aebe9-3299-4784-becf-72725a332e68.png" alt="implement-business-logic.png" width="450">


## Concept

Concepts about Automation are introduced in the [developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-automation-concepts_index). You should read them before starting using this feature.

The Studio Automation Chain editor allows you to build the chains of operations and fill the necessary operation parameters.

!!! Tip
    **disabling a feature:** To disable a feature, click on the toggle button at the top-right of your screen.

    <img src="../images/toggle-branding.png" alt="image" width="150">


## Chain Editor

<img src="../images/7cee0f71-60f7-424b-8a41-40037bf9e6b0.png" alt="Automation Chain Edition" width="650">

### Principle

To edit a chain, you just need to select a category on the first column, then an operation on the second one, then drop the operation on the right, fill its parameters, and save. You can use the parameter helper on each parameter of the operations to find specific Automation EL expressions.

### Detailed Screen Review

- **Fetch > Context Document(s)**: This operation is always there when you create a chain. It is to remind the user that there is always a document in input of an automation chain, injected by the Automation service, whether it is the current UI document, or the document bound to the listener, or to the workflow. You can remove this operation from your chain, it won't change anything.

On each operation:

- ![image](../images/help-icon.png): Find here a first documentation of the operation: what are the expected input and output, and a small description of the operation's role. From there you can access the online help (see next).
- **See Online Help**: This link opens an online documentation page specific to the operation. You will most of the time find additional examples of how to use a specific operation.
- **Edit**: Switches the operation to edit mode for editing the values of your operation.
- ![image](../images/new_script.gif): Opens a popup with helpers for Automation EL syntax. See the page [Use of MVEL in Automation Chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_use-of-mvel-in-automation-chains_index).
- **Read**: Switches the operation to view mode.

## Chain Parameters

<img src="../images/NuxeoStudioChainParameters.png" alt="image" width="650">

On this screen you can add new parameters. This can be useful when you want to [write re-usable chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-write-reusable-automation-chains_index).

- **Add parameter:** Adds a placeholder for a new parameter, for which you need to specify the name (used for referencing it after that in the chain, using `ChainParameters['parameterName']`).
- **Type**: For now always set to string, this may change in the future.

## Switch Editor

<img src="../images/f22b5236-4fc0-45bd-adb8-1f2c71610bb0.png" alt="Automation Chains Parameters" width="650">

The Studio Automation Chain integrates a new editor called YAML editor which enables you to edit your chain in plain text. You can click on the button **Switch editor** to activate this feature. You can switch back to the visual editor whenever you want.

For more information on the Studio Automation Chains, see [all the operations available](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/listOperations).

**Related Documentation**

- [How to Create an Automation Chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-create-an-automation-chain_index)
- [How to Write Reusable Automation Chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-write-reusable-automation-chains_index)
- [How to Inherit a Metadata from a Parent Document](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-inherit-metadata-from-a-parent-document_index)
- [Debugging Automation Chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_debugging-automation-chains_index)
- [Calling Automation from Java](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_calling-automation-from-java_index)
