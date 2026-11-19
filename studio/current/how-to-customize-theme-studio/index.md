---
"ft:title": "HOWTO: Create Themes"
"ft:originId": "nuxeo_studio_how-to-customize-theme-studio_index"
---
<!-- source: studio\how-to-customize-theme-studio\index.html -->

Nuxeo Studio Designer enables you to create a new theme featuring your logo, background and colors, and to set it as the default theme of your application.

### Creating a Theme

1. In Studio Designer, go to **UI** > **Themes**.
2. Click on <img src="../images/89bd65c2-a6ca-482f-8e35-abd94c098fee.png" alt="Create button " width="30"> and enter a name for the new theme.
3. In **Start from**, select one of the four default themes of Web UI (default, dark, light or kawaii). The selected theme will be the base for the new theme.
4. Click **CREATE**.

You are now in the Theme Editor, where you can customize the new theme to fit your application.

<img src="../images/db4e33e2-8a6c-4097-8db4-e8402c33f875.png" alt="Theme editor without resources " width="600">

### Selecting Resources

On the right of the theme Editor, select resources that can be displayed in your application by clicking on <img src="../images/593bc8b8-2f0c-41c2-abc8-9b3084b5710a.png" alt="Upload Resources " width="30"> for each element.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Type</th>
<th></th>
<th>Format</th>
</tr>
</thead>
<tbody>
<tr>
<td>Logo</td>
<td>Logo for the theme</td>
<td>.png</td>
</tr>
<tr>
<td>Background</td>
<td>Background image</td>
<td>.png</td>
</tr>
<tr>
<td>Screenshot</td>
<td>Preview of your theme displayed for users under <strong>User Settings</strong> &gt; <strong>Preferences</strong> in Web UI</td>
<td>.jpg</td>
</tr>
<tr>
<td>Resources</td>
<td>Additional resources relevant to your theme</td>
<td></td>
</tr>
</tbody>
</table>

<img src="../images/fc88a27a-da92-49b9-b41f-bad19f86f0d0.png" alt="Theme editor with resources" width="600">

Save your changes and go back to **UI** > **Themes**. The themes you created are noticeable by the badge **CUSTOM**. You can filter the themes you created by clicking **Only Custom** at the top-right of the screen.

<img src="../images/f0769792-ea5a-4f70-ab23-4b8d30f6efc5.png" alt="Custom Badge" width="600">

### Setting a Theme as Default

You can set a theme you created as the default theme of your application. It will be loaded instead of the default preset theme in Web UI at the first login of users.

**From the Theme Editor:**

1. At the top-right of your screen, go to **Name**.
2. Check the box **Set this theme as default**.
3. Save your changes.

<img src="../images/e3a6e577-ce03-4477-8c00-2300128e5ae8.png" alt="Set as default in Theme Editor" width="600">

**From Themes:**

1. In **Studio Designer**, go to **UI** > **Themes**.
2. Hover over the theme and click on **Set as Default**.

<img src="../images/945cc098-b43a-44b3-b83b-861dc8b8b291.png" alt="Set as default theme list" width="600">

The Theme you set as Default is noticeable by the badge **DEFAULT**.

### Reusing a Custom Theme

You can use a custom theme as a base for another theme.

1. In **Studio Designer**, to go **UI** > **Themes**.
2. Hover over a theme and click on **Copy**. The copy of your theme is created.
3. Rename it and change it as needed.
4. Save your changes.
