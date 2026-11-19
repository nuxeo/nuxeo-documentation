---
"ft:title": "Error Handling"
"ft:originId": "nuxeo_nxdoc_810_error-handling_index"
---
<!-- source: nxdoc\810\error-handling\index.html -->

The Nuxeo API communicates error messages through standard HTTP status codes paired with exception details.

You can find more details about standard HTTP status codes on:

- [The official W3C documentation](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)
- [The dedicated Wikipedia page](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

Two modes are available:

- Simple (without exception stack trace)
- Extended (with exception stack trace)

Simple mode is activated by default. The extended mode can be configured through a parameter (in [nuxeo.conf](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_configuration-parameters-index-nuxeoconf_index)): `org.nuxeo.rest.stack.enable=true`.

## Properties

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Value</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>entity-type</code></td>
<td>string</td>
<td>&#x27;exception&#x27; (in the case of exceptions)</td>
</tr>
<tr>
<td><code>code</code></td>
<td>string</td>
<td>The technical exception identity (Java class)</td>
</tr>
<tr>
<td><code>status</code></td>
<td>integer</td>
<td>The HTTP status of the error response</td>
</tr>
<tr>
<td><code>message</code></td>
<td>string</td>
<td>A human-readable message about the error</td>
</tr>
<tr>
<td><code>stacktrace</code></td>
<td>string</td>
<td>The entire stack trace in one string</td>
</tr>
<tr>
<td><code>exception</code></td>
<td>JSON object</td>
<td>The entire stack trace wrapped into a JSON Object</td>
</tr>
</tbody>
</table>

## Exception Example

Here is an example of an exception when fetching a missing document.

### Simple Mode

JSON Response

```
{
  "entity-type": "exception",
  "code": "org.nuxeo.ecm.webengine.model.exceptions.WebResourceNotFoundException",
  "status": 404,
  "message": "Failed to get document /wrongID"
}
```

### Extended Mode

```
{
  "entity-type": "exception",
  "code": "org.nuxeo.ecm.webengine.model.exceptions.WebResourceNotFoundException",
  "status": 404,
  "message": "Failed to get document /wrongID",
  "stacktrace": "org.nuxeo.ecm.webengine.WebException: Failed to get document /wrongID\n\tat org.nuxeo.ecm.webengine.WebException.newException(WebException.java[.........]",
  "exception": {
    "className": "org.nuxeo.ecm.webengine.model.exceptions.WebResourceNotFoundException",
    "cause": {
      "className": "org.nuxeo.ecm.core.model.NoSuchDocumentException",
      "cause": null,
      "message": "No such document: No such document: /wrongID",
      "localizedMessage": "No such document: No such document: /wrongID",
      "stackTrace": [
      [.................................]
      ]
    }
  }
}
```

!!! Note
    The Automation Client requires the full stack trace by default. So compatibility has been kept and all automation client calls will activate the extended mode. All calls with accepted media type `application/json+nxentity` will activate stack trace display.


### Mode Activation API

For testing purposes, you can activate the extended mode by adding this code snippet:

```
JsonFactoryManager jsonFactoryManager = Framework.getLocalService(JsonFactoryManager.class);
if (!jsonFactoryManager.isStackDisplay()) {
    jsonFactoryManager.toggleStackDisplay();
}
```

To toggle the display mode (simple or extended) during runtime execution, you can:

- Use the Automation `JsonStack.ToggleDisplay` Operation (Administrator role only) Example:

    cURL Call

        curl -H 'Content-Type:application/json+nxrequest' -X POST -d '{"params":{},"context":{}}' -u Administrator:Administrator http://NUXEO_SERVER:8080/nuxeo/api/v1/automation/JsonStack.ToggleDisplay

- Use the following endpoint URL in your browser (Administrator role only)

    Type into your browser address

        http://NUXEO_SERVER/nuxeo/site/automation/doc/toggleStackDisplay
