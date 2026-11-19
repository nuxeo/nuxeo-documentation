---
"ft:title": "Authentication"
"ft:originId": "nuxeo_rest-api_1_authentication_index"
---
<!-- source: rest-api\1\authentication\index.html -->

The request authentication depends on the configured authentication chain. The [default authentication chain](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewContribution/org.nuxeo.ecm.restapi.server.auth.config--specificChains) for the REST API includes:

- Basic
- Token
- JWT
- Bearer Token

## Basic Authentication

Authenticate with Base64-encoded credentials:

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
Authorization: Basic BASE_64_CREDENTIALS
```

## Token Authentication

Authenticate with a Nuxeo login token:

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
X-Authentication-Token: NUXEO_TOKEN
```

## JWT Authentication

Authenticate with a JWT token:

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
Authorization: Bearer JWT_TOKEN
```

## OAuth 2.0 Access Token Authentication

Authenticate with an OAuth 2.0 access token:

```
GET https://NUXEO_SERVER/nuxeo/api/v1/id/DOC_ID
Authorization: Bearer OAUTH2_TOKEN
```

**Related Documentation**

- [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_authentication-and-user-management_index)
- [OAuth 2.0](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_using-oauth2_index)
