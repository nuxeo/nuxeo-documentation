---
"ft:title": "User Actions (JSF UI Only)"
"ft:originId": "nuxeo_studio_user-actions_index"
---
<!-- source: studio\user-actions\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


## Concept

User actions are meant to execute a predefined action or list of actions (namely an operation chain) when clicking on a link or button. You can read more about them in the [developers section](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_actions-links-buttons-icons-tabs-and-more_index).

!!! Tip
    **Watch the related courses on Hyland University:** [Video on User Actions](https://university.hyland.com/catalog)

    <img src="../images/university-automation.png" alt="image" width="450">


## Creating a User Action

<img src="../images/63dafd04-6180-4646-a4a7-9b411259a347.png" alt="Create User Action form" width="300">

- **`Feature ID`**: the unique id of the user action.
- **`Label`**: the name that will be displayed on screen.
- **`Category`**: defines where the action will be placed on screen. Note that certain categories only appear in specific screens; for instance the "Document creation form" category will only be visible on document creation.

## Editing a User Action

### Action Definition

<img src="../images/3cb99f9d-2a86-4be7-945c-04c66d5f2824.png" alt="User Action Definition" width="300">

- **`Order`**: set a higher value to move the action further to the right. Default actions order starts at 10.
- **`Immediate`**: checking this box will cause the action to be executed without prior validation. It is usually preferable to leave it unchecked.

### Action Activation

<img src="../images/9b1b276f-0828-417f-9ddc-6ffe417597ce.png" alt="Action Enablement" width="350">

See the [Filtering Options Reference Page](https://docs.hyland.com/access?ft:originId=nuxeo_studio_filtering-options-reference-page_index).

### Action Execution

- **`Select an existing operation`**: the selected automation chain will be executed when the user clicks on the action defined in the User Action definition section. The "Edit" button can be used in order to edit an existing automation chain, and the "Create" button to create a new automation chain that will be associated to this user action.

**Related pages in Studio documentation**

- [User actions categories](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions-categories_index)

**Related pages**

- [Actions Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_actions-overview_index)
- [Action How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_action-how-to-index_index)
