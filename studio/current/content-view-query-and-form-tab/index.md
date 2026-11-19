---
"ft:title": "Content View - Query and Form Tab"
"ft:originId": "nuxeo_studio_content-view-query-and-form-tab_index"
---
<!-- source: studio\content-view-query-and-form-tab\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


This page explains the Query & Form tab in the content view definition.

This tab lets you define:

- The usability of the content view in local configuration
- the filtering UI proposed to the end user
- Some advanced configuration about filtering

## Pre-Requisites

Select the Nuxeo JSF UI target package in your [Application Definition](https://docs.hyland.com/access?ft:originId=nuxeo_studio_application-definition_index) for the Content View feature to be available.

## Default Filtering Definition

This section explains the following elements of the Query & Form tab:

<img src="../images/Studio-content-view-query-definition.png" alt="image" width="600">

Here are the fields you can play with:

- **Use Elasticsearch index**: Lets you use the Elasticsearch aggregates
- **Query filter**: Lets you manage where clauses (filtering expression) applied by default
- **Query parameters:** Lets you set dynamic expressions in your default where clauses
- **Default sort:** Lets you set the default sort applied to the result list

### Use Elasticsearch index

Starting from Nuxeo Platform 6.0, Elasticsearch is embedded in the platform. Check this box to be able to use the Elasticsearch aggregates widgets in the form definition.

A new advanced option is available: Generate Usage Statistics. It enables to include the current content view into account in the search statistics available from the **Admin** > **Activity** > **Search Analytics** tab. This option is available starting from Nuxeo Platform LTS 2015.

### Query Filter Field

Defining the query lets you define the list of documents you want to show in your content view if no information is set by the Nuxeo user.

The Nuxeo query system is based on our NXQL technology, which is very similar to SQL query expression. For those who know SQL, using NXQL will be very easy. For those who are not familiar with SQL, you can read [the NXQL dedicated documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index) and look at [some NXQL examples](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index).

You don't have to specify the `SELECT * FROM Document` part of the request that is automatically managed by the content view. If the **Query filter** field is empty, then there is no restriction. So it displays **all** documents, including:

- Deleted documents,
- Versioned documents,
- Technical Documents normally hidden from end users,
- etc.

By default, Nuxeo Studio fills this field to filter out:

- documents marked as hidden in navigation (`ecm:mixinType != 'HiddenInNavigation'`)
- documents that are not archived versions (`ecm:isCheckedInVersion = 0`)
- and documents that are deleted (`ecm:currentLifeCycleState != 'deleted'`)

You can change or remove these filter clauses if you wish.

By default, this field is limited to static filtering (specific document type, specific date, specific lifecycle state, etc.). If you want the content view filter to be based on the context of execution, you can set some "where" clauses to apply by default to the result list. See the next section.

### Query Parameters Field

The **Query Filter** field enables you to express the "where" clauses of your content view filter. The **query parameters** field lets you define a "where" clause based on the execution context. For instance:

- The current date (for instance documents issued before today)
- The user that displays the content view (documents created by the current user or to which the current user has contributed)
- The currently displayed document (its document children, descendants or documents linked to the current document)

To express a dynamic expression:

1. Write your where clause in the **Query Filter** field but with a question mark as the right value (for instance `ecm:parentId = ?`),
2. Define the dynamic value in the **query parameters** field.

Here are some examples.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Query filter</th>
<th>Query parameter</th>
</tr>
</thead>
<tbody>
<tr>
<td>Keeping the documents created by the current user</td>
<td><code>dc:creator = ?</code></td>
<td><code>#{currentUser.name}</code></td>
</tr>
<tr>
<td>Keeping the children documents of the currently displayed document</td>
<td><code>ecm:parentId = ?</code></td>
<td><code>#{currentDocument.id}</code></td>
</tr>
<tr>
<td>Keeping the descendant of the currently displayed document Note that this request is less efficient than the previous one.</td>
<td><code>ecm:path STARTSWITH ?</code></td>
<td><code>#{currentDocument.path}</code></td>
</tr>
<tr>
<td>Keeping documents issued before today</td>
<td><code>dc:issued &lt; ?</code></td>
<td><code>#{currentDate.toString()}</code></td>
</tr>
</tbody>
</table>

When your query filter has several `?` parameters, you must add the query parameters in the same order as the criteria in the query filter.

<img src="../images/STUDIO-query-filter.png" alt="image" width="600">

More information on NXQL and examples are available on the [dedicated page in the developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index).

Note to people familiar with Nuxeo products customization: The syntax that is to be used in those parameters is the same EL syntax as the one used in XHTML files. You have access to the SEAM context. Other sample expressions:

- `#{currentDate.toString()}`: that can be used with date properties, like `dc:created > DATE ?`
- `#{currentDocument.dc.rights}`
- `#{empty currentDocument.getProperty("dublincore","subjects") ? '%' : currentDocument.getProperty( ("dublincore","subjects" )}` for multivalued property

### Default Sort Field

The **Default Sort** field lets you express the default sorting applied to the results list. The end user can choose the sorting in the UI based on column actions. If you want more information about that look [the Result tab documentation](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-view-results_index).

<img src="../images/b1bd3693-691e-45d7-a228-3853df41e2ff.png" alt="Default Sorting Configuration" width="500">

You can sort through:

- A field of the listed documents,
- A property of the listed documents (lifecycle state, lock date, lock owner, etc.).

**To sort through a field:**

1. Click on the **Add** button.
2. In the first drop down list, select the [schema](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index) in which the field is defined.
3. In the second drop down list, select the field.
4. Check the box **Sort ascending** box if you want ascending sorting (alphabetical, chronological, etc.).

**To sort through a property:**

1. Click on the **Add** button.
2. In the first drop down list, select system.
3. In the second drop down list, select the property.
4. Check the box **Sort ascending** box if you want ascending sorting (alphabetical, chronological, etc.).

If you want to sort through multiple criteria, just repeat the steps above for each criterion.

## Flags

This section explains the flags section and what the different flags enable.

- **Search content view**: Since Nuxeo Platform 6.0. Enables to have your content view available in Search tab drop down list. Selecting this flag makes the Search layout required so as to have a search form displayed in the Search tab. It also adds a tab Enablement on the content view in Studio to define when the content view should be available in the Search tab.
- **Document content**: Enables to use your content view on a custom tab, or to have it available in the [local configuration of a workspace](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_local-configuration_index).
- **DAM**: Enables to display the content view in the DAM tab. Since Nuxeo Platform 6.0, the flag is available when you select the target package Nuxeo DAM Compat.
- **Faceted search**: Since Nuxeo Platform 5.7. Enables to display the content view in the Faceted search tab and have it available in the [local search configuration of a workspace](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_local-configuration_index). Since Nuxeo Platform 6.0, this flag is available when you select the target package Faceted search.
- **Advanced search**: Enables to have the content view available in the [local search configuration of a workspace](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_local-configuration_index). Since Nuxeo Platform 6.0, this flag is not available anymore. You should use the Search content view flag instead.

<img src="../images/b7b6982c-3c98-4e6f-a6b7-7916b98f1386.png" alt="Flag Zone" width="350">

!!! Tip
    Check out the page [Specific Upgrade Instructions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_specific-upgrade-instructions_index) migrate your content views to Nuxeo Platform 6.0.


## Search Layout

This section is focused on the search layout definition:

<img src="../images/1d078664-1126-4d0f-b1b9-f5f70132b6cf.png" alt="Search Layout Fragment" width="600">

This is where you define the form, by drag and dropping widgets from the right panel into the form.
