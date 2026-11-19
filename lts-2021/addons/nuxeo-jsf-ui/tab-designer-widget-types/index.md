---
"ft:title": "Tab Designer Widget Types"
"ft:originId": "nuxeo_nxdoc_2021_tab-designer-widget-types_index"
---
<!-- source: nxdoc\2021\tab-designer-widget-types\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


Some higher level widget types are useful to design tab content, and come as an addition to [Summary Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_summary-widget-types_index).

## Toggleable Layout

Id: `toggleableLayoutWithForms`

This widget type presents a layout in view mode, with toggle buttons to present the edit mode, as well as usual Save and Cancel buttons by default (these can be customized).

## Content View

Id: `contentViewWithForms`

This widget type presents a content view, with possibility to override some of the content view definition properties in the widget properties.

## Tabs

Id: `documentTabsWithForms`

This widget type presents document tabs. It is tied to the document on which this widget is rendered as filters are evaluated in this context.

## Form Action

Id: `documentAction`

This widget type presents an action, not surrounded by a form. It is tied to the document on which this widget is rendered as [filters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_filters-and-access-controls_index) are evaluated in its context. The action to present is retrieved by id.

This is useful in combination with the "layout" widget for instance, or to build incremental layouts using "Summary Panel" categories (as widgets contributed to this category may already contain a form).

## Form Actions

Id: `documentActions`

This widget type presents actions, not surrounded by a form. It is tied to the document on which this widget is rendered as [filters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_filters-and-access-controls_index) are evaluated in its context. The actions to present are retrieved by category.

This is useful in combination with the [`layout` widget](https://doc.nuxeo.com/nxdoc/2021/advanced-widget-types/#layout) for instance, or to build incremental layouts using "Summary Panel" categories (as widgets contributed to this category may already contain a form).

## Toolbar Action

Id: `documentActionWithForms`

This widget type presents an action, surrounded by a form. It is tied to the document on which this widget is rendered as [filters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_filters-and-access-controls_index) are evaluated in its context.

Form management performed by this widget type makes it possible to use FancyBox actions for instance (so that FancyBox content can itself contain a form).

## Toolbar Actions

Id: `documentActionsWithForms`

This widget type presents document tabs. It is tied to the document on which this widget is rendered as [filters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_filters-and-access-controls_index) are evaluated in its context.

Form management performed by this widget type makes it possible to use FancyBox actions for instance (so that FancyBox content can itself contain a form).

**Related topics in this documentation**

- [Standard Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_standard-widget-types_index)
- [Custom Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_custom-widget-types_index)
- [Layout & Widget How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_layout-and-widget-how-to-index_index)

**Related topics in Studio documentation**

- [Filtering Options Reference Page](https://docs.hyland.com/access?ft:originId=nuxeo_studio_filtering-options-reference-page_index)
- [Tabs](https://docs.hyland.com/access?ft:originId=nuxeo_studio_tabs_index)
