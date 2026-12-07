---
"ft:title": "Elasticsearch Passthrough"
"ft:originId": "nuxeo_nxdoc_2023_elasticsearch-passthrough_index"
---
<!-- source: nxdoc\2023\elasticsearch-passthrough\index.html -->

The platform allows to use the HTTP REST API provided by the Elasticsearch back end.

## Principle

Elasticsearch exposes a search API to request indexes with HTTP requests (see [Elasticsearch documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html)). Elasticsearch does not perform authentication or authorization. The purpose of the [Nuxeo Elasticsearch Passthrough](https://github.com/nuxeo/nuxeo/tree/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only) is to expose a limited set of Read Only Elasticsearch HTTP REST API, taking in account the Nuxeo authentication and authorization.

Concretely, HTTP requests are not sent to the Elasticsearch back end but addressed to the Nuxeo Platform which will rework the query to add a filter according to a Principal and forward them to the Elasticsearch cluster.

The Nuxeo Elasticsearch passthrough is available at **[http://my-nuxeo-server:8080/nuxeo/site/es](http://my-nuxeo-server:8080/nuxeo/site/es)**.

## Requirement

When your Elasticsearch instance is embedded is the same JVM than your Nuxeo instance (not recommended for production), the passthrough works out of the box.

When using a standalone Elasticsearch instance, make sure the following property is correctly set in your [nuxeo.conf](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuration-parameters-index-nuxeoconf_index):

```
elasticsearch.httpReadOnly.baseUrl=http://your_es_instance:9200
```

## Querying Indexes

### Repository Index

The Elasticsearch index name for the default repository is `nuxeo`. To query the `nuxeo` repository, you can issue the following request:

```
curl -XGET -u jdoe:jdoe  'http://localhost:8080/nuxeo/site/es/nuxeo/_search' -d '{ "query": { "match_all":{}}}'
```

The platform will use the [DefaultSearchRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only/src/main/java/org/nuxeo/elasticsearch/http/readonly/filter/SearchRequestFilter.java) to rework the query applying ACL filtering as follow:

```
{
    "query": {
        "bool": {
            "filter": {
                "terms": {
                    "ecm:acl": [
                        "members",
                        "jdoe",
                        "Everyone"
                    ]
                }
            },
            "must": {
                "match_all": {}
            }
        }
    }
}
```

!!! Caution
    The default Search Passthrough filter enforces indexed ACLs only. It does not apply custom security policies, even when they are expressible in NXQL. If a custom security policy restricts document visibility, do not enable Search Passthrough unless a custom passthrough filter enforces equivalent restrictions. This limitation applies to both returned documents and aggregation results.


### Audit Index

The platform only allows Administrator users to query the audit index.

```
curl -XGET -u Administrator:Administrator  'http://localhost:8080/nuxeo/site/es/audit/_search' -d '{ "query": { "match_all":{}}}'
```

In the same way the [AuditRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only/src/main/java/org/nuxeo/elasticsearch/http/readonly/filter/AuditRequestFilter.java) search request filter to only Administrators request the audit index.

## Contributing a Custom Index View with a SearchRequestFilter

As detailed above, you can directly query Elasticsearch index with the following URL:

```
http://localhost:8080/nuxeo/site/es/{es_index_name}/_search
```

The repository index and the audit index use by default respectively the [DefaultSearchRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only/src/main/java/org/nuxeo/elasticsearch/http/readonly/filter/DefaultSearchRequestFilter.java) and [AuditRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only/src/main/java/org/nuxeo/elasticsearch/http/readonly/filter/AuditRequestFilter.java) to make sure the current user only accesses authorized data.

[DefaultSearchRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only/src/main/java/org/nuxeo/elasticsearch/http/readonly/filter/DefaultSearchRequestFilter.java) and [AuditRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only/src/main/java/org/nuxeo/elasticsearch/http/readonly/filter/AuditRequestFilter.java) are [SearchRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only/src/main/java/org/nuxeo/elasticsearch/http/readonly/filter/SearchRequestFilter.java) and you can contribute your own [SearchRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-elasticsearch/nuxeo-elasticsearch-http-read-only/src/main/java/org/nuxeo/elasticsearch/http/readonly/filter/SearchRequestFilter.java) with the extension point [`filters`](http://explorer.nuxeo.com/nuxeo/site/distribution/Nuxeo%20DM-8.3/viewExtensionPoint/org.nuxeo.elasticsearch.http.readonly.RequestFilterService--filters).

### Worfklow Audit Index Example

The following contribution:

```
<?xml version="1.0"?>
<component name="org.nuxeo.ecm.platform.routing.es">
  <require>org.nuxeo.elasticsearch.http.readonly.RequestFilterService</require>
  <extension target="org.nuxeo.elasticsearch.http.readonly.RequestFilterService"
    point="filters">
    <requestFilter filterClass="org.nuxeo.ecm.platform.routing.core.audit.es.RoutingAuditRequestFilter"
      index="audit_wf" />
  </extension>
</component>
```

will tell to apply the [RoutingAuditRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-platform-document-routing/nuxeo-routing-core/src/main/java/org/nuxeo/ecm/platform/routing/core/audit/es/RoutingAuditRequestFilter.java) on each Elasticsearch query addressed to the `audit_wf`. The `audit_wf` index does not really exist, it is somehow a view of the audit index.

The [RoutingAuditRequestFilter](https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-platform-document-routing/nuxeo-routing-core/src/main/java/org/nuxeo/ecm/platform/routing/core/audit/es/RoutingAuditRequestFilter.java) basically

1. Adds filters on the query to:

    - Restrict to **Routing** audit event only
    - Restrict to the event related to workflow model name on which the current user has the **Data Visualization** permission.

2. Redirects the reworked query to the audit index.

**Related Documentation**

- [Workflow Audit Log](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow-audit-log_index)
- [Search Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_search-setup_index)
- [Elasticsearch Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_elasticsearch-indexing-logic_index)
- [Configuring the Elasticsearch Mapping](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuring-the-elasticsearch-mapping_index)
- [Security Policy Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_security-policy-service_index)
