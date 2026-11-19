---
"ft:title": "HOWTO: Add a New Vocabulary"
"ft:originId": "nuxeo_nxdoc_2021_how-to-add-a-new-vocabulary_index"
---
<!-- source: nxdoc\2021\how-to-add-a-new-vocabulary\index.html -->

!!! Tip
    **Default cache for Studio-created vocabularies:** Since [NXS-2504](https://jira.nuxeo.com/browse/NXS-2504), the new vocabulary defined in Studio come along with a default cache configuration. The cache name is based on the vocabulary name. `maxSize` attribute is set to 1000, `concurrencyLevel` to 500 and `ttl` to 60. In order to set up a cache (or override an existing one), follow the steps described in [How to Configure a New Directory Cache](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-configure-a-new-directory-cache_index).


Studio allows you to declare new vocabularies that can be used in the different document layouts to fill in metadata or in virtual navigations.

A vocabulary is a list of labels that are used in the application to populate the various selection lists (drop-down, select or multi-select lists). A vocabulary can be used independently or it can be associated with other vocabularies to compose a multi-level list.

There are 3 types of vocabularies:

- Simple vocabulary: one-level vocabulary,
- Hierarchical vocabulary: multi-level vocabulary.
- Child vocabulary: one-level vocabulary used as the sub-level of simple vocabulary to compose a multi-level selection. To make parent selection easier, available vocabularies values are proposed in a drop down list.

    !!! Tip
        The association of simple and child vocabularies to compose a multi-level list has been replaced by the hierarchical vocabulary, which we recommend for multi-level lists.



## Creating a New Vocabulary

1. Click on the [**Vocabularies**](https://docs.hyland.com/access?ft:originId=nuxeo_studio_vocabularies_index) item of the Studio menu.
2. Click on the **New** button.
3. Fill in the ID and vocabulary type and click on the **Next** button.

    <img src="../images/01c478ae-9681-40cd-9b77-73c770da62cf.png" alt="STUDIO-vocabulary-type-selection.png" width="350">

4. Fill in the values as desired.

    <img src="../images/c7589acf-230c-42c8-9e13-82eb1f349dd7.png" alt="STUDIO-vocabulary-form.png" width="450">

    !!! Tip
        Click on **Import CSV** to import content from a .csv file instead of typing each entry manually. See example files:[simple-vocabulary.csv](https://docs.hyland.com/access?ft:originId=nuxeo_assets_studio_vocabularies_simple-vocabulary) and [hierarchical-vocabulary.csv](https://docs.hyland.com/access?ft:originId=nuxeo_assets_studio_vocabularies_hierarchical-vocabulary).


5. Click on the **Save** button. You can now use the vocabulary on [layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_layout-and-widget-how-to-index_index) to populate drop-down lists. After you deploy your customization on your Nuxeo Platform, the vocabulary is [available in the Administration Menu](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2021_administration_index) so power users and administrators can easily add new entries to the vocabulary.

**Related Howtos**

- [Add a New Virtual Navigation Entry](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-add-a-new-virtual-navigation-entry_index)
- [Translating a Vocabulary](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-translate-a-vocabulary_index)

**Related Tutorials**

- [Data Lists and Directories](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_data-lists-and-directories_index)
- Declaring Vocabularies
- [Managing Vocabularies](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_administration_index)
