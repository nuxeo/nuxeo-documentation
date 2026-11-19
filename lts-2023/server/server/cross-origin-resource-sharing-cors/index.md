---
"ft:title": "Cross-Origin Resource Sharing (CORS)"
"ft:originId": "nuxeo_nxdoc_2023_cross-origin-resource-sharing-cors_index"
---
<!-- source: nxdoc\2023\cross-origin-resource-sharing-cors\index.html -->

If you perform cross-domain requests from any JavaScript client to access WebEngine resources or [Automation APIs](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-automation-concepts_index), there's a chance that your browser will block it. CORS allows you to communicate with Nuxeo from another domain using `XMLHttpRequests`.

Nuxeo uses a filter to handle those cases. It's based on [Vladimir Dzhuvinov's universal CORS filter](http://software.dzhuvinov.com/cors-filter.html), and allows you to configure on which URLs cross-origin headers are needed. You'll be able to configure each URL independently.

## Configuration

Here is the list of all [optional] contribution attributes.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Attribute name</th>
<th>Description / Possible Values</th>
<th>Default value</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>allowGenericHttpRequests</code></td>
<td>If false, only valid and accepted CORS requests are allowed (strict CORS filtering).<br> <code>true</code> | <code>false</code></td>
<td><code>true</code></td>
</tr>
<tr>
<td><code>allowOrigin</code></td>
<td>The whitespace-separated list of origins that the CORS filter must allow.<br> <code>*</code> | <code>http://example.com http://example.com:8080</code></td>
<td><code>*</code></td>
</tr>
<tr>
<td><code>allowSubdomains</code></td>
<td>If true, CORS filter will allow requests from any origin which is a sub-domain origin of the allowed origins.<br> <code>true</code> | <code>false</code></td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>supportedMethods</code></td>
<td>The list of the supported HTTP methods.<br> <code>*</code> | comma-separated list of HTTP methods</td>
<td><code>GET, POST, HEAD, OPTIONS</code></td>
</tr>
<tr>
<td><code>supportedHeaders</code></td>
<td>The names of the supported author request headers.<br> <code>*</code> | comma-separated list of headers</td>
<td><code>*</code></td>
</tr>
<tr>
<td><code>exposedHeaders</code></td>
<td>The list of response headers other than simple response headers that the browser should expose to the author of the cross-domain request through the <code>XMLHttpRequest.getResponseHeader()</code> method.<br> <code>*</code> | comma-separated list of headers</td>
<td><code>*</code></td>
</tr>
<tr>
<td><code>supportsCredentials</code></td>
<td>Indicates whether user credentials, such as cookies, HTTP authentication or client-side certificates, are supported.<br> <code>true</code> | <code>false</code></td>
<td><code>true</code></td>
</tr>
<tr>
<td><code>maxAge</code></td>
<td>Indicates how long the results of a preflight request can be cached by the web browser, in seconds.<br> <code>integer</code></td>
<td><code>-1</code></td>
</tr>
</tbody>
</table>

## Verifying That the Contribution Is Taken into Account

To debug your CORS configuration, use a `cURL` request and look at the response. If you haven't blocked the OPTIONS method, you should test with the preflight request for an expected POST request:

Simulate preflight request

```
curl --verbose -H "Origin: http://www.nuxeo.com" -H "Access-Control-Request-Method: POST" -H "Access-Control-Request-Headers: X-Requested-With" -X OPTIONS http://NUXEO_SERVER/nuxeo/site/foobar/upload
```

With the default configuration, preflight's response looks like this:

Default response

```
< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: http://www.nuxeo.com
< Access-Control-Allow-Credentials: true
< Access-Control-Allow-Methods: HEAD, POST, GET, OPTIONS
< Access-Control-Allow-Headers: X-Requested-With
< Content-Length: 0 
```

The `Access-Control-Allow-*` headers contain the expected values.

## Examples

Here is an example of the simplest contribution, allowing cross-domain requests on the whole `foobar` site:

Simplest contribution

```
<extension target="org.nuxeo.ecm.platform.web.common.requestcontroller.service.RequestControllerService" point="corsConfig">
    <corsConfig name="foobar" supportedMethods ="GET,POST,HEAD,OPTIONS,DELETE,PUT">
      <pattern>/nuxeo/.*</pattern>
    </corsConfig>
</extension>
```

A `fooly` complete contribution would look like:

Fooly contribution

```
<extension target="org.nuxeo.ecm.platform.web.common.requestcontroller.service.RequestControllerService" point="corsConfig">
    <corsConfig name="fooly" allowGenericHttpRequests="true"
      allowOrigin="http://example.com http://example.com:8080"
      allowSubdomains="true" supportedMethods="GET"
      supportedHeaders="Content-Type, X-Requested-With"
      exposedHeaders="X-Custom-1, X-Custom-2"
      supportsCredentials="false" maxAge="3600">
      <pattern>/fooly/site/.*</pattern>
    </corsConfig>
</extension>
```
