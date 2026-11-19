---
"ft:title": "Page Providers Endpoint"
"ft:originId": "nuxeo_rest-api_1_page-providers-endpoint_index"
---
<!-- source: rest-api\1\page-providers-endpoint\index.html -->

## List Page Providers

```
GET /management/page-providers
```

### Response

Returns a list of all registered Page Providers.

### Status Codes**

- 200 *OK* - Success.

### Sample

```
curl -X GET -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/management/page-providers
```

```
[
  {
    "name": "GET_DOCUMENTS_FOR_TAG_AND_USER",
    "class": "org.nuxeo.ecm.platform.query.nxql.CoreQueryAndFetchPageProvider",
    "maxPageSize": 0
  },
  {
    "name": "nxql_search",
    "class": "org.nuxeo.ecm.platform.query.nxql.CoreQueryDocumentPageProvider",
    "maxPageSize": 1000
  },
  ...
  {
    "name": "expired_search",
    "class": "org.nuxeo.elasticsearch.provider.ElasticSearchNxqlPageProvider",
    "maxPageSize": 1000
  },
  ...
  {
    "name": "LATEST_AUDITED_CREATED_USERS_OR_GROUPS_PROVIDER",
    "class": "org.nuxeo.elasticsearch.audit.pageprovider.ESDocumentHistoryPageProvider",
    "maxPageSize": 100
  },
  ...
  {
    "name": "users_listing",
    "class": "org.nuxeo.ecm.platform.usermanager.providers.UsersPageProvider",
    "maxPageSize": 1000
  }
]
```
