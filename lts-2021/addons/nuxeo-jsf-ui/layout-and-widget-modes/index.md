---
"ft:title": "Layout and Widget Modes"
"ft:originId": "nuxeo_nxdoc_2021_layout-and-widget-modes_index"
---
<!-- source: nxdoc\2021\layout-and-widget-modes\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


Both layouts and widgets have modes, that makes it possible to render the same layout in different use cases, even if some only support a simple "view" mode.

The **layout modes** can be anything although some default modes are included in the application: `create`, `edit`, `view`. Some additional modes are available: `listing`, `search`, `bulkEdit`, `header`, `csv`, `pdf` and `plain`.

The **widget modes** are more restricted and widget types will usually only handle two modes: `edit` and `view`. Some additional modes are available by default: `pdf`, `csv` and `plain` (very close to the `view` mode except it's not supposed to include HTML tags). These additional modes are useful when exporting listings. The widget mode is computed from the layout mode (or from its parent widget mode).

Here is a table of the default mappings:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Layout Mode</th>
<th>Default Widget Mode</th>
</tr>
</thead>
<tbody>
<tr>
<td>create<em>, edit</em>, search<em>, bulkEdit</em></td>
<td>edit</td>
</tr>
<tr>
<td>view<em>, summary</em></td>
<td>view</td>
</tr>
<tr>
<td>csv</td>
<td>csv</td>
</tr>
<tr>
<td>pdf</td>
<td>pdf</td>
</tr>
<tr>
<td>any other value</td>
<td>plain</td>
</tr>
</tbody>
</table>

The pseudo mode `any` is only used in layouts and widgets definitions to set up default values.

It is possible to override this behavior in the [widget definition](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_widget-definitions_index) and state that, for instance, whatever the layout mode, the widget will be in `view` mode. This enables to make the widget display only read-only values. The pseudo-mode `hidden` can also be used in a widget definition to exclude this widget from the layout in a given mode.

It is also possible to use expressions to resolve this mode, for instance the following expression can be used to hide a widget displaying the `dublincore` field named `format` in `view` mode if this property is not filled on the document:

```
<widgetModes>
  <mode value="view">#{empty layoutValue.dc.format?'hidden':'view'}</mode>
</widgetModes>
```

See [Field Binding and Expressions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_field-binding-and-expressions_index) for more information about available expression variables.

**Related pages in current documentation**

- [Layout Definitions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_layout-definitions_index)
- [Widget Definitions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_widget-definitions_index)

**Related pages in Studio documentation**

- [Form Layouts](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index)
