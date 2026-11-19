---
"ft:title": "Filtering Exposed Operations"
"ft:originId": "nuxeo_nxdoc_810_filtering-exposed-operations_index"
---
<!-- source: nxdoc\810\filtering-exposed-operations\index.html -->

Almost all registered operations and automation chains are exposed through a REST interface to be invoked by remote clients. The UI-specific operations are not exposed through REST since they require a web user interface to work.

For security reasons, you may want to prevent some operations from being accessed remotely, or only allow certain users to be able to invoke them.

The REST operation filters provide an [extension point](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_runtime-and-component-model_index) where you can register such security rules on what operations are exposed and for which users.

Here is an example of such an extension point:

```
<extension target="org.nuxeo.ecm.automation.server.AutomationServer" point="bindings">
  <binding name="Document.Delete" disabled="true"/>
  <binding name="audit" chain="true">
    <administrator>true</administrator>
    <secure>true</secure>
    <groups>members</groups>
  </binding>
</extension>
```

The above code is contributing two REST bindings - one for the atomic operation [`Document.Delete`](http://explorer.nuxeo.org/nuxeo/site/distribution/Nuxeo%20Platform-8.10/viewOperation/Document.Delete) which is completely disabled (by using the `disabled` parameter) and the second one is defining a security rule for the automation chain named `audit`.

The `chain` attribute must be set to `true` every time a binding refers to an automation chain and not to an atomic operation.

The second binding installs a guard that allows only requests made by an `administrator` user or by users from the `member` group **AND** the request should be made over a secured channel like HTTPS.

Here is the complete list of attributes and elements you can use in the extension:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Attribute / Element</th>
<th>Description</th>
<th>Default Value</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>name</code></td>
<td>The name of the operation or automation chain that should be protected.</td>
<td></td>
</tr>
<tr>
<td><code>chain</code></td>
<td><code>true</code> if the name refers to an automation chain, <code>false</code> otherwise</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>disabled</code></td>
<td>Whether or not to completely disable the operation from REST access. If set to <code>true</code> then all the other security rules will be ignored.</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>administrator</code></td>
<td>If set to <code>true</code> the operation is allowed if the user is an administrator.</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>groups</code></td>
<td>A comma separated list of groups of which the user should be member. If both <code>administrator</code> and <code>groups</code> are specified the user must be either from a group or an administrator.</td>
<td></td>
</tr>
<tr>
<td><code>secure</code></td>
<td>If <code>true</code> the request <strong>must</strong> be done through a secured channel like HTTPS. Even if the user is in the specific group the operation is not accessible if the connection is not secured.</td>
<td><code>false</code></td>
</tr>
</tbody>
</table>

**Related Documentation**

- [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_rest-api_index)
- [Command Resource Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_command-endpoint_index)
- [Operations Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_operations-index_index)
