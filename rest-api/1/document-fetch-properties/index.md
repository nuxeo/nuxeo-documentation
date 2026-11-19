---
"ft:title": "Document Fetch Properties"
"ft:originId": "nuxeo_rest-api_1_document-fetch-properties_index"
---
<!-- source: rest-api\1\document-fetch-properties\index.html -->

Fetch properties on a [Document entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-entity-type_index) are used to load values referenced by the properties. The fetch property name is the property xpath, such as `dc:creator`.

## properties

Fetch all referenced values.

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
fetch.document: properties
```

## dc:creator

Fetch the `dc:creator` document property as a [User entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
fetch.document: dc:creator
```

## dc:lastContributor

Fetch the `dc:lastContributor` document property as a [User entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
fetch.document: dc:lastContributor
```

## dc:contributors

Fetch the `dc:contributors` document property as a list of [User entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
fetch.document: dc:contributors
```

## dc:subjects

Fetch the `dc:subjects` document property as a list of [Directory Entry entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
fetch.document: dc:subjects
```

## dc:coverage

Fetch the `dc:coverage` document property as a list of [Directory Entry entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
fetch.document: dc:coverage
```

## dc:nature

Fetch the `dc:nature` document property as a [Directory Entry entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
fetch.document: dc:nature
```
