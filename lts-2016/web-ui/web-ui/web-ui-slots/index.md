---
"ft:title": "HOWTO: Customize Slots"
"ft:originId": "nuxeo_nxdoc_810_web-ui-slots_index"
---
<!-- source: nxdoc\810\web-ui-slots\index.html -->

## Concept

Nuxeo slots are mechanisms which extend part of the Nuxeo Web UI. A couple of `nuxeo-slots` are hardcoded in the web-ui source code in order to insert your own HTML elements and extend the Web UI to meet your specific needs.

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

For a better understanding, please refer to the DOCUMENT_ACTIONS and where we concretely detail how additional document actions are added by the Nuxeo Drive addon.

## Summary

Here are the `nuxeo-slots` available in the Nuxeo Web UI.

!!! Caution
    The name and the location of the following slots are temporary and subject to change until the release of the final version.


<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Slot name</th>
<th>Extension purpose</th>
<th>Where</th>
</tr>
</thead>
<tbody>
<tr>
<td>DOCUMENT_ACTIONS</td>
<td>Additional Current document actions</td>
<td><img src="../images/DOCUMENT_ACTIONS.png" alt="" width="100"></td>
</tr>
<tr>
<td>DOCUMENT_VIEWS_ITEMS <br> DOCUMENT_VIEWS_PAGES</td>
<td>Additional Current document views</td>
<td><img src="../images/DOCUMENT_VIEWS_ITEMS.png" alt="" width="100"></td>
</tr>
<tr>
<td>BLOB_ACTIONS</td>
<td>Additional Current document blobs actions</td>
<td><img src="../images/BLOB_ACTIONS.png" alt="" width="100"></td>
</tr>
<tr>
<td>BROWSE_ACTIONS</td>
<td>Additional Current browse selection actions</td>
<td><img src="../images/BROWSE_ACTIONS.png" alt="" width="100"></td>
</tr>
<tr>
<td>SEARCH_MENU_BUTTONS</td>
<td>Additional Search</td>
<td><img src="../images/SEARCH_MENU_BUTTONS.png" alt="" width="100"></td>
</tr>
<tr>
<td>ADMINISTRATION_MENU <br> ADMINISTRATION_PAGES</td>
<td>Additional Administration menu</td>
<td><img src="../images/ADMINISTRATION_MENU.png" alt="" width="100"></td>
</tr>
<tr>
<td>USER_MENU</td>
<td>Additional User menu</td>
<td><img src="../images/USER_MENU.png" alt="" width="100"></td>
</tr>
<tr>
<td>DRAWER_PAGES <br> PAGES</td>
<td>Additional main menu items</td>
<td><img src="../images/DRAWER_PAGES.png" alt="" width="100"></td>
</tr>
<tr>
<td>DOCUMENT_CREATE_ACTIONS</td>
<td>Additional document creation actions</td>
<td><img src="../images/DOCUMENT_CREATE_ACTIONS.png" alt="" width="100"></td>
</tr>
<tr>
<td>FILE_UPLOAD_ACTIONS</td>
<td>Additional document import wizards</td>
<td><img src="../images/FILE_UPLOAD_ACTIONS.png" alt="" width="100"></td>
</tr>
<tr>
<td>SEARCH_ACTIONS</td>
<td>Additional search results selection actions</td>
<td><img src="../images/SEARCH_ACTIONS.png" alt="" width="100"></td>
</tr>
<tr>
<td>COLLECTION_ACTIONS</td>
<td>Additional collection members selection actions</td>
<td><img src="../images/COLLECTION_ACTIONS.png" alt="" width="100"></td>
</tr>
<tr>
<td>ANALYTICS_ITEMS <br> ANALYTICS_PAGES</td>
<td>Additional analytics pages</td>
<td><img src="../images/ANALYTICS_ITEMS.png" alt="" width="100"></td>
</tr>
</tbody>
</table>

## Details

### Document Browsing Slots

The following slots allow you to extend available pages and actions when browsing a given document. They are located in [nuxeo-browser.html](https://github.com/nuxeo/nuxeo-web-ui/blob/0.8/elements/nuxeo-browser/nuxeo-browser.html).

#### DOCUMENT_ACTIONS

This slot defines the available top right actions to be performed on the current document such as *Add to collection*, *Share*, *Export*, etc.

<img src="../images/DOCUMENT_ACTIONS.png" alt="image" width="400">

A typical use case for extending the Web UI is you'd like to add new document actions. Let's have a look on how it is done with the Nuxeo Drive addon which adds a new action to synchronize a document with the local file system.

First, the DOCUMENT_ACTIONS `nuxeo-slot` is defined in the [nuxeo-browser.html](https://github.com/nuxeo/nuxeo-web-ui/blob/0.8/elements/nuxeo-browser/nuxeo-browser.html#L181) element like this:

```
<div class="document-actions">
  <nuxeo-slot slot="DOCUMENT_ACTIONS" model="[[actionContext]]"></nuxeo-slot>
</div>
```

and the web UI defines the default slot content in [nuxeo-document-actions.html](https://github.com/nuxeo/nuxeo-web-ui/blob/0.8/elements/nuxeo-document-actions/nuxeo-document-actions.html#L31)

```
<nuxeo-slot-content name="defaultDocumentActions" slot="DOCUMENT_ACTIONS">
  <template>
    <nuxeo-add-to-collection-button document="[[document]]"></nuxeo-add-to-collection-button>
    <nuxeo-favorites-toggle-button document="[[document]]"></nuxeo-favorites-toggle-button>
    <nuxeo-share-button document="[[document]]"></nuxeo-share-button>
    <nuxeo-notifications-toggle-button document="[[document]]"></nuxeo-notifications-toggle-button>
    <nuxeo-clipboard-toggle-button document="[[document]]" clipboard="[[clipboard]]"></nuxeo-clipboard-toggle-button>
    <nuxeo-lock-toggle-button document="[[document]]"></nuxeo-lock-toggle-button>
    <nuxeo-preview-button document="[[document]]"></nuxeo-preview-button>
    <nuxeo-export-button document="[[document]]"></nuxeo-export-button>
    <nuxeo-download-button document="[[document]]"></nuxeo-download-button>
  </template>
</nuxeo-slot-content>
```

Now, the Nuxeo Drive addon is able to add its own actions there with [nuxeo-drive.html](https://github.com/nuxeo/nuxeo-drive-server/blob/8.10/nuxeo-drive-web-ui/src/main/resources/web/nuxeo.war/ui/nuxeo-drive/nuxeo-drive.html#L8):

```
<nuxeo-slot-content name="driveSyncToggleButton" slot="DOCUMENT_ACTIONS">
  <template>
    <nuxeo-drive-sync-toggle-button document="[[document]]"></nuxeo-drive-sync-toggle-button>
  </template>
</nuxeo-slot-content>
```

Next, in the above snippet, how is the bound `document` property resolved? The answer is found in [nuxeo-browser.html](https://github.com/nuxeo/nuxeo-web-ui/blob/0.8/elements/nuxeo-browser/nuxeo-browser.html#L258) which defines the model of the `DOCUMENT_ACTIONS` slot through the computed `actionContext` property defined [here](https://github.com/nuxeo/nuxeo-web-ui/blob/0.8/elements/nuxeo-browser/nuxeo-browser.html#L258):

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
<td><code>clipboard</code></td>
<td>The application clipboard content.</td>
</tr>
</tbody>
</table>

!!! Tip
    Discover how to [insert a new user action on Web UI with Studio Designer](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-insert-user-action_index).


#### DOCUMENT_VIEWS_ITEMS and DOCUMENT_VIEWS_PAGES

The **DOCUMENT_VIEWS_ITEMS** slot allows you to define the available items to navigate the current document views such as *View*, *Permissions* and *History*.

<img src="../images/DOCUMENT_VIEWS_ITEMS.png" alt="image" width="400">

The **DOCUMENT_VIEWS_PAGES** slot must define the pages introduced by the **DOCUMENT_VIEWS_ITEMS** slot. Each new item of **DOCUMENT_VIEWS_ITEMS** slot triggers a navigation to a page defined in this slot.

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
</tbody>
</table>

#### BLOB_ACTIONS

This slot is available on a current document that has attached blobs. Default actions are *Preview*, *Delete* and *Open with Nuxeo Drive* (when the Nuxeo Drive addon is installed).

<img src="../images/BLOB_ACTIONS.png" alt="image" width="400">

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
<td><code>xpath</code></td>
<td>The blob property xpath</td>
</tr>
</tbody>
</table>

#### BROWSE_ACTIONS

This slot is displayed when selecting one or more children documents of a Folderish current document. It provides bulked actions on the selection such as *Add to collection*, *Delete selected items*, etc.

<img src="../images/BROWSE_ACTIONS.png" alt="image" width="400">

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
<td><code>selectedItems</code></td>
<td>An array of selected content documents.</td>
</tr>
</tbody>
</table>

### Main Application Menu slots

The Web UI revolves around a left drawer menu allowing to navigate to documents, searches, application administration, collections, etc. The following slots show how to extend this menu.

#### SEARCH_MENU_BUTTONS

This slot allows you to define additional searches accessible from the left menu.

<img src="../images/SEARCH_MENU_BUTTONS.png" alt="image" width="400">

The [Nuxeo DAM](https://github.com/nuxeo/nuxeo-dam/blob/8.10/nuxeo-dam-web-ui/src/main/resources/web/nuxeo.war/ui/nuxeo-dam/nuxeo-dam.html) addon defines its own `Asset Search` with the following:

```
<nuxeo-slot-content name="damSearchMenuButtons" slot="SEARCH_MENU_BUTTONS">
  <template>
    <nuxeo-menu-icon id="assetsSearchButton" name="assetsSearch" route="search:assets" icon="icons:perm-media" label="dam.assets.heading">
    </nuxeo-menu-icon>
  </template>
</nuxeo-slot-content>
```

See this [documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-search_index) for further information on creating your own search for the Web UI.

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
<td><code>currentUser</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

!!! Tip
    Discover how to [create a new search on Web UI with Studio Designer](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-search_index).


#### ADMINISTRATION_MENU and ADMINISTRATION_PAGES

This ADMINISTRATION_MENU slot allows you to add additional Administration sub menus.

<img src="../images/ADMINISTRATION_MENU.png" alt="image" width="400">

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
<td><code>currentUser</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### USER_MENU

This USER_MENU slot allows you to add additional User sub menu items.

<img src="../images/USER_MENU.png" alt="image" width="400">

On the above screenshot, you can see there's a Nuxeo Drive User menu item which is not part of the default Web UI. It is extended by the Nuxeo Drive addon which contributes the `USER_MENU` slot with [nuxeo-drive.html](https://github.com/nuxeo/nuxeo-drive-server/blob/8.10/nuxeo-drive-web-ui/src/main/resources/web/nuxeo.war/ui/nuxeo-drive/nuxeo-drive.html#L24):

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

Thanks to this property, clicking on this menu item will navigate to a page named `drive`. This page is also contributed to the Web UI with the PAGES slot extension also from [nuxeo-drive.html](https://github.com/nuxeo/nuxeo-drive-server/blob/8.10/nuxeo-drive-web-ui/src/main/resources/web/nuxeo.war/ui/nuxeo-drive/nuxeo-drive.html#L31):

```
<nuxeo-slot-content name="drivePage" slot="PAGES">
  <template>
    <nuxeo-drive-page class="flex" name="drive"></nuxeo-drive-page>
  </template>
</nuxeo-slot-content>
```

which will be inserted in [nuxeo-app.html](https://github.com/nuxeo/nuxeo-web-ui/blob/0.8/elements/nuxeo-app/nuxeo-app.html#L338).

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
<td><code>currentUser</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

#### DRAWER_PAGES and PAGES

The `DRAWER_PAGES` allows you to add new items to the main left drawer menu (see screenshot below) and works exactly the same as the USER_MENU.

<img src="../images/DRAWER_PAGES.png" alt="image" width="400">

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
<td><code>currentUser</code></td>
<td>The current user.</td>
</tr>
</tbody>
</table>

### Document Creation

#### DOCUMENT_CREATE_ACTIONS

This slot displays actions when hovering over the bottom right **Floating Action Button** to create new documents. By default, it inserts [nuxeo-document-create-shortcuts.html](https://github.com/nuxeo/nuxeo-web-ui/blob/0.8/elements/nuxeo-document-create-actions/nuxeo-document-create-shortcuts.html) which shows shortcuts to the latest created document types wizard.

<img src="../images/DOCUMENT_CREATE_ACTIONS.png" alt="image" width="400">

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
</tbody>
</table>

#### FILE_UPLOAD_ACTIONS

This slot is used in the Nuxeo Live Connect addon which inserts additional import wizards to upload Files to cloud services.

<img src="../images/FILE_UPLOAD_ACTIONS.png" alt="image" width="400">

**Slot Model Properties**

There are no properties for this slot.

### Search and Collection Browsing Slots

The screen to browse Search results and Collection contents are very similar. When selecting items in the search results or the collection contents, some bulk actions are displayed in a top menu bar (like BROWSE_ACTIONS). These actions can be extended with the following slots.

#### SEARCH_ACTIONS

<img src="../images/SEARCH_ACTIONS.png" alt="image" width="400">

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
<td><code>items</code></td>
<td>Array of displayed result items returned by the search, selected or not. (Note: more results could be loaded if you keep scrolling for results)</td>
</tr>
<tr>
<td><code>selectedItems</code></td>
<td>Array of selected results.</td>
</tr>
</tbody>
</table>

#### COLLECTION_ACTIONS

<img src="../images/COLLECTION_ACTIONS.png" alt="image" width="400">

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
<td><code>items</code></td>
<td>Array of displayed collection members, selected or not. (Note: more members could be loaded if you keep scrolling for results)</td>
</tr>
<tr>
<td><code>selectedItems</code></td>
<td>Array of selected collection members.</td>
</tr>
</tbody>
</table>

### Other Slots

#### ANALYTICS_ITEMS and ANALYTICS_PAGES

The **ANALYTICS_ITEMS** slot allows to define the available items in the analytics dashboard (accessible from the Admin menu) such as *Document distribution*, *Repository content*, *Workflow*, etc.

<img src="../images/ANALYTICS_ITEMS.png" alt="image" width="400">

**Slot Model Properties**

There are no properties for this slot.
