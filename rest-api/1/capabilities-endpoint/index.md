---
"ft:title": "Capabilities"
"ft:originId": "nuxeo_rest-api_1_capabilities-endpoint_index"
---
<!-- source: rest-api\1\capabilities-endpoint\index.html -->

## Get a Bulk Action Status

```
GET /capabilities
```

### Response

If successful, returns a capabilities entity representing the capabilities of the server.

### Status Codes

- 200 *OK* - Success.

### Sample

```
curl -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/capabilities
```

```
{
  "entity-type" : "capabilities",
  "cluster" : {
    "enabled" : false,
    "nodeId" : "347729645706513753"
  },
  "repository" : {
    "default" : {
        "queryBlobKeys" : false
    }
  },
  "server" : {
    "distributionName" : "lts",
    "distributionServer" : "tomcat",
    "distributionVersion" : "2021.39.3"
  }
}
```
