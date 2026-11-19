---
"ft:title": "How to Make a Page Provider or Content View Query Elasticsearch Index"
"ft:originId": "nuxeo_nxdoc_910_how-to-make-a-page-provider-or-content-view-query-elasticsearch-index_index"
---
<!-- source: nxdoc\910\how-to-make-a-page-provider-or-content-view-query-elasticsearch-index\index.html -->

When [configuring a content view](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-view-query-and-form-tab_index) in Nuxeo Studio, you can make it query Elasticsearch instead of the Core API. This may be interesting for performance/scalability reasons as well as for enabling aggregates support. This page lists the required steps:

## Overriding an Existing Page Provider

See in `nuxeo.conf` the property "`elasticsearch.override.pageproviders`". Uncomment it and pickup some of the mentioned page providers.

```
elasticsearch.override.pageproviders=default_search,document_content,section_content,document_content,tree_children,default_document_suggestion,simple_search,advanced_search,nxql_search,DEFAULT_DOCUMENT_SUGGESTION
```

You can view the list of the Page Providers in the Admin Center/Elasticsearch/Page Provider tab, the `CoreQueryDocumentPageProvider` listed in blue can be overridden by Elasticsearch.

!!! Note
    This requires to have the JSF UI addon installed on your server.


## Configuring a New Content View (and underlying Page Provider) With Nuxeo Studio

1. In Studio, on the content view, on the query & form tab, check "Use Elasticsearch index" and Save.

    <!-- <img src="https://doc.nuxeo.com/assets/studio/910/content-views/Studio-content-view-query-definition.png" alt="image" width="600"> -->

2. [Deploy your Nuxeo Studio project](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index). You are done!

!!! Note
    Elasticsearch indexing is "eventually consistent". This means that depending on your indexing server charge, you may have a small delay before Elasticsearch returns the latest content update/create/delete.


Extract from the course [What's New in Nuxeo Platform 2015](https://university.hyland.com/courses/e4071) on [Hyland University](https://university.hyland.com)

**Other pages about Elasticsearch**

- [Moving Load from Database to Elasticsearch](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_moving-load-from-database-to-elasticsearch_index)
- [Elasticsearch Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_elasticsearch-setup_index)
- [Elasticsearch Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_elasticsearch-indexing-logic_index)
- [Configuring the Elasticsearch Mapping](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_configuring-the-elasticsearch-mapping_index)

**Indexing related pages**

- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_full-text-queries_index)
- [How to Configure a New Default Search Form in the Search Tab](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-configure-a-new-default-search-form-in-the-search-tab_index)
- [Content Views](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_content-views_index)
- [Page Providers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_page-providers_index)
