---
"ft:title": "Automated Renaming"
"ft:originId": "nuxeo_studio_automated-renaming_index"
---
<!-- source: studio\automated-renaming\index.html -->

As you work on your Studio project, you may need to rename elements, that may be referenced by other features. A typical example would be if you rename an automation chain. This chain can be used by user action, such as a button, or another chain.

<img src="../images/7f3c3d69-1c84-4dcb-91a1-62da87fd888f.png" alt="Rename Modeler" width="650">

In order to prevent inconsistencies and broken features, Nuxeo Studio automatically checks your project to find all the references to the element and change the reference with the new name. A confirmation window indicates the result of the renaming on the whole project.

<img src="../images/753ef0cc-1ec6-452f-816c-382fb03acd7e.png" alt="Rename Confirmation Modeler" width="350">

For instance, in the case of a renamed automation chain, Nuxeo Studio will automatically update the chain name in the "Select an existing operation" drop down list of the User action that uses the chain.

However there are some cases where the renaming is not done by the system, for instance when the renamed chain is used in a function. In that case, you are displayed a message indicating where the chain name was found but not updated. Copy the log displayed in order to be able to check the places where the chain name was not automatically updated.

<img src="../images/c33e2d17-87e7-4fcb-bac5-a20460b1f93d.png" alt="Rename Inconsistencies" width="350">
