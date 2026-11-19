---
"ft:title": "HOWTO: Create Elements with Layout Blocks"
"ft:originId": "nuxeo_nxdoc_1010_how-to-create-and-reuse-custom-element_index"
---
<!-- source: nxdoc\1010\how-to-create-and-reuse-custom-element\index.html -->

In this tutorial, you will learn how to create and reuse custom elements in Studio Designer thanks to Layout Blocks.

!!! Tip
    **Hyland University:** Watch the course on [Nuxeo Web UI Development](https://university.hyland.com/courses/e4174)

    <img src="../images/1840dd84-67fa-48ae-b849-7296ca1386ae.png" alt="WEBUI_CUSTOMIZATION_FRONTEND_DEV" width="450">


## Use Case

We will create an element to display all the properties of a document type, in **Edit** mode, so that it can be shared with the `Create`, `Edit` and `Import` layouts (as they aim at modifying property values).

## Requirements

Create a custom **document type** in Nuxeo Studio Modeler with different property types (`String`, `Directory`, `Boolean`...). Here is an example with an `Invoice` document type with specific properties:

<img src="../images/cf43c150-0703-4b67-8210-de8284b43926.png" alt="layout_block_1.png" width="650">

## Instructions

### Generate a Layout Block

1. Go to **Nuxeo Studio Designer** > **UI** > **Layout Blocks**.
2. Create a new Layout Block called `nuxeo-<document_type_name>-edit`.

    <img src="../images/8f7525f7-b7e2-457e-8393-ad41cfc6c857.png" alt="layout_block_2.png" width="650">

3. Drag and drop the complete schema from the catalog panel.

    <img src="../images/e93db667-72f9-4b34-bdc9-bd4e990f4561.png" alt="layout_block_3.png" width="650">

4. Select **Edit** mode, and choose the suitable elements to be displayed in the document layout.

    <img src="../images/709d1df2-db47-4d0f-87f8-f9d12652a0c1.png" alt="layout_block_4.png" width="650">

5. Remove the Description property from the layout.

The final result should be something similar:

<img src="../images/6070025d-2655-4ef3-9671-bce1a8adaa80.png" alt="layout_block_5.png" width="650">

### Reuse a Layout Block

1. Navigate to the **Layout** > **Local Document Types** > **<Document type** > **Create**.
2. Click on **Configure**.
3. Remove all the properties scaffolded by default.
4. Drag and drop from the **Element Catalog** (in the left Panel) the layout block you've just created.<br> It should be listed under the "Layout Blocks" header bar.

    <img src="../images/88b23f8b-f166-446c-b1d5-c8491fe17367.png" alt="layout_block_6.png" width="650">

    <img src="../images/1ff5c7ea-a364-4f05-b412-8c679974ffc0.png" alt="layout_block_7.png" width="650">

5. Do the same with the `Edit` and `Import`.
