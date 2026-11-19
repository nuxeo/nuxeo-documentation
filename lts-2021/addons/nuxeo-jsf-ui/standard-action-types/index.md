---
"ft:title": "Standard Action Types"
"ft:originId": "nuxeo_nxdoc_2021_standard-action-types_index"
---
<!-- source: nxdoc\2021\standard-action-types\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


A series of action types is available for the most basic uses cases.

## link

Link actions display a command link, and can be ajaxified or not.

View online reference: [http://showcase.nuxeo.com/nuxeo/layoutDemo/linkAction](http://showcase.nuxeo.com/nuxeo/layoutDemo/linkAction)

## bare_link

Bare link actions display links to external URLs.

View online reference: [http://showcase.nuxeo.com/nuxeo/layoutDemo/bare_linkAction](http://showcase.nuxeo.com/nuxeo/layoutDemo/bare_linkAction)

## fancybox

Fancybox actions open a FancyBox (aka modal panel) when the button is clicked. The fancybox content can either be a XHTML template fragment, or a complete iframe.

Note that fancybox actions cannot currently be used as form actions (e.g present forms that can be submitted inside another form) as nested sub-forms are not supported.

When referencing a XHTML template via the `include` property, if this template holds a form, it should be using the variable `fancyboxFormId` as its form id for the fancybox to be reopened on validation errors.

The bulk edit action can be taken as an example, see the [action "CURRENT_SELECTION_EDIT" registration](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewContribution/org.nuxeo.ecm.platform.actions--actions) and [referenced template](https://github.com/nuxeo/nuxeo-jsf/blob/master/nuxeo-platform-webapp-base/src/main/resources/web/nuxeo.war/incl/bulk_edit_box.xhtml).

View online reference: [http://showcase.nuxeo.com/nuxeo/layoutDemo/fancyboxAction](http://showcase.nuxeo.com/nuxeo/layoutDemo/fancyboxAction)

## rest_document_link

Rest document link actions display a link to a given document view. These actions are used to display document tabs, as they can reference a tab to be marked as currently selected.

View online reference: [http://showcase.nuxeo.com/nuxeo/layoutDemo/rest_document_linkAction](http://showcase.nuxeo.com/nuxeo/layoutDemo/rest_document_linkAction)

## main_tab

Main tab actions display a link to a given module/application, for instance "Home", "Document Management" or "Admin Center".

These actions are not really tabs, because the content of the "tab" depends on the view, not on the corresponding action configuration. They use a specific action type to resolve specific [Navigation URLs](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_navigation-urls_index) and current document restoration depending on the module/application.

View online reference: [http://showcase.nuxeo.com/nuxeo/layoutDemo/main_tabAction](http://showcase.nuxeo.com/nuxeo/layoutDemo/main_tabAction)

## widget

Widget actions are mainly useful when building [incremental layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_incremental-layouts-and-actions_index): they allow to display a given widget (on a summary page for instance) depending on action filters and orders configuration (for a given [category of actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_actions-display_index)).

View online reference: [http://showcase.nuxeo.com/nuxeo/layoutDemo/widgetAction](http://showcase.nuxeo.com/nuxeo/layoutDemo/widgetAction)

## template

Template actions are useful to display a custom content freely. For instance, they're used to display the search box on the top right corner.

View online reference: [http://showcase.nuxeo.com/nuxeo/layoutDemo/templateAction](http://showcase.nuxeo.com/nuxeo/layoutDemo/templateAction)

**Related pages in this documentation**

*[Actions Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_actions-overview_index)* [Custom Action Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_custom-action-types_index) *[How to Add a Button in the JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-add-a-button-in-the-jsf-ui_index)*

**Related pages in Studio documentation**

[User Actions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions_index)

- [User actions categories](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions-categories_index)
