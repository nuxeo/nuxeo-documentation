---
"ft:title": "How to Add a New Vocabulary"
"ft:originId": "nuxeo_nxdoc_810_how-to-add-a-new-vocabulary_index"
---
<!-- source: nxdoc\810\how-to-add-a-new-vocabulary\index.html -->

!!! Tip
    **No cache for Studio-created vocabularies:** Please be aware there is no cache enabled by default when creating a new vocabulary in Studio (see [NXS-2504](https://jira.nuxeo.com/browse/NXS-2504)). In order to set up a cache, follow the steps described in [How to Configure a New Directory Cache](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-configure-a-new-directory-cache_index).


Studio allows you to declare new vocabularies that can be used in the different document layouts to fill in metadata or in virtual navigations.

A vocabulary is a list of labels that are used in the application to populate the various selection lists (drop-down, select or multi-select lists). A vocabulary can be used independently or it can be associated with other vocabularies to compose a multi-level list.

There are 3 types of vocabularies:

- Simple vocabulary: one-level vocabulary,
- Hierarchical vocabulary: multi-level vocabulary.
- Child vocabulary: one-level vocabulary used as the sub-level of simple vocabulary to compose a multi-level selection. To make parent selection easier, available vocabularies values are proposed in a drop down list.

    !!! Tip
        The association of simple and child vocabularies to compose a multi-level list has been replaced by the hierarchical vocabulary, which we recommend for multi-level lists.



## Creating a New Vocabulary

1. Click on the **Vocabularies** item of the Studio menu.

    !!! Tip
        For an exhaustive presentation of the vocabulary configuration, see the [Vocabularies](https://docs.hyland.com/access?ft:originId=nuxeo_studio_vocabularies_index) page.


2. Click on the **New** button.
3. Fill in the ID and vocabulary type and click on the **Next** button.

    <img src="../images/STUDIO-vocabulary-type-selection.png" alt="image" width="350">

4. Fill in the values as desired.

    <img src="../images/STUDIO-vocabulary-form.png" alt="image" width="450">

    !!! Tip
        Click on **Import CSV** to import content from a .csv file instead of typing each entry manually. See example files:[simple-vocabulary.csv](https://docs.hyland.com/access?ft:originId=nuxeo_assets_studio_vocabularies_simple-vocabulary) and [hierarchical-vocabulary.csv](https://docs.hyland.com/access?ft:originId=nuxeo_assets_nxdoc_vocabularies_hierarchical-vocabulary).


5. Click on the **Save** button. You can now use the vocabulary on [layouts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_layout-and-widget-how-to-index_index) to populate drop-down lists. After you deploy your customization on your Nuxeo Platform, the vocabulary is [available in the Admin Center](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_managing-vocabularies_index) so power users and administrators can easily add new entries to the vocabulary.

**Related Howtos**

- [Add a New Virtual Navigation Entry](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-add-a-new-virtual-navigation-entry_index)
- [Translating a Vocabulary](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-translate-a-vocabulary_index)

**Related Tutorials**

- [Data Lists and Directories](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_data-lists-and-directories_index)
- Declaring Vocabularies
- [Managing Vocabularies](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_managing-vocabularies_index)
