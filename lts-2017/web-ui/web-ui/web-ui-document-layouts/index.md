---
"ft:title": "HOWTO: Customize Document Layouts"
"ft:originId": "nuxeo_nxdoc_910_web-ui-document-layouts_index"
---
<!-- source: nxdoc\910\web-ui-document-layouts\index.html -->

!!! Tip
    Follow the related [video course and exercises](https://university.hyland.com/courses/e4040) on Hyland University.


Layouts are used to display a document's metadata in different use cases. It's basically a group of widgets and specifies how these widgets are assembled and displayed.

A given document type can have multiple layouts: a `create` and `edit` layout to set its schema fields when creating or editing the document, a `view` layout to simply display field values and any other layouts according to the application(s) where these are used. In our previous metamodel driven UI, these were known as `modes` and a single layout definition could be rendered in different modes.

In this tutorial you will learn how to create a document type layout with Studio Designer from a document type created in Studio Modeler and how to add a icon to it.

## Prerequisites

- Make sure that the [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index) addon is installed on your instance.

## Create a Contract Document Type

Here we want to create a custom document type named "Contract" that will hold specific metadata related to the notion of a contract: contract owner, starting date, policy.

1. In Studio Modeler, under **Configuration**, click on the **Content Model** section, then **Document Types**. Click on the **New** button.
2. Fill in the creation form as follows and click on **Next**:

    - **ID**: Contract
    - **Extends**: File
    - **Label**: Contract
    - **Description**: Contract document type for internal use.

    Your document type is created.

3. Fill in the [**Definition** tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index):

    <img src="../images/7c4bf823-6a9a-4d53-bc7e-49e9fe175770.png" alt="definition_contract.png" width="600">

4. Fill in the [**Schema** tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index) with the following metadata:

    <img src="../images/1ef30ee8-2913-4632-b0a4-f4b3f7d99d9a.png" alt="schema_contract.png" width="600">


Once you are all set, you can navigate to the Studio Designer to customize your layouts, click on **Configure layouts in Designer** button at the top of the page.

## Create a New Layout

1. In Studio Designer, go to **UI** > **Layouts**.
2. Under **Local Types** you will find your `Contract` document type.
3. Five layouts are available for the customization. Let's start with the **Create** layout: Click on the **CUSTOMIZE** button in the editor.

    !!! Tip
        It automatically creates the `nuxeo-contract-create-layout.html` file, scaffolding:

        - The title and description fields
        - Every custom schema property linked to the document type


4. In the catalog properties on the left, select **File** > **content:blob** > **view** and drag and drop the element in the main view.
5. Click on Save.

    !!! Note
        When customizing a document type, you need to create all layouts in the Studio Designer in order to display the relevant properties.


6. Click on the **Edit** layout and then on the **CUSTOMIZE** button.
7. Modify and/or delete fields as you wish them to be displayed when editing your document and click on **Save**.
8. Do the same two last steps with the **Metadata** and **View** layouts and don't forget to save.<br> You now have an upload button on your document layout.
9. At the top right-hand corner of the Studio Designer, switch the editor to code editor. You are now in the HTML mode of the Studio Designer and you can see the element that you just drag and dropped on the other editor.
10. Find the description's element and delete it.
11. Click on **Save** to keep your changes.

    You should end up with something like this:

    <img src="../images/85c40a74-ebcf-4e93-8dd8-c6b75aef4031.png" alt="main-view-contract-vd.png" width="350">


### Configure Labels

When configuring a document type, a label is required. If you do not create a translation file, Studio uses this label as a fallback option to show your users something clearer.

If you create a translation file for your document type labels by uploading the corresponding files in Designer's UI tab, they override the configuration made in the label field.

To do so:

1. Go to the **UI** table, click on **Translations**;
2. Use the default `messages.json` or create your own language;
3. Create a new entry in the JSON file with key `label.document.type.<document type name>` and the document type name as value.<br> Here it is `"label.document.type.contract":"Contract"`;
4. Save your changes.

You now have a document type ready to be used on your Web UI interface, the last thing that you need is an icon to easily find your document type in your instance.

## Create a Document Type Icon

To do so, you need to go on the **Resources** tab.

1. Click on the **UI** folder.
2. Click on the **Create** button, select a folder and name it **images**.
3. In this **Images** folder, create a `doctypes`folder.
4. In the **doctypes** click on the **Upload** button and select your image. <br> You have to respect the following folder structure, and name the icon as your document type in lowercase in order to display the icon.

    <img src="../images/tree-structure-icon-contract.png" alt="image" width="200">

    !!! Caution
        Your image needs to be in .svg format.



You can now deploy your project and see what it looks like!

<img src="../images/contract-web-ui.png" alt="image" width="350">

## Technical Overview

In Nuxeo Web UI, these different layout/mode combinations have been materialized into individual elements, meaning each layout element is bound to a given document type and built for a specific use case. This enables developers to leverage any custom elements they see fit when building their layouts with explicit binding between fields and elements properties - thus doing without the mode handling widget abstraction.

By simply following a convention that maps a document type to a set of pre-defined element names, according to the different use cases (modes), our application can dynamically load and instantiate the appropriate element for a given document.

Regions of the UI which require customizable document layouts rely on custom container elements to handle the loading and instantiation of the appropriate layout elements for the given use case, for instance the default tab has two customizable regions by default:

<img src="../images/document_page_1.png" alt="image" width="400">

1. the `view` layout which usually displays an inline preview of the document and
2. the `metadata` layout which displays the document's metadata.

Each of these regions is defined by a generic layout container element which will import and render the specific layout element for the given document type, in this case `nuxeo-document-view` will rely on `nuxeo-<doctype>-view-layout`and `nuxeo-document-metadata` will use `nuxeo-<doctype>-metadata-layout`, where `<doctype>` is the lower case document type (i.e. *folder*, *note*, *picture*, etc.).

These specific document layout elements are loaded by convention from a `/nuxeo.war/ui/document/<doctype>` folder and the element naming convention adopted is `nuxeo-<doctype>-<mode>-layout.html` where `mode` describes the use case and matches the layout name (i.e. *create*, *view* , *edit*, *import*, etc):

```
/ui
  └──── document
    ├─── <doctype>
    |  ├── nuxeo-<doctype>-<layout>-layout.html
    │  └── ...
    └── ...
```

The following table lists layout elements used by Nuxeo Web UI:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Element</th>
<th>Layout</th>
<th></th>
</tr>
</thead>
<tbody>
<tr>
<td>1. nuxeo-document-view</td>
<td>nuxeo-{doctype}-view-layout</td>
<td><img src="../images/document_page_1.png" alt="" width="100"></td>
</tr>
<tr>
<td>2. nuxeo-document-metadata</td>
<td>nuxeo-{doctype}-metadata-layout</td>
<td><img src="../images/document_page_1.png" alt="" width="100"></td>
</tr>
<tr>
<td>3. nuxeo-document-edit</td>
<td>nuxeo-{doctype}-edit-layout</td>
<td><img src="../images/document_page_2.png" alt="" width="100"></td>
</tr>
<tr>
<td>4. nuxeo-document-create</td>
<td>nuxeo-{doctype}-create-layout</td>
<td><img src="../images/document_create.png" alt="" width="100"></td>
</tr>
<tr>
<td>5. nuxeo-document-import</td>
<td>nuxeo-{doctype}-import-layout</td>
<td><img src="../images/document_import.png" alt="" width="100"></td>
</tr>
</tbody>
</table>

!!! Caution
    Nuxeo Web UI relies on the existence of these document layout elements so, for each registered document type, the application will attempt to load its specific layouts. Since there is no layout registry, there is no fallback.


When instantiating and stamping these layout elements, a `document` property will be set to the current document and the layout is expected to update accordingly. The importing and stamping of these elements, executed by container, is simply:

```
this.importHref(this.resolveUrl(layout + '.html'), function() {
  // create the element
  var el = document.createElement(layout);
  // append it to the parent
  this.appendChild(el);
  // setup data binding
  el.document = this.document;
},
```

By building these elements with Polymer, developers can simply declare this `document` property and rely on native data binding support to bind document fields to the the template.

Since these document layouts are regular custom elements, developers have no limitations whatsoever in terms of HTML template, CSS styling or JS logics and are free to leverage any third party libraries or elements when building their own.

!!! Caution
    Nuxeo Web UI is vulcanized for production meaning that shared dependencies are already bundled and loaded in the application and should not be imported again in dynamically loaded elements. If your elements have other unshared static dependencies then these should be deployed as well.


Layouts created and managed by Nuxeo Studio however will rely on introspection of the HTML and JS in order to provide validation and tooling support and will include some extra metadata, in the form of HTML attributes and/or JSDoc annotations.

The following is a sample definition of what an `edit` layout element for a `MyDoc` document type would look like, including Nuxeo Studio generated metadata:

```
<dom-module id="nuxeo-mydoc-edit-layout">
  <template>
    <!-- Custom CSS -->
    <style>
      *[role=widget] {
        padding: 5px;
      }
    </style>

    <!-- A paper-input widget bound to 'dc:title' -->
    <paper-input role="widget" value="{{document.properties.dc:title}}" label="Title"></paper-input>

    <!-- An input of type date bound to 'my:date' -->
    <div role="widget" class="item">
      <label>My date</label>
      <input type="date" value="[[document.properties.my:date]]">
    </div>

    <!-- Any HTML -->
    <img src="assets/imgs/logo.png">

  </template>

  <script>
    Polymer({
      is: 'nuxeo-mydoc-edit-layout',
      properties: {
        /**
         * You can use either @schema or @doctype annotation in your model.
         * Use to provide validation and auto completion of document properties.
         * @doctype MyDoc
         */
        document: {
          type: Object
        }
      }
    });
  </script>
</dom-module>
```

### Customizing Document Creation

When contributing document types, there are two more contributions that have to be made in order for them to be properly displayed in the document creation wizard: add a custom icon and a custom label for each type.

The icon must be contributed to `/nuxeo.war/ui/images/doctypes`, named after the format `{doctype}.svg`. Labels must be added to the message files under the format `label.document.type.{doctype}`. In both cases, `doctype` must be the lower case doctype **id**.

!!! Note
    For more information about contributing labels, please check the page [Managing Translations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_web-ui-managing-translations_index).


You can prevent a doctype from being created via document creation wizard by adding to it the `HiddenInCreation` facet.

Doctypes can also be prevented from being imported even if they can be created, through the `window.nuxeo.importBlacklist` array, which holds all the doctypes that **cannot** be created. You can simply add or override this array to fit your needs. One could prevent the `Workspace`, `Folder`, `OrderedFolder` and `Collection` doctypes from being imported on the Web UI by deploying the following as a WebResource:

```
window.nuxeo.importBlacklist = [
 'Workspace', 'Folder', 'OrderedFolder', 'Collection'
];
```

!!! Caution
    The customization of document creation in Web UI is subject to change in the upcoming versions.


**Related Documentation**

- [Customization Tutorial](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_web-ui-customization-tutorial_index).
