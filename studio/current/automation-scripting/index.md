---
"ft:title": "Automation Scripting"
"ft:originId": "nuxeo_studio_automation-scripting_index"
---
<!-- source: studio\automation-scripting\index.html -->

Automation Scripting is a Nuxeo module which provides ability to create and contribute Automation chain/operation in JavaScript.

!!! Tip
    **Watch the related courses on Hyland University:** [Implement Business Logic](https://university.hyland.com/courses/e4055)

    <img src="../images/7c0aebe9-3299-4784-becf-72725a332e68.png" alt="implement-business-logic.png" width="450">


!!! Note
    Automation scripting is still in Beta state: It is subject to frequent improvements or user experience changes that may require you to update your script when going out of the Beta state. One of the improvements that will come in the future is a validation of your script. Currently, Nuxeo Studio does not check whether your script can be correctly interpreted by Nuxeo Platform once it is deployed. Don't forget to wrap your code within the `run` function.


## Scripting Editor

<img src="../images/Screenshot2015-05-2518.08.45.png" alt="image" width="600">

The Scripting Editor tab enables you to add JavaScript code using auto-completion.

- **Autocompletion**: For instance, start typing `Create` and select the operation `Collection.Create`.<br> ![image](../images/automation_scripting_autocompletion1.png)

    The operation function is added to the script.

    <img src="../images/Screenshot2015-05-2518.10.51.png" alt="image" width="500">

- **Disable Helper Comment**: The description of the operation is displayed as comments by default. Check the box Disable Helper Comments to stop adding descriptions with operations.

    <img src="../images/automation_scripting_disable_helpers.png" alt="image" width="350">

- **Input and Output types**: in order to use Automation scripting into Automation Chains, input and output types of the script can be defined. For Automation Chains scripting injection, please find custom scripts into **Scripting** category as follow:

    <img src="../images/Screenshot2015-05-2518.12.19.png" alt="image" width="500">

    <img src="../images/Screenshot2015-05-2518.16.50.png" alt="image" width="500">

- **Javascript editor validator**: to help you debugging and writing JavaScript code, **Studio** Automation scripting editor displays potential code issues:

    <img src="../images/Screenshot2015-05-2518.19.09.png" alt="image" width="500">

- **Platform functions**: Platform function helpers are now available in Automation scripting and can be found under 'Fn' object:

    <img src="../images/Screenshot2015-05-2520.36.53.png" alt="image" width="300">


## Parameters

The **Parameters** tab to add custom parameters accessible through the `params` field.

<img src="../images/automation_scripting_parameters_tab.png" alt="image" width="600">

**Related Documentation**

- [Automation in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation_index)
- [Content Automation Concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-automation-concepts_index)
- [Automation Scripting developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_automation-scripting_index)

**Nuxeo Studio Community Cookbook**

- [Automation Script Utilities](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/automation-script-utils)
- [Actions on Versioned Documents](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/actions-versioned-documents)
