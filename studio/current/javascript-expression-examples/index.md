---
"ft:title": "Javascript Expression Examples"
"ft:originId": "nuxeo_studio_javascript-expression-examples_index"
---
<!-- source: studio\javascript-expression-examples\index.html -->

Javascript expressions are useful in various use cases:

1. To create filters that can be used either from Nuxeo Studio Designer or directly in your code using the [nuxeo-filter](https://www.webcomponents.org/element/nuxeo/nuxeo-ui-elements/elements/nuxeo-filter) element, in the `expression` property.<br> They can be used to determine the suitable conditions to display an action, a menu from the left menu bar, any pages, and more globally, any element.
2. To implement specific business logic, you can use [Javascript expression](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation-scripting_index) in your custom automation chains and also in the Polymer section of your element.
3. To map parameters from a page provider NXQL query into the corresponding variables. In this context, Javascript variables need to be provided as a Javascript object, e.g. `{"key1": "value1", "key2": "value2"}`. For a detailed example using them, you may refer to [How to Display a Children Documents Listing](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-display-children-documents-listing_index).

Here is a list of the main Javascript expressions:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Criteria</th>
<th>Javascript Expression</th>
<th>Corresponding Content View Query Parameter</th>
</tr>
</thead>
<tbody>
<tr>
<td>Document title</td>
<td><code>document.title</code></td>
<td>#{currentDocument.dc.title}</td>
</tr>
<tr>
<td>Document id</td>
<td><code>document.uuid</code></td>
<td>#{currentDocument.id}</td>
</tr>
<tr>
<td>Document type</td>
<td><code>document.type</code></td>
<td>#{currentDocument.type}</td>
</tr>
<tr>
<td>Document name</td>
<td><code>document.path.substr(document.path.lastIndexOf(&#x27;/&#x27;) + 1)</code></td>
<td>#{currentDocument.name}</td>
</tr>
<tr>
<td>Document version</td>
<td><code>document.properties[&#x27;uid:major_version&#x27;]</code> <br> <code>document.properties[&#x27;uid:minor_version&#x27;]</code></td>
<td>#{currentDocument.uid.major_version} <br> #{currentDocument.uid.minor_version}</td>
</tr>
<tr>
<td>Document property</td>
<td><code>document.properties[&quot;&lt;prefix&gt;:&lt;property_name&gt;&quot;]</code></td>
<td>#{currentDocument.&lt; prefix &gt;.&lt; property_name &gt;}</td>
</tr>
<tr>
<td>Document is a version (not a live document)</td>
<td><code>document.isVersion()</code></td>
<td>#{currentDocument.isVersion}</td>
</tr>
<tr>
<td>Document has facet</td>
<td><code>document.facets.indexOf(&#x27;facet&#x27;)</code></td>
<td>#{currentDocument.hasFacet(&#x27;facet&#x27;)}</td>
</tr>
<tr>
<td>User ID</td>
<td><code>user.id</code></td>
<td>#{currentUser.name}</td>
</tr>
<tr>
<td>User email</td>
<td><code>user.email</code></td>
<td>#{currentUser.email}</td>
</tr>
<tr>
<td>User has permission on <code>document</code></td>
<td><code>user.hasPermission(document, &#x27;&lt;permission&gt;&#x27;)</code></td>
<td>#{nxd:hasPermission(document, &#x27;&lt; permission &gt;&#x27;)}</td>
</tr>
<tr>
<td>Group membership</td>
<td><code>user.properties.groups.indexOf(&#x27;&lt; groupname &gt;&#x27;)</code></td>
<td>#{currentUser.isMemberOf(&#x27;&lt; groupname &gt;&#x27;)</td>
</tr>
</tbody>
</table>

You can get more attributes from the Expression Editor available in Nuxeo Studio Modeler:

<img src="../images/dd577c29-14f4-429a-a9e6-016b0fe0f6dd.png" alt="Javascript Expression Document" width="450">

<img src="../images/b48eed3f-7868-4c9f-9c54-357fb4f11bab.png" alt="Javascript Expression User" width="450">

!!! Tip
    **More options:** You can also use [Special NXQL Properties](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index) to build your expressions, and the [Functions object](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_use-of-mvel-in-automation-chains_index).


From this list, you can compose some conditions:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Condition</th>
<th>Javascript Expression</th>
</tr>
</thead>
<tbody>
<tr>
<td>Document is a picture and the user has right permission</td>
<td><code>doc.type !== &#x27;Picture&#x27; &amp;&amp; user.hasPermission(doc, &#x27;Write&#x27;)</code></td>
</tr>
<tr>
<td>Document doesn&#x27;t have the &quot;Retention&quot; facet or its major version is under 1.0</td>
<td><code>document.facets.indexOf(&quot;Retention&quot;) &lt; 0 || doc.properties[&#x27;uid:major_version&#x27;] &lt;= 1</code></td>
</tr>
<tr>
<td>User doesn&#x27;t belong to the <code>external</code> group</td>
<td><code>user.properties.groups.indexOf(&#x27;external&#x27;) &lt; 0</code></td>
</tr>
</tbody>
</table>
