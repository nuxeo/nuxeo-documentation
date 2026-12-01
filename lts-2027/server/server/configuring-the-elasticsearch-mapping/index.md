---
"ft:title": "Configuring the Search Mapping"
"ft:originId": "nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index"
---
<!-- source: nxdoc\configuring-the-elasticsearch-mapping\index.html -->

This documentation page talks about the many aspects you can tune for improving the search experience for your users when it comes to searching the document repository using an Elasticsearch or OpenSearch index.

!!! Tip
    **Hyland University:**

    Watch the related courses on Hyland University

    - [Configuring Searches in Nuxeo Studio Modeler & Designer](https://university.hyland.com/courses/e4141).

        <img src="../images/university-search.png" alt="image" width="450">



The Nuxeo `nuxeo-search-client-opensearch1` package gives you access to your OpenSearch 1.x or Elasticsearch 7.x or 8.x cluster. The Nuxeo `nuxeo-search-client-opensearch2` package gives you access to your OpenSearch 2.x cluster. The Nuxeo `nuxeo-search-client-elasticsearch9` package gives you access to your Elasticsearch 9.x cluster.

Search client packages comes with a default mapping that can work with custom fields of your schemas, but in a limited way. To leverage the search capabilities of OpenSearch/Elasticsearch, you need to define your own mapping, for instance in the following cases:

- use of a non English or a custom analyzer
- use a specific NXQL operators on a custom field: `LIKE`, `ILIKE`, `ecm:fulltext.custom`, `STARTSWITH`
- exclude field from the full-text search

To do this you need to create your own [custom template that redefines the Elasticsearch mapping](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index). This way the mapping reference stay on the Nuxeo configuration side and you should not update the mapping directly on the Elasticsearch side.

Nuxeo updates the mapping and setting on Elasticsearch only when:

- The Elasticsearch index does not exist
- A full repository re-indexing is performed

## Customizing the Language

The Nuxeo code and mapping use a full-text analyzer named `fulltext`, this analyzer is defined in the settings file as an English analyzer.

You can reconfigure the `fulltext` analyzer to match your language and requirements. Note that a `fulltext_fr` is provided as a French analyzer example.

## Include/Excluding a Field from the Full-Text Search

Since Nuxeo 9.3 and the switch to Elasticsearch 5.6, there is no more default `_all` field. This field is going to be deprecated in Elasticsearch 6.0.

The default fulltext field now relies on a custom field named `all_field`.

The default mapping contains a dynamic template that copies any text fields into this `all_field`.

This means that:

- if you don't set an explicit mapping for a text field it will be part of the `all_field`.
- if you set an explicit mapping for a text field you need to choose:

    - To include the field to the default fulltext using the `copy_to` option:

            "my:field" : {
            "type" : "keyword",
            "copy_to" : "all_field"
            }

    - To not include the field to the default fulltext by omitting the copy option:

            "my:unsearchable_field" : {
              "type" : "keyword"
            }


## Making LIKE Work

The `LIKE` query can be translated to `match_phrase_prefix` for right truncation, this requires a text field defined as:

```
"my:field" : {
  "type" : "text",
  "copy_to" : "all_field"
}
```

If the field is also used for sorting results, it needs to have a special `fielddata` option:

```
"my:field" : {
  "type" : "text",
  "copy_to" : "all_field",
  "fielddata" : true
}
```

## Making ILIKE Work - Case Insensitive Search

To do case insensitive search using an `ILIKE` operation you need to declare your field as a multi field with a `lowercase` field like this:

```
"my:field" : {
  "type" : "keyword",
  "copy_to" : "all_field",
  "fields" : {
    "lowercase" : {
      "type": "text",
      "analyzer" : "lowercase_analyzer"
    }
  }
}
```

## Making STARTSWITH Work with a Custom Field

To use a `STARTSWITH` operator on a field with a path pattern like a hierarchical vocabulary. Turn your field into a multi field with a `children` subfield:

```
"my:field" : {
  "type" : "keyword",
  "fields" : {
    "children" : {
      "type" : "text",
      "search_analyzer" : "keyword",
      "analyzer" : "path_analyzer"
    }
  }
}
```

## Adding a New Full-Text Field

To use the full-text search syntax on a custom field you need to create a multi field with a `fulltext` index like this:

```
"my:text" : {
  "type" : "keyword",
  "copy_to" : "all_field",
  "fields" : {
      "fulltext" : {
      "type": "text",
      "analyzer" : "fulltext"
    }
  }
}
```

## Use a NGram Index for Efficient Left Truncature Search

When you need to search with left truncature (or left and right truncatures) the NXQL syntax to use is `LIKE '%foo%'`. This kind of query use an Elasticsearch wildcard search but the cost of the left truncature is high because the term index can not be used efficiently. Using an [NGram index](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-ngram-tokenizer.html) is a good alternative for such a case.

First you need to define an `nGram` analyzer in your settings:

```
   "analysis" : {
...
      "tokenizer" : {
...
         "ngram_tokenizer": {
           "type": "nGram",
           "min_gram": 3,
           "max_gram": 12
          },
...
      "analyzer" : {
...
        "ngram_analyzer": {
          "type": "custom",
          "filter": [
            "lowercase"
          ],
          "tokenizer": "ngram_tokenizer"
        },
...
```

Then use it in the mapping:

```
   "properties" : {
...
      "dc:title" : {
         "type" : "text",
         "fields" : {
           "fulltext" : {
             "type": "text",
             "analyzer" : "fulltext",
             "boost": 2
           },
           "ngram": {
             "type": "text",
             "analyzer": "ngram_analyzer"
           }
         }
      },
```

Now you can do an efficient version of:

```
SELECT * FROM Document WHERE dc:title ILIKE '%Foo%'
```

Using:

```
SELECT * FROM Document WHERE /*+ES: INDEX(dc:title.ngram) ANALYZER(lowercase_analyzer) OPERATOR(match) */ dc:title = 'Foo'"));
```

**Other Elasticsearch Documentation**

- [Search Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_elasticsearch-indexing-logic_index)
- [Search Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index)
- [How to Make a Page Provider or Content View Query Elasticsearch Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-make-a-page-provider-or-content-view-query-elasticsearch-index_index)

**Other Related Documentation**

- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_full-text-queries_index)
- [Indexing and Query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_indexing-and-query_index)
- [Indexing and Querying How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_indexing-and-querying-how-to-index_index)

**Nuxeo Studio Community Cookbook**

- [Geodistance and Google Map Display](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/geodistance-search-and-google-map)
