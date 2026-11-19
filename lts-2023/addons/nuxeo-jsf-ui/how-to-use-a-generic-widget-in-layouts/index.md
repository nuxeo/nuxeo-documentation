---
"ft:title": "HOWTO: Use a Generic Widget in Layouts - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-use-a-generic-widget-in-layouts_index"
---
<!-- source: nxdoc\2023\how-to-use-a-generic-widget-in-layouts\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The Nuxeo Platform framework and its "Layout" module offers many widget types. Some are exposed directly in Studio interface, but some are not. If you want to use one of those existing widgets in Studio when editing a layout, you should drop a *generic widget* from the "Advanced Widgets" category on the right, as in the screenshot below:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-use-a-generic-widget-in-layouts/screenshot_2011-12-02_18.39.20.png" alt="image" width="200"> -->

!!! Tip
    Make sure that the Nuxeo JSF UI target package is checked in your project's Application Definition to get all the needed features in Nuxeo Studio.


You should then fill the proper type attribute in widget configuration screen (among the existing one or by giving the id of the one you target) and the widget properties in the *Custom properties* section.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-use-a-generic-widget-in-layouts/screenshot_2011-12-02_18.43.22.png" alt="image" width="400"> -->

!!! Tip
    **Binding Fields from the document to the widget:**

    Let's say that the widget needs to be linked to the metadata description from the schema `dublincore` (prefix dc), you can click on **Add** next to "Fields" and enter the field but syntax will differ whether you are on a form layout or a table layout.

    - Form Layout: `dc:description`
    - Table Layout: `data.dc.description`


**Related How-Tos**

- [How to Set a Default Date on a Field at Document Creation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-set-a-default-date-on-a-field-at-document-creation_index)
- [Customize the Versioning and Comment Widget](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-customize-the-versioning-and-comment-widget-on-document-edit-form_index)
- [How to Add a JSF Form Validation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-a-jsf-form-validation_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

[JSF UI Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_jsf-ui-framework_index)

[Form Layouts in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index)

[Layout and Widgets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layouts-and-widgets-forms-listings-grids_index)

[Widget Definitions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_widget-definitions_index)
