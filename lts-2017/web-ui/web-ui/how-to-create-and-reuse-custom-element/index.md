---
"ft:title": "HOWTO: Create and Reuse a Custom element"
"ft:originId": "nuxeo_nxdoc_910_how-to-create-and-reuse-custom-element_index"
---
<!-- source: nxdoc\910\how-to-create-and-reuse-custom-element\index.html -->

!!! Tip
    Follow the related [video course and exercises](https://university.hyland.com/courses/e4040) on Hyland University.


In this tutorial you will learn how to create and reuse custom elements in Studio Designer.

## Requirements

- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index) created in Studio Modeler
- The Web UI addon installed on your instance

## Create an Element

We are going to start by adding a `validation` schema to our Contract document type.

In Studio Modeler, go to **Configuration** > **Content Model** > **Schemas**

1. Click on **New** and name it `validation`.
2. Add a field `validated` as a boolean.
3. Save your changes.

Go to the Studio Designer on the **Resources** tab.

1. Create a folder called `elements`.
2. In it, create an element, using the `Sample layout template` called `my-validation-element`.

    <img src="../images/create-element-VD.png" alt="image" width="200">

3. Edit the layout of the element by adding the validation schema.

    <img src="../images/schema-annotations-VD.png" alt="image" width="200">

4. In the HTML editor, replace the lines describing the title and description by the following to call your `validation` element:

        <div role="widget">
           <label>Validated</label>
           <paper-checkbox checked=""></paper-checkbox>
        </div>

5. Save your changes.

## Reuse an Element

Now, go to your `contract` document type, on the `view` layout to use your element:

1. Click on **Configure**.
2. Switch to Code Editor at the button of the main view. On the search available in the elements catalog, search `my-validation-element`.
3. Drag and drop it from the catalog to the editor.

    <img src="../images/contract-view-layout-element.png" alt="image" width="650">

4. Save your changes and deploy your studio project, you're done :)

    You can now reuse your element as much as you want, for example on the other layouts of your contract document, it will always be available in the **Project Elements** library.
