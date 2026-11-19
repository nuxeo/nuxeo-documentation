---
"ft:title": "Quick Search"
"ft:originId": "nuxeo_nxdoc_2023_quick-search-jsf-ui_index"
---
<!-- source: nxdoc\2023\quick-search-jsf-ui\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


Quick search can be accessed from any site page. At any time, you can search a document by typing keywords in the search box located at the upper right corner of the page.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/quick-search-jsf-ui/search-box.png" alt="image" width="314"> -->

Typing keywords in the search field and pressing the "Enter" key triggers a full-text search.

Full-text search follows the criteria below:

- Based on stemming
- With AND operator (all words must be in the document)
- Searching on the title, the description and the content (text of a note, content of the main attachment of a file)

**To search a document using quick search:**

1. Type your keywords in the quick search field. Matching documents are suggested as you type. See below for details on suggestion search.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/quick-search-jsf-ui/simple_search_suggestion.png" alt="image" width="250"> -->

2. If the searched document is not suggested, press the Enter key to display all matching documents. Search results are displayed in the **Search** tab. The Quick search is selected and filled in with your keywords.
3. Click on the document's name to open it.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/quick-search-jsf-ui/quick-search-results.png" alt="image" width="600"> -->


### Suggestion Search

When you start typing words in the quick search field, in the top right corner of the page, you are displayed some results as you type. This is the suggestion search. You can type words or dates in this field. Results include three types of items:

- Documents (10)
- Users (5)

#### Search on Keywords

Search on documents is done on the document's title only. The query mixes prefix-based search and stemming search and uses the AND operator:

1. The word that you are typing is searched for using a mix of stemming and prefix-based search: the system analyzes the typed string, determines the stem and adds a `*` wildcard. For instance "sec" will return documents having this string in their stemmed title, like "second", "section").
2. As soon as you type another word, stemming only is used on the completed word(s) and stemming and prefix mixed search is done the last word of the list, the one you are typing.

For instance:

1. In the quick search field, type "second".

    As soon as you type "sec", the system will suggest documents with titles like "sections", "second workspace", "second news", "7 seconds news clip", i.e. documents with the string "sec" somewhere in their stemmed title.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/quick-search-jsf-ui/search-suggestion-SEC.png" alt="image" width="250"> -->

    As you type, the list of suggested document is narrowed to match the typed characters. You end up with documents like "second workspace", "second news", "7 seconds news clip", "secondary newsletter".

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/quick-search-jsf-ui/search-suggestion-SECOND.png" alt="image" width="250"> -->

    - Click to see the executed NXQL query... The query that is done is: `SELECT * FROM Document WHERE ecm:fulltext_title = "second*"`

2. Add a second word in the search field, for instance "news".

    As you type, the system will suggest documents with title holding words whose stem is "second" and words starting with "news". From the list above, only the documents above are left: "second news", "7 seconds news clip".

    "second workspace" doesn't match any more because it doesn't hold a word with "news", and "secondary newsletter" is not suggested anymore because the stem for "secondary" is "secondar" and not "second".

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/quick-search-jsf-ui/search-suggestion-SECOND-NEWS.png" alt="image" width="250"> -->

    - Click to see the executed NXQL query... The query that is done is: `SELECT * FROM Document WHERE ecm:fulltext_title = "second news*"`


You can use the [operators](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_searching-the-nuxeo-platform_index) `-` and `OR` in the suggestion search.

#### Search on Users and Groups

You can also use the quick search box to search users and groups.If you type a user's first name, last name or username, or a group's ID or label, the system searches for documents that have the typed name in their title, but also for users and groups.

When the system finds a user, it suggests to show his information.

**More in User Documentation**

- [Default Search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_default-search_index)
- [Searching the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_searching-the-nuxeo-platform_index)
- [Saved Searches](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_saved-searches_index)

**Configuring and Customizing Search**

- [Indexing and Querying How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_indexing-and-querying-how-to-index_index)
- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_full-text-queries_index)
- [Indexing and Query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_indexing-and-query_index)
