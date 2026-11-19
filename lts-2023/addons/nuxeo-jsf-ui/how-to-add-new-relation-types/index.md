---
"ft:title": "HOWTO: Add New Relation Types"
"ft:originId": "nuxeo_nxdoc_2023_how-to-add-new-relation-types_index"
---
<!-- source: nxdoc\2023\how-to-add-new-relation-types\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


The [relations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_editing-content_index) displayed by default in the Nuxeo Platform use two vocabularies to provide the predicates:

- **predicates**: Provides the values of outgoing relations, which are also the values displayed in the drop down list when the user creates a new relation.
- **inverse_predicates**: Provides the incoming relation values.

The link between both vocabularies is done using the ID of the vocabulary entries: both must have the same ID.

**To add a new relation type:**

1. [Add a new vocabulary entry](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-vocabularies_index) in the `predicates` vocabulary.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-new-relation-types/custom-relation-type-predicate.png" alt="image" width="600"> -->

2. Add a new entry in the `inverse_predicates` vocabulary, using the same ID as the entry in the `predicates` vocabulary.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-new-relation-types/custom-relation-type-inverse-predicate.png" alt="image" width="600"> -->

    Your new relation type is immediately available.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-new-relation-types/custom-relation-type.png" alt="image" width="600"> -->


**Related Documentation**

- [Editing Content](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_editing-content_index)
- [Managing Vocabularies](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-vocabularies_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)
