---
"ft:title": "Node Variables Tab"
"ft:originId": "nuxeo_studio_node-variables-tab_index"
---
<!-- source: studio\node-variables-tab\index.html -->

<img src="../images/689f5fc8-e2c3-4226-b34e-47c8e19849fc.png" alt="Node Variables Tab" width="500">

**Workflow variables**: you can select the workflow variables that you will need on this node.

**Node variables** are useful for instance for capturing data from the user through the node form, and then do something with that data in the output automation chain. You can edit those variables the same way you would edit a schema.

- **Name** and **Prefix**: You don't have to modify this.
- **Add variable**: Adds a new row on the variables table.
- **Delete variable**: Deletes selected variable. You can select only one variable at a time.
- Table columns:

    - **Name**: Used to reference the variables later.
    - **Type**: The type of the value that is going to be stored. This type has an impact on the available widgets in the forms.
    - **Edit**: Press this button to decide which [field constraints](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_field-constraints-and-validation_index) to set for this variable.
    - **Multi-Valued**: Check the box if we need to store multiple values of the same type on this field.
    - **Default**: The default value of the variable.
