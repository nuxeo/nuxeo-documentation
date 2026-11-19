---
"ft:title": "NEV 10.6.9"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-6-9_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-6-9\index.html -->

## What's new in NEV 10.6.9

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.6.9</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.4.2.NX1.6</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>October 29th 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

### Improvements

#### Make Tomcat keepAliveTimeout Setting Configurable

In order to avoid 504 gateway timeout exceptions, we changed the default keepAliveTimeout setting and allow to configure it.

New parameters are available to configure the Tomcat Connector of the Previewer:

```
TOMCAT_HTTP_CONNECTOR_CONNECTION_TIMEOUT=20000
TOMCAT_HTTP_CONNECTOR_KEEP_ALIVE_TIMEOUT=65000
```

See [NEV-499](https://jira.nuxeo.com/browse/NEV-499).

#### Make Tomcat Access Log Customizable

In order to improve customization and also allow the Previewer Tomcat Access logs to be available on DataDog, we made some changes:

- The Tomcat AccessLog pattern has changed to include the thread name.
- New environment variables are available to customize the Tomcat AccessLogValve:

        TOMCAT_ACCESS_LOG_DIRECTORY=logs
        TOMCAT_ACCESS_LOG_PATTERN=%h %l %u %t %I &quot;%r&quot; %s %b [%D]
        TOMCAT_ACCESS_LOG_MAX_DAYS=-1


See [NEV-494](https://jira.nuxeo.com/browse/NEV-494).
