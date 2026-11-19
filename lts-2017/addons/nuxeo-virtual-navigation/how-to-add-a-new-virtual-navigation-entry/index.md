---
"ft:title": "How to Add a New Virtual Navigation Entry"
"ft:originId": "nuxeo_nxdoc_910_how-to-add-a-new-virtual-navigation-entry_index"
---
<!-- source: nxdoc\910\how-to-add-a-new-virtual-navigation-entry\index.html -->

With Nuxeo Studio, you can configure as many virtual navigation views as you need.

Just follow these steps:

1. Make sure you have all the required elements
2. Configure the link and the query
3. Configure the result layout

## Make Sure You Have All the Required Elements

**Required elements**

1. You need a hierarchical vocabulary: you can [configure one using Studio](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-add-a-new-vocabulary_index);
2. You need to have a [document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-define-a-document-type_index) that uses the hierarchical vocabulary for filling the value in one of its forms.
3. In the **Settings** > **Application Definition** menu, make sure the target package Nuxeo JSF UI is checked.

## Configure the Virtual Navigation Query and Link

**To create a new virtual navigation:**

1. Make sure you have **enabled** Virtual Navigation in your **Application Definition**.
2. Unfold the **Listings & Views** menu entry and click on **Virtual Navigations**. The list of existing custom virtual navigations is displayed.
3. Click on the **New** button.
4. Give your new virtual navigation an ID and click on the **Next** button.
5. Fill in the Virtual Navigation configuration (see parameters below).
6. Click on the **Save** button.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Label</td>
<td>The label is displayed the title of the virtual navigation tree, when you click on the corresponding tab.</td>
</tr>
<tr>
<td>Property</td>
<td>It is the filtering property, that must exist in your document typology. First select the schema, then the vocabulary, and so the metadata, that will be used for the match. It can be a single or multi-valued vocabulary.</td>
</tr>
<tr>
<td>Additional query filter</td>
<td>You can use it to add more criteria to the search that will be run when the user clicks on a value in the virtual navigation. You can specify a given type (<code>ecm:primaryType=...</code>) or leverage modification date, or whatever that respects <a href="https://docs.hyland.com/access?ft:originId=nuxeo_glos_nxql_index">NXQL</a> syntax. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nxql_index">here</a> for more information on the NXQL query syntax.</td>
</tr>
<tr>
<td>Vocabularies</td>
<td>Add here as many entries as you want levels in the virtual navigation tree. Even when all the values are in the same vocabulary, whatever the level, you need to reference this vocabulary at each level of the tree.</td>
</tr>
<tr>
<td>Icon</td>
<td>Select the icon that will be displayed on the new virtual navigation tab. You can use icons uploaded in &quot;Resources&quot;.</td>
</tr>
<tr>
<td>Enabled</td>
<td>This property should always be clicked when you contribute a new virtual navigation view. Actually, it is useful when you want to disable an existing one.</td>
</tr>
</tbody>
</table>

## Configure the Result Layout of Your Virtual Navigation

**To configure the virtual navigation**

1. On **Virtual navigation**s, click on **Results** tab.
2. Follow the steps described on the [Customize search layout how to](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-define-a-new-content-view_index).

**Related How-tos**

- [How to Customize the Default Content and Trash Listings](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-customize-the-default-content-and-trash-listings_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-index_index)

**Related Documentation**

- [Content Views](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_content-views_index)
- [Content Views in Studio Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-views_index)
- Custom Page Providers
- [Documents Display Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_documents-display-configuration_index)
- [Default Search](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_910_default-search_index)
