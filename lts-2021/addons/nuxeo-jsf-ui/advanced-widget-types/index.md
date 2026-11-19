---
"ft:title": "Advanced Widget Types"
"ft:originId": "nuxeo_nxdoc_2021_advanced-widget-types_index"
---
<!-- source: nxdoc\2021\advanced-widget-types\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


A series of widget types for advanced usage.

## Layout

Id: `layout`

The layout widget type displays a layout. This is useful to build high-level layouts, in combination with the [Form Actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_tab-designer-widget-types_index) widget type for instance.

## Set Variable

Id: `setVariable`

This widget type uses the [`nxu:set`](http://nxuset) tag to expose variables in the JSF context, and displays its subwidgets. It can be useful to make a variable available for the subwidgets rendering.

For instance, this is useful when manipulating selection entries, to be able to cache them in the page (and avoid retrieving them for each item rendered in selection options).

## Template

Id: `template`

The template widget type is highly customizable and allows to define a XHTML template to use for rendering the widget depending on its mode. Please refer to the [dedicated documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_custom-layout-and-widget-templates_index).

## Action

Id: `action`

This widget type displays an action, with possibility to surround it by a form or not (and additional rendering properties).

The difference with the [Form Action](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_tab-designer-widget-types_index) or [Toolbar Action](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_tab-designer-widget-types_index) widget types is that it needs the action to be already resolved. This makes it possible to display actions that would have been retrieved using a custom filtering context.

## Actions

Id: `actions`

This widget type displays actions, with possibility to surround it by a form or not (and additional rendering properties).

The difference with the [Form Actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_tab-designer-widget-types_index) or [Toolbar Actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_tab-designer-widget-types_index) widget types is that it needs the action to be already resolved. This makes it possible to display actions that would have been retrieved using a custom filtering context.

## Single Generic Suggestion

Id: `select2Widget`

This widget types displays a select2 suggestion for a single element selection. It requires advanced configuration for the operation to call and javascript functions for formatting of JSON result of suggestions.

## Multiple Generic Suggestion

Id: `select2WidgetMultiple`

This widget types displays a select2 suggestion for multiple elements selection. It requires advanced configuration for the operation to call and javascript functions for formatting of JSON result of suggestions.

**Related Documentation**

- [Standard Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_standard-widget-types_index)
- [Custom Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_custom-widget-types_index)
- [Layout and Widget Modes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_layout-and-widget-modes_index)
- [JSF UI Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_jsf-ui-framework_index)

**Related How-tos**

- [How to Control the Display Mode of a Widget](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-control-the-display-mode-of-a-widget_index)
- [How to Use a Generic Widget in Layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-use-a-generic-widget-in-layouts_index)
- [How to Refresh the Task Widget on the Summary Tab](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-refresh-the-task-widget-on-the-summary-tab_index)
- [How to Add a New Widget to the Default Summary Layout](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-add-a-new-widget-to-the-default-summary-layout_index)
- [Layout & Widget How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_layout-and-widget-how-to-index_index)
