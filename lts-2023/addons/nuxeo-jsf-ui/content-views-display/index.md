---
"ft:title": "Content Views Display"
"ft:originId": "nuxeo_nxdoc_2023_content-views-display_index"
---
<!-- source: nxdoc\2023\content-views-display\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


This chapter presents how content views are displayed on a page.

Here is a typical content view display:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/content-views-display/cv_display.png" alt="Typical Content View Display" title="Typical Content View Display" width="600"> -->

## Content View Widget Type Definition

From Studio, the easiest way to render a content view is to insert the [Content View Widget Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_tab-designer-widget-types_index) in a tab.

## Content View Actions Definition

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/content-views-display/cv_actions.png" alt="image" width="600"> -->

Content view actions are visible on the top right corner. Since 6.0, these actions use the category `CONTENT_VIEW_ACTIONS`.

By default, some filters apply to these actions. These filters have access to the [Seam/JSF context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_filters-and-access-controls_index), and they also have access to the additional variable `contentView`, representing the current content view instance being displayed.

This allows to use expressions like `#{contentView.showRefreshCommand}` or `#{contentView.currentResultLayout.showCSVExport}`, but additional variables have also been added to the context, to help filtering on rendering information coming from a content view widget configuration, for instance. Default filters usually use this variable if defined, and fallback on the content view configuration if not.

Here is the list of the default actions:

- `selectContentViewPageSize` displays the selector presenting the number of elements per page, variable `showPageSizeSelector` is available to control its filter, defaulting to condition `#{nxu:test(empty showPageSizeSelector, contentView.showPageSizeSelector, showPageSizeSelector)}`, for instance)
- `selectContentViewResultLayout` displays links to alternative listing presentations of results,
- `refreshContentView` displays a link to refresh the content view, keeping filtering and other presentation criteria, variable `showRefreshCommand` is available in context,
- `contentViewCSVExport` displays a link to the CSV export, variable `showCSVExport` is available in context,
- `contentViewPDFExport` displays a link to the PDF export, variable `showPDFExport` is available in context,
- `contentViewRSSExport` displays a link to the RSS export, variable `showSyndicationLinks` is available in context,
- `contentViewATOMExport` displays a links to the ATOM export, variable `showSyndicationLinks` is available in context,
- `contentViewEditColumns` opens a fancybox to select visible columns, variable `showEditColumns` is available in context,
- `contentViewEditRows` opens a fancybox to select visible rows (similar to the previous action, but using a different wording when listed data is not presenting columns, for instance thumbnail listings), variable `showEditRows` is available in context,

If you'd like to disable or override these actions behaviour, please read [the chapter explaining how to redefine an action](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_actions-overview_index).

You should make sure to add the following requirement to your extension point contribution to ensure proper override:

```
<require>org.nuxeo.ecm.platform.contentview.jsf.actions</require>
```

Most of the original contributions are declared in [https://github.com/nuxeo/nuxeo-jsf/blob/master/nuxeo-platform-contentview-jsf/src/main/resources/OSGI-INF/actions-contrib.xml](https://github.com/nuxeo/nuxeo-jsf/blob/master/nuxeo-platform-contentview-jsf/src/main/resources/OSGI-INF/actions-contrib.xml).

Actions are displayed using a [Toolbar Actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_tab-designer-widget-types_index) widget, allowing to use [any action type (including fancy boxes)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_standard-action-types_index).

## Content View Selection Actions Definition

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/content-views-display/cv_selection_actions.png" alt="image" width="600"> -->

Content view selection actions are displayed on the bottom left corner. The default category used is `CURRENT_SELECTION_LIST` but [this can be configured on the content view](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-views_index).

Selection actions rely on a [selection list](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-views_index) to retrieve the list of checked documents. The default list is named `CURRENT_SELECTION`, default actions will rely on it.

These filters have access to the [Seam/JSF context](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_filters-and-access-controls_index), and they also have access to the additional variable `contentView`, representing the current content view instance being displayed, as well as `selectedDocuments`, corresponding to the list of selected documents.

If you'd like to disable or override these actions behaviour, please read [the chapter explaining how to redefine an action](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_actions-overview_index). Using the UI development mode can help you find the action identifier for easier override.

These actions display allows to use [any action type (including fancy boxes)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_standard-action-types_index).

## Advanced Display

To handle document content views categories, rendering is done using methods set on generic Seam components:

- [`contentViewActions`](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/viewSeamComponent/seam:contentViewActions) (`org.nuxeo.ecm.webapp.contentbrowser.ContentViewActions`)
- [`documentContentViewActions`](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/viewSeamComponent/seam:documentContentViewActions) (`org.nuxeo.ecm.webapp.contentbrowser.DocumentContentViewActions`)

A typical usage of content views, to render the results, would be:

```
<nxu:set var="contentViewName" value="my_content_view_name">

  <ui:decorate template="/incl/content_view.xhtml" />

</nxu:set>
```

The template `/incl/content_view.xhtml` handles generic rendering of the given content view (content view title, pagination, result layout selection, list rendering, actions rendering) . It inserts names region that can be overridden when using the `ui:decorate` tag.

The current version of this template is here: [https://github.com/nuxeo/nuxeo-jsf/blob/master/nuxeo-platform-webapp-base/src/main/resources/web/nuxeo.war/incl/content_view.xhtml](https://github.com/nuxeo/nuxeo-jsf/blob/master/nuxeo-platform-webapp-base/src/main/resources/web/nuxeo.war/incl/content_view.xhtml).

It is not recommended to override this template for better maintenance, but it might be useful to override one of its sub-templates if this cannot be handled by action configuration override.

Here is the sample rendering of the search form defined on a content view named "document_content_filter":

```
<nxu:set var="contentView"
  value="#{contentViewActions.getContentViewWithProvider('document_content_filter')}"
  cache="true">
  <c:if test="#{contentView != null}">
    <nxl:layout name="#{contentView.searchLayout.name}" mode="edit"
      value="#{contentView.searchDocumentModel}" />
  </c:if>
</nxu:set>
```

Here is a typical way of refreshing or resetting a provider named "advanced_search" from the interface:

```
<div>
  <h:commandButton value="#{messages['command.search']}"
    action="search_results_advanced"
    styleClass="button">
    <nxu:actionListenerMethod value="#{contentViewActions.refresh('advanced_search')}" />
  </h:commandButton>
  <h:commandButton value="#{messages['command.clearSearch']}"
    action="#{contentViewActions.reset('advanced_search')}"
    immediate="true"
    styleClass="button" />
</div>
```

**Related Documentation**

*[Content Views](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-views_index)* [Content View How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-view-how-to-index_index) *Custom Page Providers*

**Other Related Documentation**

[Content View](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-views_index) (Studio)

- [Tabs](https://docs.hyland.com/access?ft:originId=nuxeo_studio_tabs_index) (Studio)
