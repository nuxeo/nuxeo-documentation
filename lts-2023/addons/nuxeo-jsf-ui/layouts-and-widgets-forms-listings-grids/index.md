---
"ft:title": "Layouts and Widgets (Forms, Listings, Grids)"
"ft:originId": "nuxeo_nxdoc_2023_layouts-and-widgets-forms-listings-grids_index"
---
<!-- source: nxdoc\2023\layouts-and-widgets-forms-listings-grids\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


Layouts and widgets have been originally designed to display forms, and have been improved to handle listings as well as summary pages. These configuration elements are used to generate page fragments from XML configurations contributed to [Nuxeo Runtime extension points](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_runtime-and-component-model_index).

In this chapter we will see how to define layouts and associated widgets, and use them in XHTML pages.

!!! Tip
    Layouts and Widgets can be configured using Studio: Check out the [Form Layouts](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index) documentation.


## Key Concepts

### Layouts

In a document oriented perspective, layouts are mostly used to display a document metadata in different use cases: present a form to set its schema fields when creating or editing the document, and present these fields values when simply displaying the document. A single layout definition can be used to address these use cases as it will be rendered for a given document and in a given [mode](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layout-and-widget-modes_index).

A layout is a group of widgets that specifies how widgets are assembled and displayed. It manages widget rows and has global control on the rendering of each of its widgets.

### Widgets

> There's a widget in the closet.
>
> – R. Kellise
>

A widget defines how one or several fields from a schema will be presented on a page. It can be displayed in [several modes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layout-and-widget-modes_index) and holds additional information like for instance the field label. When it takes user entries, it can perform conversion and validation like usual JSF components.

Widgets have been made more generic to handle rendering of elements in listings, for instance, or to render information that is not directly linked to a document metadata, like presenting its relations.

### Widget Types

A widget definition includes the mention of its type. Widget types make the association between a widget definition and the JSF component tree or xhtml template that will be used to render it in a given [mode](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layout-and-widget-modes_index).

**Table of Content**

The following pages explain how to work with layouts and widgets.

- [Layout and Widget Definitions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_layout-and-widget-definitions_index) — Custom layouts and widgets can be contributed to the web layout service, using its extension points.
- [Standard Layout Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_standard-layout-types_index) — Some layout types have been extracted to ease up defining layouts.
- [Standard Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_standard-widget-types_index) — A series of widget types has been defined for the most generic uses cases.
- [Custom Layout and Widget Templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_custom-layout-and-widget-templates_index) — Some templating features have been made available to make it easier to control the layouts and widgets rendering.
- [Custom Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_custom-widget-types_index) — Custom widget types can be added to the standard list thanks to another extension point on the web layout service.
- [Layout and Widget Display](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_layout-and-widget-display_index) — Layouts can be displayed thanks to a series a JSF tags that will query the web layout service to get the layout definition and build it for a given mode.
- [Generic Layout Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_generic-layout-usage_index) — Layouts can be used with other kind of objects than documents.
- [Layout & Widget How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layout-and-widget-how-to-index_index)
