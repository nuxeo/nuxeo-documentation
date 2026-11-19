---
"ft:title": "Node Task Buttons Tab"
"ft:originId": "nuxeo_studio_node-resolution-actions_index"
---
<!-- source: studio\node-resolution-actions\index.html -->

<img src="../images/4cac2311-c4be-4a1a-98c4-344c01eb609d.png" alt="Node Task Buttons Tab" width="500">

On this tab, you define which buttons will be displayed on the form.

Buttons can be added easily. You need to specify:

- **Id**: This value is important as it will be stored in `NodeVariables"button"` and can be used for instance to express conditions for knowing which transition the workflow engine should use.
- **Label**: The label of the button, supports [i18n](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-upload-labels-translations-in-nuxeo-studio-i18n_index).
- **Filter**: A filter to hide or display the button on some conditions. Works only starting from 5.7.1. In future release of Studio, there will be the usual screen to express a filter.
- **Generate the condition for transition**: This column, checked by default when you add a line, is a helper so that a transition corresponding to the button is automatically declared, with the correct condition, like: `NodeVariables"button"=='Reject'`. See the [Transitions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_node-transitions-tab_index) page for more information.
