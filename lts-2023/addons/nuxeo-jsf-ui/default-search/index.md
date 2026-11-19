---
"ft:title": "Default Search"
"ft:originId": "nuxeo_nxdoc_2023_default-search_index"
---
<!-- source: nxdoc\2023\default-search\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


The default search enables you to search a document using documents metadata. You can for instance select metadata of the searched document or the date of specific events such as publication, creation.

The default search leverages Elasticsearch to provide a quicker and more efficient search. The search form uses [Elasticsearch aggregates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-configure-a-search-filter-with-facets-and-other-aggregates_index) for most fields: aggregate fields values are filtered so as to display only relevant values and show the count of matching documents for each value.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/default-search/search-tab.png" alt="image" width="600"> -->

The default search form offers several search criteria, that you can associate to define your search and find documents. Search results use the [thumbnail view](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_browsing-content_index) by default. Clicking on a document thumbnail shows its main information pop-up. You can browse to the previous and next documents from that view.

When you associate different criteria, the query is built following this principle:

```
SELECT * FROM Document WHERE (criterion1 = value1 OR criterion1 = value2) AND (criterion2 = valueA OR criterion2 = valueB) AND criterion 3 = something
```

**To search documents using detailed criteria:**

1. Click on the **Search** tab.
2. Fill in the form with your criteria and if needed click on the **Filter** button.

**Notes about default search fields:**

- **Collections**, **Tags** and **Text search** do not rely on Elasticsearch aggregates. So they are not pre-filtered depending on already selected search criteria and do not trigger the query.
- **Path**: The tree displayed is not pre-filtered depending on already selected search criteria, you are always displayed the whole tree (depending on your access rights).
- **Size**: Folderish documents such as workspaces and folders have a 0 Kb size, whatever their content.

**More in User Documentation**

- [Searching the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_searching-the-nuxeo-platform_index)
- [Browsing Content](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_browsing-content_index)
- [Quick Search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_quick-search_index)
- [Saved Searches](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_saved-searches_index)

**Want to know more?**

- [Indexing and Querying How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_indexing-and-querying-how-to-index_index)
- [Indexing and Query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_indexing-and-query_index)
- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_full-text-queries_index)
