---
"ft:title": "HOWTO: Manage Translations"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-managing-translations_index"
---
<!-- source: nxdoc\2021\web-ui-managing-translations\index.html -->

This how-to will teach you how to manage translations on your application using **Nuxeo Studio**.

## Adding a New Language

Adding translations can easily be done using [Nuxeo Studio Designer](https://docs.hyland.com/access?ft:originId=nuxeo_studio_ui-designer_index):

1. Navigate to the UI / Translations menu.
2. Create a new translation file. It should follow the pattern `messages-{language}.json`, where `language` is a code from Crowdin's list of [supported language codes](https://support.crowdin.com/api/language-codes/).
3. New translation keys can be added inside the file using the following pattern:

```
{
  "label.ui.myApp.myKey1": "my label 1",
  "label.ui.myApp.myKey2": "my label 2"
}
```

Translations keys usually follow a [convention](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-automated-translation-labels_index).

!!! Note
    Web UI uses the same language as the web browser. After adding a translation and having hot-reloaded your project, you may need to force refresh the page to force the translation files to be reloaded.


Whenever possible, Nuxeo Studio helps managing translations by generating translation keys and their label on your behalf. Some labels are generated explicitly when you save your configuration (e.g. schema properties), some are generated only if you do not add a translation key by yourself (e.g. document type names), and others have to be handled manually. Below is a breakdown of how they work together.

## Explicit Translation Generation

When saving configuration in the following screens, Nuxeo Studio will generate an entry for these items in every translation file existing in Nuxeo Studio Designer.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Screen</th>
<th>Item</th>
<th>Translation Key</th>
<th>Value</th>
</tr>
</thead>
<tbody>
<tr>
<td>Schemas</td>
<td>Schema properties</td>
<td><code>label.ui.schema.${schema_prefix}.${property_name}</code></td>
<td>Property name in human readable format</td>
</tr>
<tr>
<td>Schemas</td>
<td>Schema properties (complex)</td>
<td><code>label.ui.schema.${schema_prefix}.${complex_property_name}.${sub_property_name}</code></td>
<td>Property name in human readable format</td>
</tr>
<tr>
<td>Page Providers</td>
<td>Predicates</td>
<td><code>label.ui.predicate.${predicateKey}</code></td>
<td>Predicate id in human readable format</td>
</tr>
<tr>
<td>Page Providers</td>
<td>Aggregates</td>
<td><code>label.ui.aggregate.${key}</code></td>
<td>Aggregate id in human readable format</td>
</tr>
<tr>
<td>Page Providers</td>
<td>Quick Filters</td>
<td><code>ui.label.quickFilters.${key}</code></td>
<td>Quick filter name in human readable format</td>
</tr>
<tr>
<td>Workflow</td>
<td>Workflow Variables</td>
<td><code>label.ui.workflow.${schema_prefix}.${property_name}</code></td>
<td>Property name in human readable format</td>
</tr>
<tr>
<td>Workflow</td>
<td>Node Variables</td>
<td><code>label.ui.workflow.${schema_prefix}.${property_name}</code></td>
<td>Property name in human readable format</td>
</tr>
</tbody>
</table>

If you rename or delete these configuration items, Studio will keep the existing translation keys. Make sure to clean them up if needed!

## Implicit Translation Generation

Some Web UI components expect a key with a specific convention to translate labels. For example, the translation key for your document types has to be `label.document.type.${name}`.

In this particular case, you can provide the `"label.document.type.mydoctype": "My Document Type"` entry in your translation files to define a specific label for the end user. Otherwise, Nuxeo Studio will generate a default one when you download your package (i.e. when using hot reload, retrieving the Studio configuration as a dependency, or manually downloading it), using the document type label configured as a label.

## No Translation Generation

In other cases, Nuxeo Studio cannot generate a translation automatically. You can usually define a translation key in the dedicated label field, and add the corresponding entry in your translation files. We recommend following our [naming convention](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-automated-translation-labels_index) as a good practice whenever possible.
