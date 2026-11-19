---
"ft:title": "Search Mapping"
"ft:originId": "nuxeo_studio_search-mapping_index"
---
<!-- source: studio\search-mapping\index.html -->

Elasticsearch Mapping is a feature that helps you configure the search experience, it provides the user a JSON configuration file that can be added to the Elasticsearch configuration.

## Elasticsearch Mapping

As described in the [configuring the Elasticsearch mapping documentation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index), it is possible to change the Elasticsearch configuration to redefine the Elasticsearch mapping. The Elasticsearch Mapping feature allows the user to easily define a custom mapping for any simple and non-multivalued field and generate the appropriate JSON configuration file. This JSON content can then be added to the Elasticsearch configuration as described in the changing Elasticsearch mapping documentation page.

There are two kinds of mapping available per field:

- auto-mapping
- manual entry

### Define the Elasticsearch Mapping

It is possible to define the Elasticsearch mapping for a field either from the page **Search** > **Elasticsearch Mapping** or directly from the Page Provider editor in the **Predicates** section (only available if the checkbox 'Use Elasticsearch index' is selected).

#### Define Mapping from Page Provider editor

![Create From PP](../images/5aef8639-628d-4b3a-931c-9d81139a9ec8.png)

If there is already an existing mapping for the selected field as a predicate, a link is displayed to access the existing definition in the **Elasticsearch Mapping** editor.

![Existing Mapping](../images/2d52c010-8866-4a3f-934c-ed3b2f38a1b6.png)

If there is not an existing mapping, a button to directly create a new configuration is displayed next to the predicate.

![No Existing Mapping](../images/384be8a6-cf91-4cd4-b941-b598da8d8514.png)

A dialog opens to define the name of the mapping and the selected field is displayed as a reminder.

![Create New Mapping](../images/c7ff38e3-be04-43a8-9c16-24dc79945b42.png)

#### Create a New Mapping

A new Elasticsearch Mapping can be created directly from the page listing the existing mappings in **Search** >**Elasticsearch Mapping**.

![Create Search Mapping](../images/3dd3a5d4-225b-4ded-9b9c-4bdd9b8c3051.png)

### Auto-mapping

Based on the type of the selected field for the mapping, a list of available mapping types is displayed with their properties.

![Creating Automapping](../images/08baf3b0-cbea-422c-a53a-a7ac75cb6713.png)

Available properties:

- **Fulltext**: include/exclude the field from the [Full-Text search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index). The property is only available for fields of type String.
- **ILike**: make the [case insensitive search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index) using ILIKE operator works on the field. The property is only available for fields of type String.
- **Like**: enable the use of the [LIKE operator](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index) on the field. The property is only available for fields of type String.

    - **Fielddata**: when the **Like** property is selected, it is possible to enable the Fielddata property to make the field content available for aggregations.

- **Non Searchable**: select for disabling the searchability of the field. The property is available for any fields.

### Manual Entry

It is also possible to define manually the configuration of the mapping of a field. The JSON editor only allows to define the JSON that will be append to the selected field and not any Elasticsearch configuration.

![Create Manual Mapping](../images/bd635670-d8d8-48c1-89fc-2e57410a4b4c.png)

### Instructions for Adding JSON file for Different Target Platforms

#### For Target Platform Before LTS 2021

**Generate JSON File:** Click on the "Generate JSON File" button in your Studio project and follow the official documentation to add the contribution.

<img src="../images/Search-Mapping-JSON-Button.png" alt="image" width="600">

#### For Target Platform LTS 2021 and Later

- The JSON file and associated contribution are automatically included in your Studio project package.
- There is no additional action required beyond ensuring your project is compatible with the LTS 2021+ target platform.
