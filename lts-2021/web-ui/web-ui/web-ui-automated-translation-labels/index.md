---
"ft:title": "Translation Label Conventions"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-automated-translation-labels_index"
---
<!-- source: nxdoc\2021\web-ui-automated-translation-labels\index.html -->

!!! Tip
    Adding translation can be done easily using [Nuxeo Studio Designer](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-managing-translations_index).


!!! Note
    Web UI uses the same language as the web browser. After adding a translation and having hot-reloaded your project, you may need to force refresh the page to force the translation files to be reloaded.


## Label Conventions

Within the following examples, the `${...}` notation indicates the part of the translation key that should be replaced with the name, type, or other value indicated.

For example, `exportButton.${name}` for the `pdfRendition` export would be:

```
{
  "exportButton.pdfRendition": "PDF Rendition"
}
```

### Documents / Workflow

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>label.document.type.${name}</code></td>
<td>Friendly name for a Document type. <code>name</code> must be lower case.</td>
</tr>
<tr>
<td><code>label.ui.state.${name}</code></td>
<td>Friendly name for Document state. Defaults to the state <code>name</code>.</td>
</tr>
<tr>
<td><code>diffObject.property.label.${property}</code></td>
<td>Label for diff <code>property</code>, defaults to document property name.*,Events</td>
</tr>
<tr>
<td><code>activity.${event}</code></td>
<td>Label for document activity with <code>event</code> name, also applies to audit history listing.</td>
</tr>
<tr>
<td><code>mimetype.${value}</code></td>
<td>Friendly label for system MIME types (<code>value</code> is the raw MIME type - e.g., <code>application/pdf</code>).</td>
</tr>
<tr>
<td><code>tasks.${action}</code></td>
<td>The task <code>action</code> button label.</td>
</tr>
</tbody>
</table>

### Search / Export

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>app.title.search.${name}</code></td>
<td>Page title for search <code>name</code>.</td>
</tr>
<tr>
<td><code>ui.label.quickFilters.${name}</code></td>
<td>Search quick filter <code>name</code>.</td>
</tr>
<tr>
<td><code>label.ui.aggregate.${key}</code></td>
<td>Search page provider aggregate <code>key</code>.</td>
</tr>
<tr>
<td><code>searchResults.highlight.field.${name}</code></td>
<td>Label for search results field <code>name</code>.</td>
</tr>
<tr>
<td><code>displayModeButton.display.${name}</code></td>
<td>The <code>name</code> of the search display mode.</td>
</tr>
</tbody>
</table>

### Template Rendering

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>templateRenderingPage.processor.${name}</code></td>
<td>Label for the processor&#x27;s <code>name</code>.</td>
</tr>
<tr>
<td><code>templateRenderingPage.outputFormat.${format}</code></td>
<td>Label for the output <code>format</code>.</td>
</tr>
<tr>
<td><code>templateRenderingPage.paramType.${type}</code></td>
<td>Label for the parameter&#x27;s <code>type</code>.</td>
</tr>
<tr>
<td><code>templateRenderingPage.paramType.content.${type}</code></td>
<td>Label for the content <code>type</code>.</td>
</tr>
</tbody>
</table>

### Miscellaneous

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>admin.ai.export.${name}</code></td>
<td>Export for AI field <code>name</code>.</td>
</tr>
<tr>
<td><code>app.title.${page}</code></td>
<td>The title of the page, based on the page <code>name</code>.</td>
</tr>
<tr>
<td><code>error.${code}</code></td>
<td>HTTP error or status <code>code</code> (e.g., 200, 404, 500).</td>
</tr>
<tr>
<td><code>exportButton.${name}</code></td>
<td>Export rendition <code>name</code>.</td>
</tr>
<tr>
<td><code>themes.${name}</code></td>
<td>The <code>name</code> of the theme.</td>
</tr>
</tbody>
</table>

### Vocabularies

As opposed to other UI translations, Vocabularies are translated on the server side and need to be stored in a different place. When using Nuxeo Studio, entries can be added directly into your Studio Designer json files as usual, and Nuxeo Studio will handle the rest. This allows you to centralize all your translations.

If you are adding them in your Java project however, remember that entry values must be added to the `messages_${lang}_${country}.properties` file in order to be translated on the client side. This allows the vocabulary REST endpoints to provide the appropriate translation for headless clients.

- `label.directories.${vocabularyName}.${entryLabel}`: Specify the translation for a vocabulary entry with vocabularyName and entryLabel.
