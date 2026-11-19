---
"ft:title": "Actions Display"
"ft:originId": "nuxeo_nxdoc_2021_actions-display_index"
---
<!-- source: nxdoc\2021\actions-display\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


Actions are grouped in categories to be able to display them in the same area of a page. Widgets can be used to handle rendering of these actions.

Actions are referencing the same category when they need to be displayed in the same area of a page.

The available categories are listed below and can also be found by checking action contributions on [the explorer](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.actions.ActionService--actions).

## CAP Categories

### Breadcrumbs

Technical name: `BREADCRUMB_ACTIONS`

Available since Nuxeo Platform 5.9.2.

<img src="../images/57aaf465-550a-4877-946d-9032f97d1513.png" alt="Actions Breadcrumb" width="650">

### Clipboard

Technical name: `CLIPBOARD_LIST`

<img src="../images/384a3acb-c383-4b79-a365-67f91b6d9c91.png" alt="Actions Clipboard" width="650">

### Contextual Tools

Technical name: `DOCUMENT_UPPER_ACTION`

Unless you specify an icon, the following icon will be used: <img src="../images/88af3da7-d280-4405-a4c2-e8c0449850b7.png" alt="User Action Default Icon" width="20">

<img src="../images/f3df8c09-cfb0-4147-8f23-0ec06a9cb934.png" alt="Actions Contextual Tools" width="650">

### Document Creation Form

Technical name: `CREATE_DOCUMENT_FORM`

Available since Nuxeo Platform 5.4.2.

<img src="../images/71564880-a175-4485-b067-90c5efc83029.png" alt="Actions Create Form" width="650">

### Document Edition Form

Technical name: `EDIT_DOCUMENT_FORM`

Available since Nuxeo Platform 5.4.2.

<img src="../images/09097620-85d1-4385-942d-55c67bb04243.png" alt="Actions Edit Form" width="550">

### Document Header Actions

Technical name: `DOCUMENT_HEADER_ACTIONS_LIST`

Available since Nuxeo Platform 5.4.2. This action category requires to use an icon, otherwise it won't be displayed on the UI.

<img src="../images/2c5bd27d-13ad-4108-a3ef-2c125affbdb7.png" alt="Actions Document Header" width="650">

### Document List Toolbar

Technical name: `CURRENT_SELECTION_LIST`

<img src="../images/ac2f3378-e36c-4bee-b838-7d9c379084fb.png" alt="Actions Document List Toolbar" width="650">

### Document Summary Actions

Technical name: `DOCUMENT_SUMMARY_CUSTOM_ACTIONS`

Available since Nuxeo Platform 5.4.2.

<img src="../images/cf9a64e4-3171-4133-915d-821bbf5d75e0.png" alt="Actions Summary" width="650">

### Folder Toolbar

Technical name: `SUBVIEW_UPPER_LIST`

<img src="../images/140e494c-8109-47aa-91a5-a4e487a9610d.png" alt="Actions Folder Toolbar" width="650">

### Header Links

Technical name: `USER_SERVICES`

<img src="../images/22fa78f3-9805-473e-ad7c-dc100313ceeb.png" alt="Actions Header Links" width="650">

### Header Main Tabs

Technical name: `MAIN_TABS`

Available since Nuxeo Platform 5.8.

<img src="../images/4e2cba96-06d8-4549-b53f-730af4331693.png" alt="Actions Main Tabs" width="650">

### Header Search Actions

Technical name: `SEARCH ACTIONS`

Available since Nuxeo Platform 5.8.

<img src="../images/e204622d-4741-4fe5-a2e2-3021c1576040.png" alt="Actions Search" width="650">

### Footer Links

Technical name: `FOOTER`

Available since Nuxeo Platform 5.8.

<img src="../images/34f1e531-267c-493b-a9c6-e493757100b0.png" alt="Actions Footer" width="650">

### User Menu Actions

Technical name: `USER_MENU_ACTIONS`

Available since Nuxeo Platform 5.4.2.

<img src="../images/61ec8f1a-de51-4375-9432-2531c5b3ba7f.png" alt="Actions User Menu" width="650">

### Worklist

Technical name: `DEFAULT_LIST`

<img src="../images/3db4d874-dc92-4f97-bd52-67cea0169b26.png" alt="Actions Worklist" width="650">

## CAP Advanced Categories

These categories can be useful when defining custom actions, that will reference the widgets to display. This is useful when building incremental layouts, like the default summary layout starting from 5.6: the action order and filter information are useful to contribute/display/hide some widgets to the summary default layout.

These categories are not really useful when defining user actions, and the associated features can be broken when migrating from 5.6 to 5.8, as the form around the summary layout has been removed for 5.8 to allow fine-grained form management on this page.

### View Action List

Technical name: `VIEW_ACTION_LIST`.

This category is used for tabs displayed on every document.

```
<action id="TAB_VIEW" link="/incl/tabs/document_view.xhtml" enabled="true"
  order="0" label="action.view.summary" type="rest_document_link">
  <category>VIEW_ACTION_LIST</category>
  <filter-id>view</filter-id>
</action>

<action id="TAB_CONTENT" link="/incl/tabs/document_content.xhtml" order="10"
  enabled="true" label="action.view.content" type="rest_document_link">
  <category>VIEW_ACTION_LIST</category>
  <filter-id>view_content</filter-id>
</action>
```

### Summary Top Panel

Technical name: `SUMMARY_PANEL_TOP`

This user action category is not yet fully implemented in Studio (available since Nuxeo Platform 5.6).

<img src="../images/067980ae-c06f-4f7d-b021-7910d36c8c3c.png" alt="Actions Summary Top" width="650">

### Summary Left Panel

Technical name: `SUMMARY_PANEL_LEFT`

This user action category is not yet fully implemented in Studio (available since Nuxeo Platform 5.6).

<img src="../images/4856b309-6ea8-4355-9396-d5349bab82cf.png" alt="Actions Summary Left" width="650">

### Summary Right Panel

Technical name: `SUMMARY_PANEL_RIGHT`

This user action category is not yet fully implemented in Studio (available since Nuxeo Platform 5.6).

<img src="../images/4ac1c893-fc1d-44dd-a9ae-025194546d19.png" alt="Actions Summary Right" width="650">

### Summary Bottom Panel

Technical name: `SUMMARY_PANEL_BOTTOM`

This user action category is not yet fully implemented in Studio (available since Nuxeo Platform 5.6).

<img src="../images/1570292a-c330-438d-8548-eeeed90d5bce.png" alt="Actions Summary Buttons" width="650">

### Content View Actions

Technical name: `CONTENT_VIEW_ACTIONS`

<img src="../images/cv_actions_1.png" alt="image" width="650">

## DAM Categories

### DAM Asset view actions

Technical name: `DAM_ASSET_VIEW_ACTIONS`

Available since Nuxeo Platform 5.7.1.

Unless you specify an icon, the following icon will be used: <img src="../images/88af3da7-d280-4405-a4c2-e8c0449850b7.png" alt="User Action Default Icon" width="20">

<img src="../images/c346d31e-d1fe-433a-b582-e887ea1d9eca.png" alt="Actions DAM Compat Asset view " width="650">

### DAM Search results actions

Technical name: `DAM_SEARCH_RESULTS_ACTIONS`

Available since Nuxeo Platform 5.7.1.

<img src="../images/3ed3b1ea-e134-40d8-b7c1-a68c749fbb18.png" alt="Actions DAM Compat  Search Results" width="650">

### DAM Current selection lists

Technical name: `DAM_CURRENT_SELECTION_LIST`

Available since Nuxeo Platform 5.7.1.

<img src="../images/8a139c7e-8b47-4e81-827f-58419b120e98.png" alt="Actions DAM Compat Current Selection Lists" width="650">

## Adapting Templates to Display an Action

Since Nuxeo Platform 5.6, an action can define the way it will be rendered by using the `type` attribute. This make it easier to combine different kinds of rendering for a group of actions, and this is done by using widget types for action types, to leverage features from the [Nuxeo Layout Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_layouts-and-widgets-forms-listings-grids_index).

The [`template` action type](https://doc.nuxeo.com/nxdoc/2021/standard-action-types/) makes it possible to define a custom action rendering. [New action types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_custom-action-types_index) can also be contributed to the framework.

A series of widget types displaying are available by default, see the pages [Tab Designer Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_tab-designer-widget-types_index) and [Advanced Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_advanced-widget-types_index). These widget types include rendering configuration options that are implemented by default action widget types (CSS styling, display as buttons or links, for instance).

Here are two ways of rendering actions.

### Rendering Actions via Widget Definitions

Here is a sample widget definition to render actions using category `MY_CATEGORY`:

```
<extension target="org.nuxeo.ecm.platform.forms.layout.WebLayoutManager"
  point="widgets">
  <widget name="userActions" type="documentActionsWithForms">
    <properties mode="view">
      <property name="category">MY_CATEGORY</property>
      <property name="actionsDisplay">links</property>
      <property name="overallDisplay">horizontal_block</property>
      <property name="styleClass">userActions</property>
    </properties>
  </widget>
</extension>
```

This widget can be displayed on a page directly using the following sample code:

```
<div xmlns:nxl="http://nuxeo.org/nxforms/layout">
  <nxl:widget name="userActions" mode="view" value="#{currentDocument}" />
</div>
```

Of course this widget definition can also be included within a layout definition, as it's done for [Incremental Layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_incremental-layouts-and-actions_index) configuration.

### Rendering Actions via Dynamically Computed Widget

It can also be useful to generate the widget definition dynamically from the widget template, by passing the widget properties as tag attributes to the [`nxl:widgetType`](http://nxlwidgetType) tag:

```
<div xmlns:nxl="http://nuxeo.org/nxforms/layout">
  <nxl:widgetType name="documentActionsWithForms"
    widgetName="documentActionsUpperButtons"
    mode="view"
    label=""
    actionStyleClass="button"
    actionsDisplay="icons"
    overallDisplay="horizontal_block"
    widgetProperty_category="MY_CATEGORY"
    maxActionsNumber="5"
    value="#{currentDocument}" />
</div>
```

Notice the tag attribute `widgetProperty_category` used to define the actions category: as widget types also have a notion of category, adding `widgetProperty_` prefix to the attribute makes it possible to explicitly state that this is a widget property.

See also chapter about [Layout and Widget Display](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_layout-and-widget-display_index).

**Related sections in this documentation**

*[How to Add a Button in the JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-add-a-button-in-the-jsf-ui_index)* [Actions Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_actions-overview_index) *[Standard Action Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_standard-action-types_index)* [Custom Action Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_custom-action-types_index)

**Related sections in Studio documentation**

- [User Actions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions_index)
