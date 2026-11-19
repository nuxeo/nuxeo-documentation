---
"ft:title": "Tagging"
"ft:originId": "nuxeo_nxdoc_2023_tagging_index"
---
<!-- source: nxdoc\2023\tagging\index.html -->

The tags are either categorizing the content of the document (labels like `document_management`, `ECM`, `complex_Web_application`, etc., can be thought as tags for Nuxeo), or they reflect the user feeling (`great`, `user_friendly`, `versatile`, etc.).

The tag service uses a [facet](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_available-facets_index) to represent tags as a document property.

A tagging action is a link between a given document and a tag, and belongs to a given user. A tag holds a label that does not contain any:

- space
- slash
- backslash
- percent
- quote

!!! Tip
    Since 10.3, if using the service based on the `NXTag` facet, it is possible to use these characters except the percent when creating tags.<br> This can be enabled or disabled with the following configuration property: `nuxeo.tag.sanitization.enabled`. By default they are not usable (`nuxeo.tag.sanitization.enabled=true`).


Characters will be removed by service.

## Functional Overview

Unlike subjects in the metadata of the document, you don't have to choose tags in a closed list. You are free to apply the tags that describe the document best. However, tags are proposed as you type them, to enable you to use the same tags as the other users and have a consistent tagging of documents. You can add as many tags on a document as you want.

<img src="../images/ac43c336-4077-43d3-8406-ba8e57a23246.png" alt="Web UI view tags" width="650">

Users can add a tag on a document as soon as they can access the document, i.e. as soon as they have reading permissions.

**To tag a document**, go to the **View** tab of the document and type the label you want to add in the Tags field. Click on the suggested label to add an existing tag or on the tag with a `+` to create and add a new one.

The tag is immediately added on the document and available in the Search tab to let you [search by tags](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_search_index).

<img src="../images/f5138fe2-0de5-4dcc-9836-2820724b871f.png" alt="Web UI add Tags" width="350">

**To remove a tag**, you need to be the user who added the tag on the document or have at least Edit permission on the document. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete.png) -->, the tag is immediately removed.

### Tags, Versions and Publication

When you [save a document as a new version](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_version_index), the tags that user have put on the document are saved with the version. This means that the archived versions of a document and the document in its current version can have different tags. If you restore a previous version of the document, tags are restored with it and replace the tags from the replaced version.

When you [publish a document](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_share_index), the tags are copied from the work document to the published document. You can then remove useless tags from either version of the document (work version or published version) without affecting the other one. In case of republication of the document, the tags from the last and previous version are merged so you don't loose any previous or preparatory categorization.

## Tag Service Features

The tag service is accessed through the [`TagService`](http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/tag/TagService.html) interface.

The tag service allows you to:

- Tag and untag a document
- Get all the tags for a document
- Get all the documents for a tag
- Get suggested tags for a given tag prefix

## Tags, Versions and Proxies

The tags are duplicated:

- From the live document when creating a version
- From a version when creating a proxy

When restoring a version, the tags on the live document are also restored from the ones on the version.

Tags can be added and removed independently on live documents and versions: a tag added on a live document won't be added on all its versions, but only on the versions that will be created after.

The logic for the above is in the [`TaggedVersionListener`](http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/tag/TaggedVersionListener.html) listener.

### Disabling Tags on Versions

To disable the duplication of tags on versions and proxies, the `TaggedVersionListener` may be disabled with the following contribution:

```
<require>org.nuxeo.ecm.platform.tag.service.listener</require>
<extension target="org.nuxeo.ecm.core.event.EventServiceComponent" point="listener">
  <listener name="taggedVersionListener" enabled="false" />
</extension>
```

## Tag Service Architecture

!!! Caution
    Since 9.3, the tag service uses the `NXTag` facet. The following paragraph describes the previous tag service architecture that is deprecated since 9.3.


The following document types are defined by the tag service.

A `Tag` is a document type representing the tag itself (but not its association to specific documents). It contains the usual `dublincore` schema, and in addition has a specific `tag` schema containing a `tag:label` string field.

A `Tagging` is a relation type representing the action of tagging a given document with a tag. (A relation type is a document type extending the default `Relation` document type; it works like a normal document type except that it's not found by NXQL queries on `Document`). The important fields of a `Tagging` document are `relation:source` which is the document id, `relation:target` which is the tag id, and `dc:creator` which is the user doing the tagging action.

Both `Tag` and `Tagging` documents managed by the tag service are *unfiled*, which means that they don't have a parent folder. They are therefore not visible in the normal tree of documents; only queries can find them. In addition they don't have any ACLs set on them, which means that only a superuser (and the tag service internal code) can access them.

**Related pages in current documentation**

- [Publisher](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_publisher_index)
- [Versioning](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_versioning_index)
- [Events and Messages](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_events-and-messages_index)

**Related pages in other documentation**

- [Tags](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_tags_index)
- [Publishing Content](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_share_index)
