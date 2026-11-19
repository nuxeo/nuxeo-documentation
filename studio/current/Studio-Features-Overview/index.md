---
"ft:title": "Studio Features Overview"
"ft:originId": "nuxeo_studio_Studio-Features-Overview_index"
---
<!-- source: studio\Studio-Features-Overview\index.html -->

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Studio Feature</th>
<th>Extension point/Contribution</th>
<th>Default merge behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td>Branding</td>
<td>PluggableAuthenticationService#loginScreen/loginScreenConfig</td>
<td>Override</td>
</tr>
<tr>
<td>Schema</td>
<td>TypeService#schema/schema</td>
<td>Override</td>
</tr>
<tr>
<td>Document Type</td>
<td>TypeService#doctype/doctype</td>
<td>Merge (selectable in UI)</td>
</tr>
<tr>
<td>Facet</td>
<td>TypeService#doctype/facet</td>
<td>Override</td>
</tr>
<tr>
<td>Life Cycle</td>
<td>LifeCycleService#lifecycle/lifecycle</td>
<td>Override</td>
</tr>
<tr>
<td>Structure Template</td>
<td>ContentTemplateService#factoryBinding/factoryBinding</td>
<td>Override (selectable in UI)</td>
</tr>
<tr>
<td>Workflow</td>
<td>service#routeModelImporter</td>
<td>Override</td>
</tr>
<tr>
<td>Page Provider</td>
<td>PageProviderService#providers/genericPageProvider</td>
<td>Override</td>
</tr>
<tr>
<td>Elasticsearch Mapping</td>
<td>ElasticSearchComponent#elasticSearchIndex/elasticSearchIndex</td>
<td>Merge</td>
</tr>
<tr>
<td>Automation Chain</td>
<td>OperationServiceComponent#chains/chain</td>
<td>Not Allowed (will fail at deployment)</td>
</tr>
<tr>
<td>Automation Scripting</td>
<td>AutomationScriptingComponent#operation/scriptedOperation</td>
<td>Override</td>
</tr>
<tr>
<td>Event Handler</td>
<td>OperationServiceComponent#event-handlers/handler</td>
<td>Merge</td>
</tr>
<tr>
<td>Document Template</td>
<td>ResourceService#resources/resource</td>
<td>Override</td>
</tr>
<tr>
<td>Mail Template</td>
<td>NotificationService#templates/template</td>
<td>Override</td>
</tr>
<tr>
<td>Permission</td>
<td>SecurityService#permissions/permission and SecurityService#permissionsVisibility/visibility</td>
<td>N/A and Merge</td>
</tr>
<tr>
<td>Users &amp; Groups</td>
<td>GenericDirectory#directories/directory</td>
<td>Merge (but dataFile is overridden)</td>
</tr>
<tr>
<td>Vocabulary</td>
<td>GenericDirectory#directories/directory</td>
<td>Merge (but dataFile is overridden)</td>
</tr>
<tr>
<td>Web Services Filtering</td>
<td>AutomationServer#bindings/binding</td>
<td>Override</td>
</tr>
</tbody>
</table>
