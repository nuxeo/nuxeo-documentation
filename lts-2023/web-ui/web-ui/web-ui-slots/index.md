---
"ft:title": "HOWTO: Customize Slots"
"ft:originId": "nuxeo_nxdoc_2023_web-ui-slots_index"
---
<!-- source: nxdoc\2023\web-ui-slots\index.html -->

## Concept

Nuxeo slots are mechanisms which extend part of the Nuxeo Web UI. A couple of `nuxeo-slots` are hardcoded in the web-ui source code in order to insert your own HTML elements and extend the Web UI to meet your specific needs.

!!! Tip
    **Hyland University:** Watch the [Web UI Customization and Nuxeo Frontend Development](https://university.hyland.com/courses/e4174) University course.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/university/university-frontend-dev.png" alt="image" width="450"> -->


The concept is simple. Let's assume we introduced the following slot somewhere in the Web UI:

```
<nuxeo-slot slot="MY_SLOT_NAME" model="[[mySlotModel]]"></nuxeo-slot>
```

then you can easily define your own content with:

```
<nuxeo-slot-content name="defaultMY_SLOT_NAME" slot="MY_SLOT_NAME">
  <template>
      <my-element my-element-property=[[aPropertyFromTheSlotModel]]></my-element>
  </template>
</nuxeo-slot-content>
```

and this content will be inserted in the DOM right before where the `nuxeo-slot` is located.

You can see that `my-element` has its `my-element-property` bound to `aPropertyFromTheSlotModel` which is made available by the `nuxeo-slot` model. The `[[mySlotModel]]` is an object which has a `aPropertyFromTheSlotModel` property.

!!! Tip
    - Note that every slot on Web UI exposes a property named `user` by default, which contains the current user object.


For a better understanding, please refer to the DOCUMENT_ACTIONS and where we concretely detail how additional document actions are added by the [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index) addon.

## Summary

Here are the `nuxeo-slots` available in the Nuxeo Web UI.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Slot name</strong></th>
<th><strong>Extension purpose</strong></th>
<th><strong>Where</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>DOCUMENT_ACTIONS</td>
<td>Additional Current document actions</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DOCUMENT_ACTIONS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>DOCUMENT_VIEWS_ITEMS</td>
<td>Additional Current document views</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DOCUMENT_VIEWS_ITEMS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>DOCUMENT_VIEWS_PAGES</td>
<td>Additional Current content of the &quot;View&quot; tab</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DOCUMENT_VIEWS_PAGES.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>BLOB_ACTIONS</td>
<td>Additional Current document blobs actions</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/BLOB_ACTIONS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>RESULTS_SELECTION_ACTIONS</td>
<td>Additional actions for selected items</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/RESULTS_SELECTION_ACTIONS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>RESULTS_ACTIONS</td>
<td>Additional actions/views for results</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/RESULTS_ACTIONS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>TRASH_RESULTS_SELECTION_ACTIONS</td>
<td>Additional actions when trashed documents are selected</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/TRASH_RESULTS_SELECTION_ACTIONS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>ADMINISTRATION_MENU <br> ADMINISTRATION_PAGES</td>
<td>Additional Administration menu</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/ADMINISTRATION_MENU.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>USER_MENU</td>
<td>Additional User menu</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/USER_MENU.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>DRAWER_PAGES <br> DRAWER_ITEMS <br> PAGES</td>
<td>Additional main menu items</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DRAWER_PAGES.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>DOCUMENT_CREATE_ACTIONS</td>
<td>Additional document creation actions</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DOCUMENT_CREATE_ACTIONS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>PUBLISH_PAGES</td>
<td>Dialog opened when using the document publishing action</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/PUBLISH_PAGES.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>CREATE_POPUP_ITEMS<br> CREATE_POPUP_PAGES</td>
<td>Additional items on the creation pop-up</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/CREATE_POPUP_ITEMS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>FILE_UPLOAD_ACTIONS</td>
<td>Additional document import wizards</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/FILE_UPLOAD_ACTIONS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>COLLECTION_ACTIONS</td>
<td>Additional collection members selection actions</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/COLLECTION_ACTIONS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>ANALYTICS_ITEMS <br> ANALYTICS_PAGES</td>
<td>Additional analytics pages</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/ANALYTICS_ITEMS.png" alt="" width="100"> --></td>
</tr>
<tr>
<td>THEMES</td>
<td>Additional UI themes</td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/THEMES.png" alt="" width="100"> --></td>
</tr>
</tbody>
</table>

## Details

### Document Browsing Slots

The following slots allow you to extend available pages and actions when browsing a given document. They are located in [nuxeo-browser.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-browser.html).

#### DOCUMENT_ACTIONS

This slot defines the available top right actions to be performed on the current document such as *Add to collection*, *Share*, *Export*, etc.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DOCUMENT_ACTIONS.png" alt="image" width="400"> -->

A typical use case for extending the Web UI is you'd like to add new document actions. Let's have a look on how it is done with the [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index) addon which adds a new action to synchronize a document with the local file system.

First, the DOCUMENT_ACTIONS `nuxeo-slot` is defined in the [nuxeo-browser.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-browser.html) element like this:

```
<div class="document-actions">
  <nuxeo-slot slot="DOCUMENT_ACTIONS" model="[[actionContext]]"></nuxeo-slot>
</div>
```

and the web UI defines the default slot content in [nuxeo-web-ui-bundle.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-web-ui-bundle.html)

```
<nuxeo-slot-content name="addToColDocumentAction" slot="DOCUMENT_ACTIONS" order="20">
  <template>
    <nuxeo-add-to-collection-button document="[[document]]"></nuxeo-add-to-collection-button>
  </template>
</nuxeo-slot-content>

<nuxeo-slot-content name="favoriteToggleDocumentAction" slot="DOCUMENT_ACTIONS" order="30">
  <template>
    <nuxeo-favorites-toggle-button document="[[document]]"></nuxeo-favorites-toggle-button>
  </template>
</nuxeo-slot-content>

...

<nuxeo-slot-content name="workflowDocumentAction" slot="DOCUMENT_ACTIONS" order="110">
  <template>
    <nuxeo-workflow-button document="[[document]]"></nuxeo-workflow-button>
  </template>
</nuxeo-slot-content>
```

Now, the Nuxeo Drive addon is able to add its own actions there with [nuxeo-drive.html](https://github.com/nuxeo/nuxeo-drive-server/blob/9.10/nuxeo-drive-web-ui/src/main/resources/web/nuxeo.war/ui/nuxeo-drive/nuxeo-drive.html):

```
<nuxeo-slot-content name="driveSyncToggleButton" slot="DOCUMENT_ACTIONS">
  <template>
    <nuxeo-drive-sync-toggle-button document="[[document]]"></nuxeo-drive-sync-toggle-button>
  </template>
</nuxeo-slot-content>
```

Next, in the above snippet, how is the bound `document` property resolved? The answer is found in [nuxeo-browser.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-browser.html) which defines the model of the `DOCUMENT_ACTIONS` slot through the computed `actionContext` property as follows:

```
_actionContext: function() {
  return {document: this.document, clipboard: this.clipboard};
},
```

The `DOCUMENT_ACTIONS` has therefore the following:

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
<tr>
<td><code>clipboard</code></td>
<td>The application clipboard content.</td>
</tr>
</tbody>
</table>

!!! Tip
    Discover how to [insert a new user action on Web UI with Studio Designer](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-insert-user-action_index).


#### DOCUMENT_VIEWS_ITEMS

The **DOCUMENT_VIEWS_ITEMS** slot allows you to define the available items to navigate the current document views such as *View*, *Permissions* and *History*.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DOCUMENT_VIEWS_ITEMS.png" alt="image" width="400"> -->

Each new item of **DOCUMENT_VIEWS_ITEMS** slot triggers a navigation to a page defined in this slot.

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### DOCUMENT_VIEWS_PAGES

The **DOCUMENT_VIEWS_PAGES** slot displays the content of the default "View" tab.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DOCUMENT_VIEWS_PAGES.png" alt="image" width="400"> -->

The **DOCUMENT_VIEWS_PAGES** slot define the pages introduced by the **DOCUMENT_VIEWS_ITEMS** slot.

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### BLOB_ACTIONS

This slot is available on a current document that has attached blobs. Default actions are *Preview*, *Delete* and *Open with Nuxeo Drive* (when the [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index) addon is installed).

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/BLOB_ACTIONS.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>blob</code></td>
<td>The blob description (i.e. <code>{name: &quot;nuxeo_fact sheet_0.1.png&quot;, mime-type: &quot;image/png&quot;, encoding: null, digestAlgorithm: &quot;MD5&quot;,…}</code>)</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user</td>
</tr>
<tr>
<td><code>xpath</code></td>
<td>The blob property xpath</td>
</tr>
</tbody>
</table>

#### RESULTS_SELECTION_ACTIONS

!!! Note
    - Until Web-UI version `0.9`, this slot was called `BROWSE_ACTIONS` and its properties may have changed.


This slot is displayed when selecting one or more children documents of a folderish current document. It provides bulked actions on the selection such as *Add to collection*, *Delete selected items*, etc.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/RESULTS_SELECTION_ACTIONS.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>baseUrl</code></td>
<td>The base URL of the Nuxeo server</td>
</tr>
<tr>
<td><code>nxProvider</code></td>
<td>The name of the page provider</td>
</tr>
<tr>
<td><code>displayMode</code></td>
<td>The current display mode (e.g., grid, table)</td>
</tr>
<tr>
<td><code>selectedItems</code></td>
<td>Array of selected documents.</td>
</tr>
<tr>
<td><code>items</code></td>
<td>Array of all loaded documents.</td>
</tr>
<tr>
<td><code>columns</code></td>
<td>Array with the available table columns</td>
</tr>
<tr>
<td><code>document</code></td>
<td>The current document</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### RESULTS_ACTIONS

!!! Note
    - Until Web-UI version `0.9`, this slot was called `DOCUMENT_LISTING_ACTIONS` and its properties may have changed.


This slot allows to provide additional action buttons on folderish documents or results page such as *grid view*, *table view*, etc.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/RESULTS_ACTIONS.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>baseUrl</code></td>
<td>The base URL of the Nuxeo server.</td>
</tr>
<tr>
<td><code>nxProvider</code></td>
<td>The name of the page provider.</td>
</tr>
<tr>
<td><code>displayMode</code></td>
<td>The current display mode (e.g., grid, table).</td>
</tr>
<tr>
<td><code>selectedItems</code></td>
<td>Array of selected documents.</td>
</tr>
<tr>
<td><code>items</code></td>
<td>Array of displayed documents, selected or not. (Note: more documents could be loaded if you keep scrolling for results).</td>
</tr>
<tr>
<td><code>columns</code></td>
<td>Array with the available table columns.</td>
</tr>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### TRASH_RESULTS_SELECTION_ACTIONS

This slot allows to provide additional action buttons when selecting one or more trashed documents.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/TRASH_RESULTS_SELECTION_ACTIONS.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>baseUrl</code></td>
<td>The base URL of the Nuxeo server</td>
</tr>
<tr>
<td><code>nxProvider</code></td>
<td>The name of the page provider</td>
</tr>
<tr>
<td><code>displayMode</code></td>
<td>The current display mode (e.g., grid, table)</td>
</tr>
<tr>
<td><code>selectedItems</code></td>
<td>Array of selected documents.</td>
</tr>
<tr>
<td><code>items</code></td>
<td>Array of all loaded documents.</td>
</tr>
<tr>
<td><code>columns</code></td>
<td>Array with the available table columns</td>
</tr>
<tr>
<td><code>document</code></td>
<td>The current document</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

### Main Application Menu Slots

The Web UI revolves around a left drawer menu allowing to navigate to documents, searches, application administration, collections, etc. The following slots show how to extend this menu.

#### ADMINISTRATION_MENU and ADMINISTRATION_PAGES

The `ADMINISTRATION_MENU` and `ADMINISTRATION_PAGES` slot allow you to add additional Administration sub menus (see screenshot below) and works exactly the same as the USER_MENU.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/ADMINISTRATION_MENU.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>tasks</code></td>
<td>Pending tasks assigned to the current user.</td>
</tr>
<tr>
<td><code>taskCount</code></td>
<td>Number of pending tasks assigned to the current user.</td>
</tr>
<tr>
<td><code>currentTask</code></td>
<td>Current task being processed by the current user if any.</td>
</tr>
<tr>
<td><code>clipboardDocCount</code></td>
<td>Number of documents in the clipboard.</td>
</tr>
<tr>
<td><code>clipboard</code></td>
<td>The clipboard element.</td>
</tr>
<tr>
<td><code>userWorkspace</code></td>
<td>The user workspace path.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### USER_MENU

This USER_MENU slot allows you to add additional User sub menu items.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/USER_MENU.png" alt="image" width="400"> -->

On the above screenshot, you can see there's a Nuxeo Drive User menu item which is not part of the default Web UI. It is extended by the [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index) addon which contributes the `USER_MENU` slot with [nuxeo-drive.html](https://github.com/nuxeo/nuxeo-drive-server/blob/9.10/nuxeo-drive-web-ui/src/main/resources/web/nuxeo.war/ui/nuxeo-drive/nuxeo-drive.html):

```
<nuxeo-slot-content name="drivePageLink" slot="USER_MENU">
  <template>
    <nuxeo-menu-item route="page:drive" label="app.user.drive"></nuxeo-menu-item>
  </template>
</nuxeo-slot-content>
```

Note the:

```
route="page:drive"
```

Thanks to this property, clicking on this menu item will navigate to a page named `drive`. This page is also contributed to the Web UI with the PAGES slot extension also from [nuxeo-drive.html](https://github.com/nuxeo/nuxeo-drive-server/blob/9.10/nuxeo-drive-web-ui/src/main/resources/web/nuxeo.war/ui/nuxeo-drive/nuxeo-drive.html):

```
<nuxeo-slot-content name="drivePage" slot="PAGES">
  <template>
    <nuxeo-drive-page class="flex" name="drive"></nuxeo-drive-page>
  </template>
</nuxeo-slot-content>
```

which will be inserted in [nuxeo-app.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-app.html).

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>tasks</code></td>
<td>Pending tasks assigned to the current user.</td>
</tr>
<tr>
<td><code>taskCount</code></td>
<td>Number of pending tasks assigned to the current user.</td>
</tr>
<tr>
<td><code>currentTask</code></td>
<td>Current task being processed by the current user if any.</td>
</tr>
<tr>
<td><code>clipboardDocCount</code></td>
<td>Number of documents in the clipboard.</td>
</tr>
<tr>
<td><code>clipboard</code></td>
<td>The clipboard element.</td>
</tr>
<tr>
<td><code>userWorkspace</code></td>
<td>The user workspace path.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### DRAWER_PAGES and PAGES

The `DRAWER_PAGES` allows you to add new items to the main left drawer menu (see screenshot below) and works exactly the same as the USER_MENU.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DRAWER_PAGES.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>tasks</code></td>
<td>Pending tasks assigned to the current user.</td>
</tr>
<tr>
<td><code>taskCount</code></td>
<td>Number of pending tasks assigned to the current user.</td>
</tr>
<tr>
<td><code>currentTask</code></td>
<td>Current task being processed by the current user if any.</td>
</tr>
<tr>
<td><code>clipboardDocCount</code></td>
<td>Number of documents in the clipboard.</td>
</tr>
<tr>
<td><code>clipboard</code></td>
<td>The clipboard element.</td>
</tr>
<tr>
<td><code>userWorkspace</code></td>
<td>The user workspace path.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

### Document Publishing

#### PUBLISH_PAGES

This slot displays actions when using the **Publish Document** action and can be used to override the dialog to publish documents.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/PUBLISH_PAGES.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>document</code></td>
<td>The current document.</td>
</tr>
<tr>
<td><code>i18n</code></td>
<td>The i18n function helper to localize labels.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

### Document Creation

#### DOCUMENT_CREATE_ACTIONS

This slot displays actions when hovering over the bottom right **Floating Action Button** to create new documents. By default, it inserts [nuxeo-document-create-shortcuts.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-document-create-actions/nuxeo-document-create-shortcuts.html) which shows shortcuts to the latest created document types wizard.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/DOCUMENT_CREATE_ACTIONS.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>hostVisible</code></td>
<td>Boolean which is true if hovering over the FAB.</td>
</tr>
<tr>
<td><code>subtypes</code></td>
<td>Array of the document types that can be created in the current location.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### CREATE_POPUP_ITEMS and CREATE_POPUP_PAGES

The **CREATE_POPUP_ITEMS** slot allows you to define the additional items on the document creation pop-up, such as *CSV Import*.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/CREATE_POPUP_ITEMS.png" alt="image" width="400"> -->

The **CREATE_POPUP_PAGES** slot must define the pages introduced by the **CREATE_POPUP_ITEMS** slot. Each new item of **CREATE_POPUP_ITEMS** slot triggers a navigation to a page defined in this slot.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>parent</code></td>
<td>The document that was opened when the pop-up was triggered or the folderish document where it is contained.</td>
</tr>
<tr>
<td><code>i18n</code></td>
<td>The i18n function helper to localize labels.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### FILE_UPLOAD_ACTIONS

This slot is used in the [Nuxeo Live Connect](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-live-connect_index) addon which inserts additional import wizards to upload Files to cloud services.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/FILE_UPLOAD_ACTIONS.png" alt="image" width="400"> -->

**Slot Model Properties**

There are no properties for this slot.

### Search and Collection Browsing Slots

The screen to browse Search results and Collection contents are very similar. When selecting items in the search results or the collection contents, some bulk actions are displayed in a top menu bar (like RESULTS_SELECTION_ACTIONS). These actions can be extended with the following slots.

#### COLLECTION_ACTIONS

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/COLLECTION_ACTIONS.png" alt="image" width="400"> -->

**Slot Model Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>collection</code></td>
<td>The current document, corresponding to the current opened collection</td>
</tr>
<tr>
<td><code>items</code></td>
<td>Array of displayed collection members, selected or not. (Note: more members could be loaded if you keep scrolling for results)</td>
</tr>
<tr>
<td><code>selectedItems</code></td>
<td>Array of selected collection members.</td>
</tr>
<tr>
<td><code>user</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

### Other Slots

#### ANALYTICS_ITEMS and ANALYTICS_PAGES

The **ANALYTICS_ITEMS** slot allows to define the available items in the analytics dashboard (accessible from the Admin menu) such as *Document distribution*, *Repository content*, *Workflow*, etc.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/ANALYTICS_ITEMS.png" alt="image" width="400"> -->

**Slot Model Properties**

There are no properties for this slot.

#### THEMES

The **THEMES** slot allows to define additional themes for the user interface, selectable in the themes page (accessible from the user menu).

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-slots/THEMES.png" alt="image" width="400"> -->

**Slot Model Properties**

There are no properties for this slot.
