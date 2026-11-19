---
"ft:title": "Form Layouts"
"ft:originId": "nuxeo_studio_form-layouts_index"
---
<!-- source: studio\form-layouts\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


## Concept

The form layouts feature enables to design forms and data display screens that you can map to document properties. Read more about [layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_layouts-and-widgets-forms-listings-grids_index). Forms configured on this feature can be referenced in various places:

- On other layouts (the one you define directly on the document type)
- From a *layout* widget
- From a *toggleable form* widget
- Directly in your own XHTML templates, if you are a Nuxeo Platform developer

## Pre-Requisites

## Form Layout Creation

<img src="../images/create_form_layout.png" alt="image" width="350">

- **Feature ID**: Technical id of the feature.

## Creation Layout Tab

The Creation Layout is displayed just when the document is created in Nuxeo, after having clicked on the **New** button and selected the document type.

<img src="../images/creation_layout_tab.png" alt="image" width="600">

The right part of the screen is called the "widgets palette". The middle is the "layout" (the data grid or form). You can pick up widgets on the right, drop them on the layout, and then edit the properties of the widget (they are documented inline).

### The Layout

**Grid actions**

- **Add Row**: The action to add a new row on the listing. The data and form components will be displayed following the grid. You can also add a row in a specific place by right-clicking.
- **Add Column**: The action to add a column. You can also add a column in a specific place with the right-click.
- **Set Table Size**: Specify rows and columns number.

    !!! Tip
        Using this feature will overwrite what has already been configured.


- **Import Layout**: Enables to literally "copy/paste" the configuration you did for other layouts (Edit, or View or Header). You want to use this to gain time.

    !!! Tip
        **To Nuxeo Platform developers:** Contrary to what can be done at lower level with the layout framework, you need to redefine the layout for each mode (Nuxeo Studio actually doesn't leverage the layout mode). This was done for purpose of simplicity. In the future we might propose a solution that enables to also leverage layout modes.


- ![image](https://doc.nuxeo.com/assets/studio/studio-icons-index/edit_wiz 1.png): Enables to move, insert or delete columns and rows.
- ![image](../images/editor_area.gif): Enables to edit a widget and configure it.
- ![image](../images/layout_table_cell_edit.png): Enables to merge with the cell to the left or right.
- ![image](../images/delete.gif): Enables to remove the widget.

**Advanced Configuration options**

- **Style class**: You can specify a class that will be applied to all the area surrounding the form. You can either use an existing class that you will find on the [style guide](http://showcase.nuxeo.com/nuxeo/styleGuide/) or contribute your own class on the [Theme](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_theme_index) feature.
- **Widget Display**: You can control whether you want the form label just on top of the input or on the left, or to remove the display of the labels.
- **Layout Template**: It is an advanced option, for Nuxeo Platform developers. The widgets are displayed using an XHTML template (JSF Facelets template). You can upload your own templates if you want to do some deeper changes on the way the data/the fields are displayed. We propose you to download the default one used so as not to start from zero.

    !!! Note
        If you use a custom layout template, you will then have to maintain this template when upgrading the Nuxeo Platform version and make sure it is still compatible.



### The Widgets Palette

- **Widgets by Property**: You can browse the schemas (default ones and the ones you configured in the Studio project) and then choose a specific property. That way, the widget will be automatically mapped to the property you chose, and Studio will suggest only the widget types (calendar, lists, etc.) that can work with the property you selected.
- **Widgets by Type (under More Widgets)**: You can browse all the existing widget types. You will then have to map the widget to a property, by browsing the schemas and properties. This is a good way for handling the display of only a sub-property of a complex property.

    !!! Tip
        **For Nuxeo Platform developers:** There is currently no widget type registry for uploading custom widget types. But you can use the generic widget to specify a widget type that you contributed in another plug-in.


- **Built-in Widgets**: Built-in widgets are widgets where you don't have to configure neither the document property mapping, nor the widget-type.
- **Advanced Widgets**:

    - **Container:** The container widget enables to add a visual wrapper around a set of widgets. If you drop a container widget, you will have several options for controlling whether the wrapper should be foldable, folded or not, should have a title, ... Then you will be able, inside the container, to edit a grid with the widgets you want to display.

        <img src="../images/container_properties.png" alt="image" width="350">

    - **Layout:** The layout widget can be used to reference a complete layout definition. All the widgets that were defined in the referenced layout will be displayed where you drop the widget.
    - **Template**: The template widget is the most permissive widget: you choose the property (or properties) to which you want to bind it, you choose the XHTML (JSF Facelet) you want to use, and you can value the properties that your template expect. Custom templates can be uploaded in the [resources](https://docs.hyland.com/access?ft:originId=nuxeo_studio_resources_index) feature. For more information, you can refer to the [documentation about custom widget templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_custom-layout-and-widget-templates_index).


### Configuring Widget Properties

<img src="../images/doc_type_layout_widget_editor.png" alt="image" width="350">

When you dropped a widget, you will be able to configure the properties of your widget, the field mapping, the widget type, as well as some custom properties if you want. Just let your mouse on the question mark icon to see what the property is about.

There are a few important and generic things to know about this screen:

- **Advanced mode configuration**: Enables to display conditionally a field, and to decide whether the data is just displayed or can be edited. Conditions might be user properties, document properties or anything contextual. For more information about the display mode, see the page [How to Control the Display Mode of a Widget](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-control-the-display-mode-of-a-widget_index).
- **Edit properties vs view properties**: If you entered an advanced mode configuration expression, you will have both view and edit tabs for configuring widget properties. Indeed, it is usually not the same options that are to be configured.
- **Widget property override using custom properties**: You can use an EL to configure the built-in properties like "Required", etc., as long as the property you want to use is in context and the expression is valid. You just need to contribute the id of the property and the EL expression you want to use with brackets `#{}`.

### Configuring Widgets of a Complex Property

If the property is complex, you will have to configure several widgets (as there are several sub properties). That's why there is one more icon on the widget representation in the grid:

<img src="../images/complex_property_tab.png" alt="image" width="88">

Clicking on the icon ![image](../images/icon_subwidgets_edit.png), you will be displayed the following screen:

<img src="../images/edit_subwidget.png" alt="image" width="650">

By default, Studio will organize all the sub properties with a simple input text widget or a date, or anything, depending on the sub-property type. But you can re-arrange the widgets, or delete them and pickup again the sub-property on the widgets palette on the right, and also insert some build-in widgets, like a header that produces a separation, or a template widget, etc.

!!! Tip
    Currently, complex properties configuration using [schema](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index) feature limits the complexity at one level. You can go over this limitation by importing your own XSD. The layout editor will know how to handle the multiple levels.


## Edition and View Tabs

Once you configured the form for the creation view, you can do it for the the Edition and View (read-only) modes, following the same instructions than on the Creation Layout tab.
