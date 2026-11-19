---
"ft:title": "Migration Services"
"ft:originId": "nuxeo_studio_migration-services_index"
---
<!-- source: studio\migration-services\index.html -->

The JSF UI to Web UI migration tool is a safe and automated way to create an equivalent Web UI configuration based on your existing JSF UI configuration.

To process the JSF UI to Web UI migration:<br> From Studio Modeler, go to **Configuration menu** > **Migration Services**.

<img src="../images/studio-early-access-migration-services.png" alt="image" width="650">

The migration tool is designed to reduce the effort needed to transition to [Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).

Migration tool creates the updated configuration in a dedicated branch, and does not delete anything. This lets you:

- review what the result looks like at your leisure and possibly launch the migration again,
- keep working on your master branch and/or other branches if you want to,
- delete the additional configuration that was generated partially or totally (just remove features or delete the branch).

Once the migration done, a detailed report is created in **Migration Services** so that you can check the results.

<img src="../images/migration-services-report.png" alt="image" width="650">

!!! Tip
    **part of early access program:**

    JSF UI to Web UI migration tool is available through our early access program, offering stable features you can co-create with us as they are only partially complete.

    - Not a member of it yet? [Learn about its benefits, what's planned and how to get in](https://docs.hyland.com/access?ft:originId=nuxeo_studio_early-access-program_index).
    - Already a member? Help us co-creating it by [telling us about your experience](https://docs.google.com/forms/d/e/1FAIpQLSdoDfpJOnFwkxHAHOk5aq5KHh9myxF6fISugnMzVmvuQSp-fw/viewform?usp=pp_url).


## Migration Scope

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Items</th>
<th>Migration State</th>
</tr>
</thead>
<tbody>
<tr>
<td>Document layouts</td>
<td>✓</td>
</tr>
<tr>
<td>Workflow tasks layouts</td>
<td>✓</td>
</tr>
<tr>
<td>Form layouts</td>
<td>✓</td>
</tr>
<tr>
<td>Content views that do not reference a table layout</td>
<td>✓</td>
</tr>
<tr>
<td>User actions</td>
<td>✓</td>
</tr>
<tr>
<td>Tabs</td>
<td>N/A</td>
</tr>
<tr>
<td>Translation files</td>
<td>N/A</td>
</tr>
<tr>
<td>Content views that reference a table layout</td>
<td>N/A</td>
</tr>
</tbody>
</table>

This scope is subject to change, feel free to [let us know about your experience](https://docs.google.com/forms/d/e/1FAIpQLSdoDfpJOnFwkxHAHOk5aq5KHh9myxF6fISugnMzVmvuQSp-fw/viewform?usp=pp_url).

## Processing Migration

!!! Caution
    **working during migration:** Although it is possible, we recommend not to work while the migration is happening. Any configuration you would do in that time frame would not be taken into account by the migration tool, and could lead to conflicts if you decide to merge changes afterwards.


### Launching Migration

If your project benefits from branch management:<br> In **Source Control**, go to **Branch Management**, checkout the branch you want to migrate:

1. In **Configuration**, go to **Migration Services**.
2. Click on **Start Migration**.<br> A pop-up appears to ensure you want to start migrating.
3. Click **OK** to confirm.

<img src="../images/migration-services-jsf-to-web-ui-screen.png" alt="image" width="650">

!!! Note
    If you are using the intermediate or advanced commit modes, you need to discard or commit and push any work in progress before the migration can be launched.


Migration can be launched as many times as you wish: for example, to allow you to test changes made on your JSF UI configuration or benefit from new features that have been added to the migration tool.

!!! Caution
    If you don't have the branch management enabled, the branch created for the migration will be deleted and created again with every migration attempt, resulting in the loss of any changes made into it that would have not been merged yet.


### Reviewing Changes

When the migration is finished, a report is available in **Migration Services**.

<img src="../images/migration-services-access-report.png" alt="image" width="650">

Click on **Access Report** to see and easily search through the result in order to find any particular information.

The report provides a summary of the migration. Details for each component of your project are displayed, with descriptions and recommendations when errors occurred.

It also provides information concerning the migration itself, such as the tool version, source branch, result branch, source tag, destination tag and date.

### Integrating Changes

Results appear in a branch indicated in the **Previous Migration** list.

- To check the result of your migration, go to **Source Control** and **Branch Management**.
- To switch to the new branch, press **Checkout** on it.

The migration process does not delete any configuration but it adds more configuration that might be slightly updated. For example, to enforce a good practice such as putting constraints expressed only in your layouts back at schema level. The configuration produced can be reviewed and changed if needed, at your own pace.

To merge the changes, follow the usual [feature implementation process](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-implement-features-using-branches_index). If your project benefits from branch management features, you can also take advantage of the [configuration review process](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-review-nuxeo-studio-configuration_index) to ease the merge.

The JSF UI configuration can be hidden when you are ready to migrate. For more information, see the removing JSF UI Configuration section.

### Discarding Changes

If your project benefits from branch management, everytime you launch a migration, a branch is created.

If you don't benefit from branch management, a branch is created the first time you launch a migration. It is deleted and created again with every migration, involving the loss of the previous migration.

To discard changes, revert to the tag made before the migration was triggered.

### Removing JSF UI Configuration

If you are satisfied with the result, you can finalize the migration to Web UI in the branch where the release used in production will be created.

In **Settings**, click on **Application Definition**, remove the JSF UI dependency and click on **Save Changes**.

JSF UI related configuration will be hidden in Studio and kept outside from your deployed configuration. If you change your mind, just add it back and your JSF UI configuration will be back.
