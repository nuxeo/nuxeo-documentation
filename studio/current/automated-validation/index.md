---
"ft:title": "Automated Validation"
"ft:originId": "nuxeo_studio_automated-validation_index"
---
<!-- source: studio\automated-validation\index.html -->

Nuxeo Studio will perform some consistency check as soon as you configure some features, to be sure that, for instance, if it references another one, that other one has already been created or referenced in the registries. This page aims at referencing all the checks that are performed. You can add a comment at the end of this page for suggesting some additional checks.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Tab</th>
<th>Errors when...</th>
<th>Warnings when...</th>
<th>Comments</th>
</tr>
</thead>
<tbody>
<tr>
<td>Branding</td>
<td></td>
<td>logo image does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>login background image does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Content Model/Document Types</td>
<td>Definition</td>
<td>parent type does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Definition</td>
<td>one of selected extra schemas does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Definition</td>
<td>selected lifecycle does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Definition</td>
<td>one of selected container types does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Definition</td>
<td>one of selected sub types does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Definition</td>
<td>selected icon does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Definition</td>
<td>selected large icon does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Creation layout</td>
<td>creation layout has errors</td>
<td>creation layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td></td>
<td>View layout</td>
<td>view layout has errors</td>
<td>view layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td></td>
<td>Edit layout</td>
<td>edit layout has errors</td>
<td>edit layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td></td>
<td>Header layout</td>
<td>header layout has errors</td>
<td>header layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td></td>
<td>Summmary layout</td>
<td>summary layout has errors</td>
<td>summary layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td>Search And Listings/ContentViews</td>
<td>Query And Form</td>
<td>search layout has errors</td>
<td>search layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td></td>
<td>Results</td>
<td>result columns layout has errors</td>
<td>result columns layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td></td>
<td>Results</td>
<td>additional result columns layout has errors</td>
<td>additional result columns layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td>Search And Listings/Virtual Navigations</td>
<td>Virtual navigation</td>
<td>selected icon does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Virtual navigation</td>
<td>one of the referenced directories does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Virtual navigation</td>
<td>property to query on does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Results</td>
<td>result columns layout has errors</td>
<td>result columns layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td>Search And Listings/Advanced Search</td>
<td>Form</td>
<td>search layout has errors</td>
<td>search layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td></td>
<td>Results</td>
<td>result columns layout has errors</td>
<td>result columns layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td></td>
<td>Results</td>
<td>additional result columns layout has errors</td>
<td>additional result columns layout has warnings</td>
<td>see below for a more details on layout validation</td>
</tr>
<tr>
<td>Automation/Event Handlers</td>
<td></td>
<td>no selected operation</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>selected operation does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>one of selected document types for event handler activation does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Automation/User Actions</td>
<td></td>
<td>no selected operation</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>selected operation does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>one of selected permissions for action activation does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>one of selected document types for action activation does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>selected action category does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>selected action icon does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Automation/Automation Chains</td>
<td></td>
<td>one or more operations referenced by the chain is undefined</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>A Context.RunOperation operation reference an undefined operation chain</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>A Context.RunDocumentOperation operation reference an undefined operation chain</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>A Workflow.CreateTask operation reference an undefined operation chain</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>A Document.GetPrincipalEmails operation reference an undefined permission</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>A Document.GetUsersAndGroups operation reference an undefined permission</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th></th>
<th>A Document.SetLifeCycle operation reference an undefined lifecycle transition</th>
<th></th>
<th>the validation is done only on static field values (expressions are ignored)</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
<td>A Document.Create operation reference an undefined document type</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>A Document.GetParent operation reference an undefined document type</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>A Seam.CreateDocumentForm operation reference an undefined document type</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>A Document.Update operation reference undefined schema fields</td>
<td></td>
<td>the validation is done only on static field values (expressions are ignored)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Any parameter named &#x27;xpath&#x27; which is not an expression is validated to reference an existing schema field</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>Any expression containing <code>Document[&#x27;xpath&#x27;]</code> is validated to point to an existing schema field</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Roles and Permissions/Users &amp; Groups</td>
<td></td>
<td></td>
<td>The creation policy is set to &#x27;always&#x27;</td>
<td></td>
</tr>
<tr>
<td>Roles and Permissions/Permissions</td>
<td></td>
<td>one of the selected document types does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Advanced Settings/Web Services Filtering</td>
<td></td>
<td>one of the referenced operation chains does not exist</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

Layouts validation is detailed here:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Item</th>
<th>Errors when...</th>
<th>Warnings when...</th>
<th>Comments</th>
</tr>
</thead>
<tbody>
<tr>
<td>Widget</td>
<td>widget type is not filled</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>widget type does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>schema bound to the widget is missing or does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>schema prefix bound to the widget is missing or does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>field bound to the widget is missing or does not exist</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>field bound to the widget has a type that does not match the current field type</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>field bound to the widget is multivalued (or not) and that does not match the current field definition</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>widget type does not match the accepted types for bound field</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
