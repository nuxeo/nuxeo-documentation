---
"ft:title": "Layout and Widget Display"
"ft:originId": "nuxeo_nxdoc_810_layout-and-widget-display_index"
---
<!-- source: nxdoc\810\layout-and-widget-display\index.html -->

Layouts can be displayed thanks to a series a JSF tags that will query the web layout service to get the layout definition and build it for a given mode.

The more common way to display a given layout for a document is to use the [`nxl:layout` tag](http://community.nuxeo.com/api/nuxeo/7.1/tlddoc/nxl/layout.html):

```
<div xmlns:nxl="http://nuxeo.org/nxforms/layout">
  <nxl:layout name="heading" mode="view" value="#{currentDocument}" />
</div>
```

Layouts that are referenced on a document type definition can use other helper tags, see the [corresponding documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_document-layouts_index).

!!! Note
    You can include a layout in a `dataTable` tag, but cannot make its mode depend on the iteration variable. If you need to do so, recommendation is to use the `c:forEach` tag and handle all the

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>... tags by yourself.   For instance, here is a sample display of a listing layout. The layout template is configured to display table rows. It will display header rows when the parameter <code>showListingHeader</code> is true. <code>&lt;table class=&quot;dataOutput&quot;&gt;
      &lt;c:forEach var=&quot;row&quot; items=&quot;#{documents.rows}&quot; varStatus=&quot;layoutListingStatus&quot;&gt;
        &lt;c:set var=&quot;showListingHeader&quot; value=&quot;#{layoutListingStatus.index == 0}&quot; /&gt;
        &lt;nxl:layout name=&quot;#{layoutName}&quot; value=&quot;#{row}&quot; mode=&quot;view&quot;
          selectedColumns=&quot;#{selectedResultLayoutColumns}&quot; /&gt;
      &lt;/c:forEach&gt;
    &lt;/table&gt;</code> Some other advanced tags make it possible to display a global widget for instance, or even to create a widget from scratch by specifying its definition using the tag attributes. Here is a sample usage of the <a href="http://community.nuxeo.com/api/nuxeo/7.1/tlddoc/nxl/widget.html"><code>nxl:widget</code> tag</a>: <code>&lt;nxl:widget name=&quot;widgetName&quot; mode=&quot;#{myMode}&quot; value=&quot;#{myObject}&quot; required=&quot;true&quot; /&gt;</code> Here is a sample usage of the <a href="http://community.nuxeo.com/api/nuxeo/7.1/tlddoc/nxl/widgetType.html"><code>nxl:widgetType</code> tag</a> (creating a widget definition on the fly): <code>&lt;nxl:widgetType name=&quot;text&quot; mode=&quot;#{myMode}&quot; value=&quot;#{myText}&quot; required=&quot;true&quot; /&gt;</code> Please refer to the tag library documentation available at <a href="http://community.nuxeo.com/api/nuxeo/8.10/tlddoc/nxl/tld-summary.html">http://community.nuxeo.com/api/nuxeo/8.10/tlddoc/nxl/tld-summary.html</a>.  Related sections in this documentation<em><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_layout-and-widget-definitions_index">Layout and Widget Definitions</a></em> <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_layout-and-widget-modes_index">Layout and Widget Modes</a> <em><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_custom-layout-and-widget-templates_index">Custom Layout and Widget Templates</a></em>  Related section in Studio documentation <a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index">Form Layouts</a> <ul><li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_tabs_index">Tabs</a></li></ul>       <ul><li>Documentation versions</li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_layout-and-widget-display_index">LTS 2025</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layout-and-widget-display_index">LTS 2023</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_layout-and-widget-display_index">LTS 2021</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_layout-and-widget-display_index">LTS 2019</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_layout-and-widget-display_index">LTS 2017</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_layout-and-widget-display_index">LTS 2016</a></li></ul></th>
    </tr>
    </thead>
    </table>
