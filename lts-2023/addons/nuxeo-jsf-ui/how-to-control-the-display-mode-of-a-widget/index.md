---
"ft:title": "HOWTO: Control the Display Mode of a Widget - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-control-the-display-mode-of-a-widget_index"
---
<!-- source: nxdoc\2023\how-to-control-the-display-mode-of-a-widget\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


It is a very frequent requirement to be able to control the display mode of a widget depending on some conditions such as the lifecycle state of the document, or the groups a user belongs to. Nuxeo Studio enables you to leverage the power of the Nuxeo Layout service and to implement your requirements using an expression when you configure your widget.

For instance, when you are editing a document layout, whether it is the creation, edition or view layout, if you edit the widgets you dropped on the layout, you will see the "Advanced mode configuration" section.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-control-the-display-mode-of-a-widget/STUDIO-2.1_widget_editor.png" alt="image" width="350"> -->

!!! Tip
    Make sure that the Nuxeo JSF UI target package is checked in your project's Application Definition to get all the needed features in Nuxeo Studio.


1. Unfold the option by clicking on the black arrow,

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-control-the-display-mode-of-a-widget/screenshot_2011-01-11_09.01.44.png" alt="image" width="450"> -->

2. Fill the text area with an expression that will control the display of your widget. Here are some samples:

- `#{layoutValue.currentLifeCycleState =='approved' && currentUser.model.user.company == 'Nuxeo'?'edit':'hidden'}` This expression says that the field will be invisible unless the document is in state "approved" and the company of the user is "Nuxeo". In that case it will be editable.
- `#{currentUser.isMemberOf('quality_managers') && (layoutValue.dc.nature=='procedure'||layoutValue.dc.nature=='decree')?'edit':'view'}` This expression says that the field will be editable only for people from group quality_managers and only if the document is a decree or a procedure. Otherwise, value is just viewable.
- `#{nxd:hasPermission(layoutValue, 'Editorial')?'edit':'view'}` This expression says that the widget will be editable only for users having the Editorial permission.

You can also see the [reference documentation on layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layout-and-widget-definitions_index), more specifically the [EL expressions in layouts and widgets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layout-and-widget-definitions_index) section.

**Related How-Tos**

- [How to Set a Default Date on a Field at Document Creation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-set-a-default-date-on-a-field-at-document-creation_index)
- [Customize the Versioning and Comment Widget](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-customize-the-versioning-and-comment-widget-on-document-edit-form_index)
- [How to Add a JSF Form Validation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-a-jsf-form-validation_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [JSF UI Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_jsf-ui-framework_index)
- [Form Layouts in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index)
- [Layout and Widgets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layouts-and-widgets-forms-listings-grids_index)
- [Widget Definitions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_widget-definitions_index)
