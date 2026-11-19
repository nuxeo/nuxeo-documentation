---
"ft:title": "OAuth 2"
"ft:originId": "nuxeo_nxdoc_910_using-oauth2_index"
---
<!-- source: nxdoc\910\using-oauth2\index.html -->

OAuth 2 is a protocol that allows an application to obtain access to the Nuxeo Platform on behalf of a user.

Nuxeo tries to stay very close to the ["OAuth 2.0 Authorization Framework"](http://tools.ietf.org/html/rfc6749) RFC to ease client integration and be secure. Before going any further, because OAuth 2 has to make a lot of secure exchanges with clients using query parameters, you **must ensure** to have [configured Nuxeo in HTTPS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_http-and-https-reverse-proxy-configuration_index).

The RFC describes two endpoints:

- An Authorization endpoint used by the client to obtain authorization from the resource owner via user-agent redirection
- A Token endpoint used by the client to exchange an authorization code for a reusable access token

## Installation

OAuth 2 is natively supported by the Nuxeo Platform, which means there is no bundle to install and no XML extensions required to enable it. An HTTP filter handles authentication in priority compared to the other filters run by the authentication chain.

## Client Registration

Nuxeo allows you to register an OAuth 2 client by specifying an arbitrary name, a client ID, possibly a client secret and a list of redirect URIs. There are two ways of registering a client.

### Using the REST API

Use the `directory` REST API endpoint to create a new entry in the `oauth2Clients` directory, for instance with `curl`:

```
curl -u Administrator:Administrator \
  -H 'Content-Type: application/json' \
  -X POST http://NUXEO_SERVER/nuxeo/api/v1/directory/oauth2Clients \
  -d @- << EOF
  {
    "entity-type": "directoryEntry",
    "directoryName": "oauth2Clients",
    "properties": {
      "name": "My App",
      "clientId": "myApp",
      "clientSecret": "secret",
      "redirectURIs": "https://myapp.mydomain.com/nuxeo-auth-done",
      "autoGrant": "true",
      "enabled": "true"
    }
  }
EOF
```

### Through the Admin Center

!!! Note
    This requires to have the JSF UI addon installed on your server.


1. Go to the Nuxeo Platform web interface, then browse to the **Admin Center** > **Cloud Services** > **Consumers** tab.
2. Provide a name, a client ID, possibly a client secret, at least one redirect URI and save.

    <img src="../images/OAuth2-Consumer.png" alt="image" width="500">


!!! Tip
    The `Auto-grant` parameter, if checked, allows the OAuth 2 client to bypass the authorization phase, skipping the web page asking the user to allow the application to access the Nuxeo Platform assets. This is the case for the [Mobile application](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-mobile_index).


The OAuth 2 endpoints are now ready to be used.

## OAuth 2 Flow

Here is how Nuxeo handles the OAuth 2 flow to authorize your **application** to access a **protected Nuxeo resource** on behalf of a **user**.

<img src="../images/Nuxeo-OAuth2-Flow.png" alt="image" width="500">

## Authorization Endpoint

```
GET https://NUXEO_SERVER/nuxeo/oauth2/authorize?response_type=code&client_id=myApp
```

**Query parameters:**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>response_type</code></td>
<td>string</td>
<td><strong>Yes</strong></td>
<td>The value must be <code>code</code> for requesting an authorization code.</td>
</tr>
<tr>
<td><code>client_id</code></td>
<td>string</td>
<td><strong>Yes</strong></td>
<td>An enabled client identification</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>string</td>
<td>No</td>
<td>The absolute URI to return the user to after authorization is complete</td>
</tr>
<tr>
<td><code>state</code></td>
<td>string</td>
<td>No</td>
<td>An opaque value used by the client to maintain a state between the request and the redirect callback.</td>
</tr>
<tr>
<td><code>scope</code></td>
<td>string</td>
<td>No</td>
<td>Ignored in our implementation</td>
</tr>
<tr>
<td><code>code_challenge</code></td>
<td>string</td>
<td>No</td>
<td>A challenge derived from the code verifier, to be verified against later.</td>
</tr>
<tr>
<td><code>code_challenge_method</code></td>
<td>string</td>
<td>No</td>
<td>The code verifier transformation method: &quot;S256&quot; or &quot;plain&quot;.</td>
</tr>
</tbody>
</table>

!!! Tip
    If `Auto-grant` is not checked for the OAuth 2 client registered on the server, the user authorization is handled by accessing `https://NUXEO_SERVER/nuxeo/oauth2Grant.jsp`. That lets you customize the way you want your users to let your application get authorized.


!!! Caution
    The `code_challenge` and `code_challenge_method` parameters must be used with a public client, according to the ["Proof Key for Code Exchange by OAuth Public Clients "](https://tools.ietf.org/html/rfc7636) RFC. For the `code_challenge_method`, if the client is capable of using "S256", it **must** use "S256", as "S256" is implemented on the server.


## Token Endpoint

### Requesting an Access Token

```
POST https://NUXEO_SERVER/nuxeo/oauth2/token?grant_type=authorization_code&client_id=myApp&code=authorizationCode
```

**Query parameters:**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>grant_type</code></td>
<td>string</td>
<td><strong>Yes</strong></td>
<td>The value must be <code>authorization_code</code> for requesting an access token.</td>
</tr>
<tr>
<td><code>client_id</code></td>
<td>string</td>
<td><strong>Yes</strong></td>
<td>Must be the same as previously sent to the Authorization endpoint.</td>
</tr>
<tr>
<td><code>client_secret</code></td>
<td>string</td>
<td>No</td>
<td>The client&#x27;s secret</td>
</tr>
<tr>
<td><code>code</code></td>
<td>string</td>
<td><strong>Yes</strong></td>
<td>The authorization code received from the Authorization endpoint</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>string</td>
<td>No, only if sent to the Authorization endpoint.</td>
<td>Must be the same as previously sent to the Authorization endpoint.</td>
</tr>
<tr>
<td><code>code_verifier</code></td>
<td>string</td>
<td>No, only if <code>code_challenge</code> and <code>code_challenge_method</code> were sent to the Authorization endpoint.</td>
<td>A high-entropy cryptographic random string using the unreserved characters [A-Z] / [a-z] / [0-9] / &quot;-&quot; / &quot;.&quot; / &quot;_&quot; / &quot;~&quot; from <a href="https://tools.ietf.org/html/rfc3986#section-2.3">Section 2.3 of RFC3986</a>, with a minimum length of 43 characters and a maximum length of 128 characters.</td>
</tr>
</tbody>
</table>

**Response:**

```
HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 176
Content-Type: application/json;charset=ISO-8859-1

{
    "access_token": "A4zNYD1F7cp9l2UTL14pMT65qsyilgjZ",
    "expires_in": 3599.0,
    "refresh_token": "uFfVCD82NRlzeACoK6Fw09fvkYp6GmkuLs2UigconizFufNxIQZLd7btXLxzUzlB",
    "token_type": "bearer"
}
```

### Refreshing an Access Token

```
POST https://NUXEO_SERVER/nuxeo/oauth2/token?grant_type=refresh_token&client_id=myApp&refresh_token=refreshToken
```

**Query parameters:**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Required</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>grant_type</code></td>
<td>string</td>
<td><strong>Yes</strong></td>
<td>The value must be <code>refresh_token</code> for refreshing an access token.</td>
</tr>
<tr>
<td><code>client_id</code></td>
<td>string</td>
<td><strong>Yes</strong></td>
<td>Must be the same as previously sent to the Authorization endpoint.</td>
</tr>
<tr>
<td><code>client_secret</code></td>
<td>string</td>
<td>No</td>
<td>The client&#x27;s secret</td>
</tr>
<tr>
<td><code>refresh_token</code></td>
<td>string</td>
<td><strong>Yes</strong></td>
<td>A refresh token bound to the same client</td>
</tr>
</tbody>
</table>

**Response:**

```
HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 176
Content-Type: application/json;charset=ISO-8859-1

{
    "access_token": "jkCQ5cgDavJdXlIqWIWwivuhUA2heqBa",
    "expires_in": 3599.0,
    "refresh_token": "R9KzeZSnyo6ErTvYbPifehgsyIhDtdIhBp3XgJQKWcDo2ikZ8Vl2NlMV87d0KEIB",
    "token_type": "bearer"
}
```

### Authenticating Using an Access Token

Once you obtain an access token it can be used to access the protected Nuxeo resources with a request header or a query parameter. Like below using `curl`:

```
curl -H "Authorization: Bearer ACCESS_TOKEN" https://NUXEO_SERVER/nuxeo/api/v1/path/default-domain
```

```
curl https://NUXEO_SERVER/nuxeo/api/v1/path/default-domain?access_token=ACCESS_TOKEN
```

**Related Documentation**

- [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_authentication-and-user-management_index)
- [Using OpenID / OAuth2 in Login Screen](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_using-openid-oauth2-in-login-screen_index)
- [OAuth2 Resource Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_oauth2-endpoint_index)
