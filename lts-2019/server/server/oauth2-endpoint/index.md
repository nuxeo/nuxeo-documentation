---
"ft:title": "OAuth2 Resource Endpoint"
"ft:originId": "nuxeo_nxdoc_1010_oauth2-endpoint_index"
---
<!-- source: nxdoc\1010\oauth2-endpoint\index.html -->

The OAuth2 endpoint allows REST clients to retrieve information about OAuth2 providers and tokens. It is available since 8.10.

Several resources are exposed by this endpoint, which allows to:

- Create, read, update and delete OAuth2 providers
- Read OAuth2 clients
- Get a valid access token for a given provider or client for the current user
- Read, update and delete OAuth2 tokens

## CRUD on OAuth2 Providers

OAuth2 service providers can be created, read, updated and deleted using the following resources:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET <code>/api/v1/oauth2/provider</code></td>
<td>Gets the list of registered OAuth2 service providers.</td>
</tr>
<tr>
<td>POST <code>/api/v1/oauth2/provider</code></td>
<td>Creates a new OAuth2 service provider. Only available to Administrators.</td>
</tr>
<tr>
<td>GET <code>/api/v1/oauth2/provider/{providerName}</code></td>
<td>Gets the details for a given provider.</td>
</tr>
<tr>
<td>PUT <code>/api/v1/oauth2/provider/{providerName}</code></td>
<td>Updates an OAuth2 service provider. Only available to Administrators.</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/oauth2/provider/{providerName}</code></td>
<td>Deletes an OAuth2 service provider. Only available to Administrators.</td>
</tr>
</tbody>
</table>

OAuth2 providers exchanged via REST API are represented by the following properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>entity-type</code></td>
<td>The entity-type of this object, in this case <code>nuxeoOAuth2ServiceProvider</code>.</td>
</tr>
<tr>
<td><code>serviceName</code></td>
<td>The provider ID.</td>
</tr>
<tr>
<td><code>description</code></td>
<td>The description of the provider.</td>
</tr>
<tr>
<td><code>clientId</code></td>
<td>The OAuth2 client ID.</td>
</tr>
<tr>
<td><code>clientSecret</code></td>
<td>The OAuth2 client secret.</td>
</tr>
<tr>
<td><code>authorizationServerURL</code></td>
<td>The URL of the authorization server.</td>
</tr>
<tr>
<td><code>tokenServerURL</code></td>
<td>The URL of the token server.</td>
</tr>
<tr>
<td><code>scopes</code></td>
<td>The list of user account scopes to which access will be requested.</td>
</tr>
<tr>
<td><code>isEnabled</code></td>
<td><code>true</code> if provider is enabled; <code>false</code> otherwise. Will be set to <code>false</code> automatically if <code>clientId</code> and <code>clientSecret</code> are undefined.</td>
</tr>
<tr>
<td><code>isAvailable</code></td>
<td><code>true</code> if provider is enabled and both <code>clientId</code> and <code>clientSecret</code> are defined; <code>false</code> otherwise.</td>
</tr>
<tr>
<td><code>authorizationURL</code></td>
<td>The URL used to display the consent screen.</td>
</tr>
<tr>
<td><code>isAuthorized</code></td>
<td><code>true</code> if server has access token stored for current user; <code>false</code> otherwise.</td>
</tr>
<tr>
<td><code>userId</code></td>
<td>The user ID.</td>
</tr>
</tbody>
</table>

### Example

Request

```
GET https://NUXEO_SERVER/nuxeo/api/v1/oauth2/provider/googledrive
```

Response

```
{
  "entity-type": "nuxeoOAuth2ServiceProvider",
  "serviceName": "googledrive",
  "description": "Google Drive",
  "clientId": "123-....apps.googleusercontent.com",
  "clientSecret": "...",
  "authorizationServerURL": "https://accounts.google.com/o/oauth2/auth?access_type=offline&approval_prompt=force",
  "tokenServerURL": "https://accounts.google.com/o/oauth2/token",
  "userAuthorizationURL": null,
  "scopes": [
    "https://www.googleapis.com/auth/drive",
    "https://www.googleapis.com/auth/drive.apps.readonly",
    "email"
  ],
  "isEnabled": true,
  "isAvailable": true,
  "authorizationURL": "https://accounts.google.com/o/oauth2/auth?client_id=...",
  "isAuthorized": false,
  "userId": null
}
```

### Getting an Access Token

A valid access token for the current user can be retrieved via `/nuxeo/api/v1/oauth2/provider/{providerId}/token`. If the token currently stored by the Nuxeo server is already expired, a new one will be requested from the service provider.

#### Example

Request

```
GET https://NUXEO_SERVER/nuxeo/api/v1/oauth2/provider/googledrive/token
```

Response

```
{
  "token": "abc57.Gsda..."
}
```

## Getting OAuth2 Clients

Information about a particular or all OAuth2 clients can be retrieved through these resources:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET <code>/api/v1/oauth2/client</code></td>
<td>Gets the list of registered OAuth2 clients.</td>
</tr>
<tr>
<td>GET <code>/api/v1/oauth2/client/{clientId}</code></td>
<td>Gets the details for a given client.</td>
</tr>
</tbody>
</table>

OAuth2 clients have the following properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>entity-type</code></td>
<td>The entity-type of this object, in this case <code>oauth2Client</code>.</td>
</tr>
<tr>
<td><code>id</code></td>
<td>The client ID.</td>
</tr>
<tr>
<td><code>name</code></td>
<td>The client name.</td>
</tr>
<tr>
<td><code>isEnabled</code></td>
<td><code>true</code> if client is enabled; <code>false</code> otherwise.</td>
</tr>
</tbody>
</table>

### Example

Request

```
GET https://NUXEO_SERVER/nuxeo/api/v1/oauth2/client/nuxeo-mobile
```

Response

```
{
  "entity-type": "oauth2Client",
  "id": "nuxeo-mobile",
  "name": "Nuxeo Mobile",
  "isEnabled": true
}
```

## Reading, Updating and Deleting OAuth2 Tokens

The following resources are available for managing tokens:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET <code>/api/v1/oauth2/token</code></td>
<td>Retrieves a list of all stored tokens for all users. Only available to Administrators.</td>
</tr>
<tr>
<td>GET <code>/api/v1/oauth2/token/provider</code></td>
<td>Retrieves all stored tokens for a given service provider and for the current user.</td>
</tr>
<tr>
<td>GET <code>/api/v1/oauth2/token/{providerName}/{nxLogin}</code><br> (deprecated since 10.2; use the endpoint below instead)</td>
<td>Retrieves a stored token for a given service provider and user.</td>
</tr>
<tr>
<td>GET <code>/api/v1/oauth2/token/provider/{providerName}/user/{nxLogin}</code></td>
<td>Retrieves a stored token for a given service provider and user.</td>
</tr>
<tr>
<td>PUT <code>/api/v1/oauth2/token/{providerName}/{nxLogin}</code><br> (deprecated since 10.2; use the endpoint below instead)</td>
<td>Updates a stored token for a given service provider and user.</td>
</tr>
<tr>
<td>PUT <code>/api/v1/oauth2/token/provider/{providerName}/user/{nxLogin}</code></td>
<td>Updates a stored token for a given service provider and user.</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/oauth2/token/{providerName}/{nxLogin}</code><br> (deprecated since 10.2; use the endpoint below instead)</td>
<td>Deletes a stored token for a given service provider and user.</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/oauth2/token/provider/{providerName}/user/{nxLogin}</code></td>
<td>Deletes a stored token for a given service provider and user.</td>
</tr>
<tr>
<td>GET <code>/api/v1/oauth2/token/client</code></td>
<td>Retrieves all stored tokens for a given client and for the current user.</td>
</tr>
<tr>
<td>GET <code>/api/v1/oauth2/token/client/{clientId}/user/{nxLogin}</code></td>
<td>Retrieves a stored token for a given client and user.</td>
</tr>
<tr>
<td>PUT <code>/api/v1/oauth2/token/client/{clientId}/user/{nxLogin}</code></td>
<td>Updates a stored token for a given client and user.</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/oauth2/token/client/{clientId}/user/{nxLogin}</code></td>
<td>Deletes a stored token for a given client and user.</td>
</tr>
</tbody>
</table>

OAuth2 tokens are represented by the following properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>entity-type</code></td>
<td>The entity-type of this object, in this case <code>nuxeoOAuth2Token</code>.</td>
</tr>
<tr>
<td><code>clientId</code></td>
<td>The client ID.</td>
</tr>
<tr>
<td><code>serviceName</code></td>
<td>The provider ID.</td>
</tr>
<tr>
<td><code>creationDate</code></td>
<td>The creation date of the token.</td>
</tr>
<tr>
<td><code>nuxeoLogin</code></td>
<td>The Nuxeo user id to whom the token corresponds to.</td>
</tr>
<tr>
<td><code>serviceLogin</code></td>
<td>The id used by the service to identify the user.</td>
</tr>
<tr>
<td><code>isShared</code></td>
<td><code>true</code> if the token is shared with other users; <code>false</code> otherwise.</td>
</tr>
<tr>
<td><code>sharedWith</code></td>
<td>A list of users and groups the token has been shared with.</td>
</tr>
</tbody>
</table>

**Related Documentation**

- [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_rest-api_index)
- [Using OAuth2](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_using-oauth2_index)
