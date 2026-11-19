---
"ft:title": "Special HTTP Headers"
"ft:originId": "nuxeo_nxdoc_2021_special-http-headers_index"
---
<!-- source: nxdoc\2021\special-http-headers\index.html -->

In order to have more control over REST API Calls, you can use the following special Nuxeo HTTP headers.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>HTTP Header</th>
<th>Default Value</th>
<th>Description</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>X-NXVoidOperation</code></td>
<td>false</td>
<td>Force server to return no content (like a void operation).</td>
<td><code>X-NXVoidOperation: true</code> <br> Can be useful when dealing with blobs to avoid having the blob output sent back to the client.</td>
</tr>
<tr>
<td><code>Nuxeo-Transaction-Timeout</code></td>
<td>30</td>
<td>Specify the duration of the transaction timeout (seconds)</td>
<td><code>Nuxeo-Transaction-Timeout: 300</code> <br> (Sets timeout for 5 minutes for longer transactions)</td>
</tr>
<tr>
<td><code>properties</code></td>
<td>*</td>
<td>Filter properties so the returned document contains only data from the specified schemas</td>
<td><code>properties: dublincore, file</code> <br> (<code>*</code> Returns data from all schemas)</td>
</tr>
<tr>
<td><code>Repository</code></td>
<td>default</td>
<td>Specify the repository name if it has been changed or if you have multiple repositories</td>
<td><code>Repository: myCustomRepositoryName</code></td>
</tr>
<tr>
<td><code>enrichers.document</code></td>
<td></td>
<td>Request further information in the response. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_content-enrichers_index">(Content Enrichers)</a> for more details.</td>
<td><code>enrichers.document: &quot;thumbnail&quot;</code> <br> (Returns related thumbnail of the document)</td>
</tr>
<tr>
<td><code>X-Versioning-Option</code></td>
<td>NONE</td>
<td>Increment minor or major version and returns versioned document</td>
<td><code>X-Versioning-Option: MAJOR</code></td>
</tr>
<tr>
<td><code>source</code></td>
<td></td>
<td>Set this property in document context data to be used for automatic source-based versioning. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_versioning_index">source-based versioning</a> for more details.</td>
<td><code>source: REST</code></td>
</tr>
<tr>
<td><code>fetch.document</code></td>
<td></td>
<td>Load additional parts of an object with entity-type <code>document</code></td>
<td><code>fetch.document: value1, value2,...</code> <br> See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_document-json-extended-fields_index">Document JSON and Extended Fields</a> for more details on accepted values.</td>
</tr>
<tr>
<td><code>depth</code></td>
<td>children</td>
<td>Control aggregation depth</td>
<td><code>depth: children</code> <br> Accepted values: <code>root</code>, <code>children</code>, <code>max</code>. <br> See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_parameterizing-reusing-marshallers_index">Aggregating Marshallers and Avoiding Infinite Loops</a> for more details.</td>
</tr>
<tr>
<td><code>nx_es_sync</code></td>
<td>false</td>
<td>Force ElasticSearch synchronous indexing during a REST call</td>
<td><code>nx_es_sync: true</code></td>
</tr>
<tr>
<td><code>skipAggregates</code></td>
<td>false</td>
<td>Tell the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-endpoints_index">search endpoint</a> to skip elasticsearch aggregate computation, if any, to speed up the query</td>
<td><code>skipAggregates: false</code></td>
</tr>
</tbody>
</table>

## Learn More

- Test these headers on your local instance with [Nuxeo API Playground](http://nuxeo.github.io/api-playground/) (see documentation to configure your local instance).

**Related Documentation**

- [JSON Marshalling](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_json-marshalling_index)
- [Ngnix bug](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_http-and-https-reverse-proxy-configuration_index)
