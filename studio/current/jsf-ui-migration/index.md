---
"ft:title": "Migrate Studio Project From JSF UI to Web UI"
"ft:originId": "nuxeo_studio_jsf-ui-migration_index"
---
<!-- source: studio\jsf-ui-migration\index.html -->

When migrating a Studio project from a JSF UI based application to a Web UI one, the configuration flow changes:

- Nuxeo Studio is divided into **Studio Modeler** for the backend logic and **Studio Designer** for all the user interface elements.
- When disabling the Nuxeo JSF UI as target package, some configuration screens may disappear from Nuxeo Studio Modeler (all the item specific to the JSF UI).

This page is a checklist to let you understand all the major impacts of a migration to Web UI. The needed migration actions are listed and classified by configuration category.

## Prerequisites

Before digging into the different configuration elements:

- Make sure that the Nuxeo Web UI is selected as target package in the [Application Definition](https://docs.hyland.com/access?ft:originId=nuxeo_studio_application-definition_index) screen.
- Check the [features overview](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_from-jsf-ui-to-web-ui_index) page for more information.

## Branding

- The login page configuration remains on Nuxeo Studio Modeler.
- The header, footer, colors and font defined in the Branding should be migrated into a new theme under **UI** > **Theme** in Studio Designer.
- Custom CSS is removed, which means that specific CSS contributions should be migrated either into a new theme or directly inside the corresponding element in the `<style>` section in your custom theme in Studio Designer.
- Workspace administration is no longer available in Web UI, which means that you can no longer specify a theme per workspace.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>JSF UI</th>
<th>Web UI</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/82bad3c2-0c33-4bb1-b974-00b4e599cd37.png" alt="migration-jsf-branding.png" width="450"></td>
<td><img src="../images/853d4c1e-7a48-4188-bc8e-1d35189b7ea4.png" alt="migration-webui-branding.png" width="450"></td>
</tr>
<tr>
<td colspan="2">Useful Links<a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_branding_index">&#8594; <strong>Studio Modeler - Branding configuration</strong></a><br> <a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-customize-theme-studio_index">&#8594; <strong>Studio Designer - HOWTO: Customize the Theme</strong></a></td>
</tr>
</tbody>
</table>

## Document Type Layouts

- All the document type layout contributions from the Create, View, Edit, Header layouts tabs should be moved to Nuxeo Studio Modeler, in **UI** > **Layouts** > **Local Document Types** or **Built-In Document Types**.
- The JSF UI View form corresponds to the Web UI Metadata Layout.
- The View Layout corresponds to the page section where is generally displayed the document preview and its additional information and actions.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>JSF UI</th>
<th>Web UI</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/bb78688a-5569-47f4-a542-43aa71824c6c.png" alt="migration-jsf-doctypes.png" width="400"></td>
<td><img src="../images/27358708-6873-4e9b-84bb-4ac0f5bc69ee.png" alt="migration-webui-doctypes.png" width="400"></td>
</tr>
<tr>
<td colspan="2">Useful Link<a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-define-a-document-type_index">&#8594; <strong>Studio Designer - Configuring Document Type Layouts</strong></a></td>
</tr>
</tbody>
</table>

## Workflow

The task form menu displayed from the Workflow template configuration screen in Studio Modeler is now in Studio Designer, in the **UI** > **Layouts** > **Workflows** section.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>JSF UI</th>
<th>Web UI</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/cbb07904-1bc1-4fdd-97ba-9b5cbe9fa068.png" alt="migration-jsf-wf.png" width="400"></td>
<td><img src="../images/20996a50-59af-4669-a6f5-8edcda8920e2.png" alt="migration-webui-wf.png" width="400"></td>
</tr>
<tr>
<td colspan="2">Useful Link<a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-workflow-tasks_index">&#8594; <strong>Studio Designer - HOWTO: Customize Workflow Task Layouts</strong></a></td>
</tr>
</tbody>
</table>

## Search

A search in Web UI is composed of a Page Provider in Studio Modeler and its associated form and result layouts in Studio Designer.

The **Listing & Views** menu (and therefore the **Content Views** and **Search** submenus) disappears, the configuration has to be migrated to Studio Designer, in the **UI** > **Layouts** > **Page Providers** section.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>JSF UI</th>
<th>Web UI</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/effe08d3-c45f-48ad-8e6e-bdbf829d7940.png" alt="migration-jsf-search.png" width="400"></td>
<td><img src="../images/d60bb870-e8ca-4b01-aed8-fb098e12b7af.png" alt="migration-webui-search.png" width="400"></td>
</tr>
<tr>
<td colspan="2">Useful Link<a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-search_index">&#8594; <strong>Studio Designer - HOWTO: Configure Searches</strong></a></td>
</tr>
</tbody>
</table>

## User Actions

User actions are specific to Nuxeo JSF UI. In Nuxeo Web UI, User actions are called Buttons and can be found under **UI** > **Buttons** menu.

These actions can either be linked to an automation chain (or an automation scripting) or a specific element.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>JSF UI</th>
<th>Web UI</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/31097120-29a7-44df-9daf-0bb105504099.png" alt="migration-jsf-useraction.png" width="400"></td>
<td><img src="../images/2a7dd331-425e-4b22-8cb5-99cf30f1b23c.png" alt="migration-webui-useraction.png" width="400"></td>
</tr>
<tr>
<td colspan="2">Useful Link<a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-insert-user-action_index">&#8594; <strong>Studio Designer - HOWTO: Configure a User Action</strong></a><br> <a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_javascript-expression-examples_index">&#8594; <strong>Javascript Expression Examples</strong></a></td>
</tr>
</tbody>
</table>

## Automation Chains

Automation chains are core logic and are only impacted by all operations from the Category **User Interface**. It corresponds to all operations prefixed by `Seam.*` or `Navigation.*`.

For these operations, specific properties are available from the Action elements, for example:

- `download`: it downloads the output of the automation operations
- `notification`: Text displayed in a notification
- `error-label`: Text displayed in case an error occurred when executing an automation chain.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>JSF UI</th>
<th>Web UI</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/fc6363a4-cd55-4fc0-aa00-3056d36fee79.png" alt="migration-jsf-automation.png" width="400"></td>
<td><img src="../images/6ac5fe3b-a07b-4c4a-93ba-8b416cdecb3c.png" alt="migration-webui-automation.png" width="400"></td>
</tr>
<tr>
<td colspan="2">Useful Link<a href="https://www.webcomponents.org/element/nuxeo/nuxeo-ui-elements/elements/nuxeo-operation-button">&#8594; <strong>Webcomponents Documentation - Nuxeo Operation Button Parameters</strong></a><br> <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-insert-user-action_index">&#8594; <strong>Studio Designer - HOWTO: Insert a User Action</strong></a></td>
</tr>
</tbody>
</table>

## Translations

Document type label and vocabulary entry label are still created from Studio Modeler and automatically replicated in Studio Designer in the main translation file (`messages.json`).<br>Document properties labels should be created in a translation file.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>JSF UI</th>
<th>Web UI</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/ec5a844e-0dee-4ba6-8a3b-406afdb8f3f9.png" alt="migration-jsf-translation.png" width="400"></td>
<td><img src="../images/611b80ec-4eb6-4342-92d7-ee808c5da3b8.png" alt="migration-webui-translation.png" width="400"></td>
</tr>
<tr>
<td colspan="2">Useful Link<a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-managing-translations_index">&#8594; <strong>Studio Designer - HOWTO: Manage Translations</strong></a></td>
</tr>
</tbody>
</table>

## XML Extensions

XML Extensions may not be impacted by the Web UI migration, except the one which refers to specific JSF UI components, as the following extension point for example:

```
<extension target="org.nuxeo.ecm.platform.actions.ActionService" point="actions"
```

## Going Further

A [Migration Service](https://docs.hyland.com/access?ft:originId=nuxeo_studio_migration-services_index) can be activated to migrate some Studio Configuration from JSF UI to Web UI. This migration tool is a safe and automated way to migrate your configuration to Web UI based on your existing JSF UI configuration.

Note that it will let you save time but depending on the complexity of your configuration, some manual actions will still be required
