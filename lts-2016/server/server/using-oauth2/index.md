---
"ft:title": "OAuth2"
"ft:originId": "nuxeo_nxdoc_810_using-oauth2_index"
---
<!-- source: nxdoc\810\using-oauth2\index.html -->

OAuth2 is a protocol that allows application request authorization to the Nuxeo Platform without getting user's password.

Nuxeo tries to stay very close to the ["OAuth 2.0 Authorization Framework"](http://tools.ietf.org/html/rfc6749) RFC to ease client integration and be secure. Before going any further, because OAuth 2 has to make a lot of secure exchanges with clients using query parameters, you **must ensure** to have [configured Nuxeo in HTTPS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_http-and-https-reverse-proxy-configuration_index).

RFC describes two endpoints:

- An Authorization endpoint used by the client to obtain authorization from the resource owner via user-agent redirection,
- A Token endpoint used by the client to exchange an authorization grant for an access token, typically with client authentication.

## Installation

OAuth 2 is natively supported by the Nuxeo Platform, which means there is no bundle to install and no XML extensions required to enable it. An HTTP filter handles authentication in priority compared to the filter that handles the contributed authentication chain illustrated at the beginning of this section.

## Client Registration

Nuxeo allows you to register client, to specify an arbitrary name, a clientId and a clientSecret. To register your own:

1. Go to the Nuxeo Platform web application, then browse **Admin Center** > **Cloud Services** > **Consumers** tab.
2. Provide a name, a ClientId, and a ClientSecret and save. OAuth endpoints are ready to be used.

<img src="../images/OAuth2-ConsumerToken.png" alt="image" width="500">

## Authorization Endpoint

```
GET https://NUXEO_SERVER/nuxeo/oauth2/authorization
```

**Query parameters:**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>response_type</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> The value must be <code>code</code> for requesting an authorization code.</td>
</tr>
<tr>
<td><code>state</code></td>
<td>string</td>
<td>An opaque value used by the client to maintain state between the request and callback.</td>
</tr>
<tr>
<td><code>scope</code></td>
<td></td>
<td>Ignored in our implementation.</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> An absolute URI where the redirection is done after completing the interaction.</td>
</tr>
<tr>
<td><code>client_id</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> An enabled client identification.</td>
</tr>
</tbody>
</table>

!!! Note
    User authentication is handled by accessing to `https://NUXEO_SERVER/nuxeo/oauth2Grant.jsp` which is behind the default [`NuxeoAuthenticationFilter`](https://doc.nuxeo.com/nxdoc/810/authentication-and-user-management/#pluggable-web-authentication-filter). That lets you customize the way you want your users to identify themselves.


## Token Endpoint

### Requesting an Access Token

```
GET https://NUXEO_SERVER/nuxeo/oauth2/token
```

**Query parameters:**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>grant_type</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> The value must be <code>authorization_code</code> for requesting an access token.</td>
</tr>
<tr>
<td><code>code</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> The authorization code received from the Authorization endpoint.</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> Must be the same as previously sent to the Authorization endpoint.</td>
</tr>
<tr>
<td><code>client_id</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> Must be the same as previously sent to the Authorization endpoint.</td>
</tr>
<tr>
<td><code>client_secret</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> Client&#x27;s secret.</td>
</tr>
</tbody>
</table>

**Response:**

```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache
{
  "access_token":"H8dXDdEW9U2jJnFDh6lJJ74AHRzCyG4D",
  "token_type":"bearer",
  "expires_in":3600,
  "refresh_token":"Amz8JlyglhGWDmYHMYS5EnTTFUFAwZLiHG4aqQDfkwUNunSMpTTSFUmvprX3WdSF",
}
```

### Refreshing an Access Token

```
 GET https://NUXEO_SERVER/nuxeo/oauth2/token
```

**Query parameters:**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>grant_type</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> The value must be <code>refresh_token</code> for requesting an access token.</td>
</tr>
<tr>
<td><code>refresh_token</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> A Refresh Token bound to the same Client.</td>
</tr>
<tr>
<td><code>client_id</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> Must be the same as previously sent to the Authorization endpoint.</td>
</tr>
<tr>
<td><code>client_secret</code></td>
<td>string</td>
<td><strong>REQUIRED.</strong> Client&#x27;s secret.</td>
</tr>
</tbody>
</table>

**Response:**

```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache
{
  "access_token":"H8dXDdEW9U2jJnFDh6lJJ74AHRzCyG4D",
  "token_type":"bearer",
  "expires_in":3600,
  "refresh_token":"Amz8JlyglhGWDmYHMYS5EnTTFUFAwZLiHG4aqQDfkwUNunSMpTTSFUmvprX3WdSF",
}
```

## Authentication Using an Access Token

Once you have a valid access token, you have to pass it in each requests as an Authorization header. Like below using curl:

```
curl -H "Authorization: Bearer gsQwO6X4zdOOegaR1EZEpRNJ2LK6J8d6" https://NUXEO_SERVER/nuxeo/api/v1/path/default-domain/workspaces
```

**Related Documentation**

- [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_authentication-and-user-management_index)
- [Using OpenID / OAuth2 in Login Screen](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_using-openid-oauth2-in-login-screen_index)
- [OAuth2 Resource Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_oauth2-endpoint_index)
