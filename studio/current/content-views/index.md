---
"ft:title": "Content Views"
"ft:originId": "nuxeo_studio_content-views_index"
---
<!-- source: studio\content-views\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


Content view is the Nuxeo technology used to define a list of documents to display. The Nuxeo Platform uses this technology in these following cases:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Content tab Listing</th>
<th>Search</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/list-view.png" alt="" width="300"></td>
<td><img src="../images/search-tab.png" alt="" width="300"></td>
</tr>
</tbody>
</table>

A Content View is defined by three notions:

- [A query](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-view-query-and-form-tab_index): defines a request on the document repository to express the list of documents to display,
- [A form](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index): lets the user express additional information about the request in your final application (ex: advanced search form, faceted form, post-filtering in content tab),
- [A display result](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-view-results_index): A description of how the listing result is displayed.

Here is how these notions are visible in the Nuxeo Platform interface:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Content tab Listing</th>
<th>Search</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/ed6cdfad-d59e-4ff2-b0fe-c66438841bb6.png" alt="Content View - Content" width="300"></td>
<td><img src="../images/6f67d05d-ebd6-47fe-b38c-3745d52c6ad0.png" alt="Content View - Search tab" width="300"></td>
</tr>
</tbody>
</table>

## Content View Configuration Overview

Each part of the content view definition in Studio is dedicated to configure each notion explained above:

- Query definition:

    <img src="../images/ea36f0ce-04d4-4ef0-af9f-c9a5860aa6fe.png" alt="Content View - Query Definition" width="600">

- Form definition:

    <img src="../images/9f935e93-32c1-4592-9caf-ac0fd698cdbc.png" alt="Content View - Form Definition" width="600">

- Result Display definition:

    <img src="../images/0a8d3dd3-268e-41de-8dc6-9e26efecffea.png" alt="Content View - Results Form" width="600">


Once you defined your content view, you can use it for these following cases:

- as the Content tab of your document type
- in another tab of your document type
- as a search form in the Search tab (from Nuxeo Platform 6.0)
- as a faceted search (before Nuxeo Platform 6.0)
- as an advanced search (before Nuxeo Platform 6.0)

The following pages explain how to configure each part of a content view.

You can also have a look at the [technical documentation about Content Views](https://docs.hyland.com/access?ft:originId=nuxeo_x_FQ4z_index).
