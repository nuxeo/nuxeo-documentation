---
"ft:title": "Allowed Hosts Configuration"
"ft:originId": "nuxeo_nxdoc_2023_allowed-hosts-configuration_index"
---
<!-- source: nxdoc\2023\allowed-hosts-configuration\index.html -->

Nuxeo allows you to filter HTTP requests by their standard `host`, `x-forwarded-host` and specific [`nuxeo-virtual-host`](https://doc.nuxeo.com/nxdoc/2023/configuration-parameters-index-nuxeoconf/#nuxeovirtualhost) headers values against a whitelist. Unknown values will lead the HTTP request to be rejected with an `SC_BAD_REQUEST` status code.

## Expected behavior:

!!! Tip
    **Multiple headers filtering:** All *present* headers are always filtered. A mix of allowed and forbidden hosts in the different headers will be rejected. Which means, you don't need to fill all headers, only the filled ones must *all* be valid.


<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>host</th>
<th>x-forwarded-host</th>
<th>nuxeo-virtual-host</th>
<th>result</th>
</tr>
</thead>
<tbody>
<tr>
<td>OK</td>
<td>OK</td>
<td>null</td>
<td>OK</td>
</tr>
<tr>
<td>OK</td>
<td>KO</td>
<td>null</td>
<td>KO</td>
</tr>
<tr>
<td>OK</td>
<td>OK</td>
<td>OK</td>
<td>OK</td>
</tr>
<tr>
<td>OK</td>
<td>OK</td>
<td>KO</td>
<td>KO</td>
</tr>
</tbody>
</table>

## Sample configuration:

To setup the whitelist, override the `nuxeo.allowed.hosts` configuration property:

```
# this will always be included, even if not in the allowed list
nuxeo.url=http://localhost:8080/nuxeo
...
# default, allows everything
nuxeo.allowed.hosts=
# allows localhost only
nuxeo.allowed.hosts=localhost
# only allows localhost, myhost.org and also.myhost.org
nuxeo.allowed.hosts=myhost.org,also.myhost.org
```
