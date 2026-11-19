---
"ft:title": "HOWTO: Configure Searches"
"ft:originId": "nuxeo_nxdoc_2023_web-ui-search_index"
---
<!-- source: nxdoc\2023\web-ui-search\index.html -->

After having created your own [document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-document-layouts_index) you will probably want to create your own search.

Learn how to create a new search screen with an icon in the left menu. The search will be compose of a full text search, a search by date range, a search by owners and finally by tags.

!!! Tip
    Watch the related courses on Hyland University:<br> [Course on Searches with Nuxeo Studio Modeler & Designer](https://university.hyland.com/courses/e4141)<br> [Video on a simple Nuxeo Project Creation](https://university.hyland.com/courses/e4114)

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/web-ui-search-university.png" alt="image" width="450"> -->


## Prerequisites

- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index) created in Nuxeo Modeler
- Make sure that the [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index) addon is installed on your instance.

Once you are all set, you can navigate to Nuxeo Studio to start creating your search.

## Create a Page Provider

The first step is to create a [page provider](https://docs.hyland.com/access?ft:originId=nuxeo_studio_page-providers_index) in Studio Modeler.

In **Configuration**, go to **Page Providers**, click on **New** and name it `Search`.

**The full text search:**

<img src="../images/6d9c814a-febc-41e9-82b2-7ab55a78ea1c.png" alt="full-text-vd.png" width="250">

1. Next to **Predicates** click on **Add**.<br> A popup window appears.
2. Click on **Edit binding** and select `schema:system` > `fulltext`.
3. Save your changes.

**The search by date range:**

<img src="../images/4ce1b16a-6422-4f43-87f2-e6e1f2bea0d0.png" alt="creation-date-range-vd.png" width="250">

1. Next to **Aggregates** click on **Add**.<br> A popup window appears.
2. Fill the popup window like this:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Aggregate Type</th>
    <th>Date Range</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Field</strong></td>
    <td>dc:created</td>
    </tr>
    <tr>
    <td><strong>Date Ranges</strong></td>
    <td><ul><li>Label: <code>Last year</code> From: <code>now-1y</code> To: <code>now-1M</code></li> <li>Label: <code>Last month</code> From: <code>now-1M</code> To: <code>now-7d</code></li> <li>Label: <code>Last week</code> From: <code>now-7d</code> To: <code>now-24H</code></li> <li>Label: <code>Last 24h</code> From: <code>now-24H</code> To: <code>now</code></li></ul></td>
    </tr>
    </tbody>
    </table>


**The search by tags:**

<img src="../images/6325dccd-6998-4daa-85e5-b2537e74bc75.png" alt="tags-search-vd.png" width="250">

1. Add another new Predicates.
2. Click on **Edit binding** and select `schema:system` > `tag[]`.

**The search by owner of the contract:**

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/contract-owner-vd.png" alt="image" width="250"> -->

1. Add another new Predicates.
2. Click on **Edit binding** and select `schema:contract` > `owner`.
3. Save your changes.

Now, click on **Configure layouts in Designer** at the top-right of your screen. You are now in Studio Designer, where you can configure the layouts of your Search.

## Create a Search Layout

In the Studio Designer, you are now in the **UI** tab, under **Layouts** > **Page Providers**. You will find the page provider created previously.

!!! Tip
    Jump between any Studio feature or menu in a snap by typing its name. This action can be triggered by clicking the **Jump To** option on the bottom left of your Studio project, or using the Ctrl + K / ⌘ + K shortcut.


Two layouts are available. Let's edit the **form** layout first.

1. Click on **form**, then **Configure**.<br> The form layout is now displayed in bold. On the right, in the properties catalog, the elements that we defined in Studio are displayed.
2. Click on the **System Fulltext** element on the main view, you can edit the label in the left catalog to display `Full text`. You can do the same with the other elements.

Let's configure the **results** layout now.

1. On the left menu, click on **results**, then **Configure**.
2. It automatically creates the result view by default (grid and table). Leave it like this and click on **Save**.

You now need to add your labels to your translations file to display them correctly in the UI.<br> To do so:

1. Click on the **UI** table.
2. Click on **Translations**.
3. Use the default `messages.json` or create your own language.
4. Create a new entry in the JSON file with key `label.ui.aggregate.<label>` and the label as value. Here it's:

        {
           "label.ui.aggregate.from_now-1y_to_now-1M":"Last year",
           "label.ui.aggregate.from_now-1M_to_now-7d":"Last month",
           "label.ui.aggregate.from_now-7d_to_now-24H":"Last week",
           "label.ui.aggregate.from_now-24H_to_now":"Last 24H"
        }


## Create a New Drawer Item

The next step is to add a button in the drawer menu to display the search screen.

1. Go back to your `Search` page provider, in Modeler.
2. In the **Bind more elements** section, select **Drawer item search** to create your menu item.
3. Fill in the page like this:

    - Name: Contract
    - Available: enabled
    - Label: `Contracts`
    - Icon: `icons:assignment`
    - provider: `Search`
    - schemas: `dublincore`, `contract`
    - search-name: `search`

4. Click on **Show Advanced Options**:

    - auto: enabled

5. Save your changes, deploy your Studio project on your instance and you're done :)

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/result-search-screen-vd.png" alt="image" width="350"> -->

## Going Further

### Visually Configure Table Results Layout

In Studio Designer's layout tab:

1. Go back to your **Search** page provider results layout configuration.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/pp-results-menu.png" alt="image" width="122"> -->

2. Edit the table layout configuration.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/pp-results-table-config.png" alt="image" width="344"> -->

3. You will be taken to the element's configuration. From there, click on the **Switch to Table Editor** icon at the bottom of the page.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/switch-table-editor.png" alt="image" width="155"> -->


You are now in the table editor.

Each result column is shown with the corresponding field and element. Clicking on an element will display its properties on the right side of the screen so that you can configure it.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/pp-table-editor-element-properties.png" alt="image" width="621"> -->

More columns can be added using drag and drop from the catalog on the right side of the screen. For each column, the label can be edited directly and translated by entering the `[[i18n('your.translation.key')]]` pattern.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/pp-table-editor-layout.png" alt="image" width="650"> -->

Columns can be reordered by drag and dropping them around.

Finally, when hovering on a column, you can use additional icons to configure them:

- <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/icon-arrows.png" alt="image" width="25"> --> The arrows icon toggles the possibility to sort results using this column.
- <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/icon-eye.png" alt="image" width="25"> --> The eye icon toggles the default visibility of the column. If you make it optional, it won't appear by default but can be made visible by users in Web UI. When made visible, it will be placed exactly where you put it in your configuration.
- <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/icon-trash.png" alt="image" width="25"> --> The trash icon deletes the column.

When you are finished, click on **Save work in progress** at the top right of the screen.

## Technical Overview

### Overriding Existing Nuxeo Web UI Search

Nuxeo Web UI comes with the *Default Search* and *Expired Search* both plugged on server side page providers [default_search](https://github.com/nuxeo/nuxeo/blob/9.10/nuxeo-features/nuxeo-search/nuxeo-search-core/src/main/resources/OSGI-INF/search-pageprovider-contrib.xml#L6) and [expired_search](https://github.com/nuxeo/nuxeo/blob/9.10/nuxeo-features/nuxeo-search/nuxeo-search-core/src/main/resources/OSGI-INF/search-pageprovider-contrib.xml#L150) by default.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Default search</th>
<th>Expired search</th>
</tr>
</thead>
<tbody>
<tr>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/DEFAULT_SEARCH.png" alt="" width="400"> --></td>
<td><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/EXPIRED_SEARCH.png" alt="" width="400"> --></td>
</tr>
</tbody>
</table>

Within the Web UI, a search is composed of 2 main parts:

- the search form displayed on the left in the drawer panel.
- the search result panel displayed on the right in the main content.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/SEARCH_COMPOSITION.png" alt="image" width="600"> -->

The search form itself has 2 rendering modes:

- `filter mode` where you can set filter and criteria. Each time a filter changes, it updates the results displayed in the main container.
- `queue mode` where search results are displayed with a vertical scroll (like in the expired search screenshot above).

A toggle button allows you to switch between `filter mode` and `queue mode`.

The search form is a dynamically loaded element. For instance, [nuxeo-default-search-form.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/default/nuxeo-default-search-form.html) and [nuxeo-default-search-results.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/default/nuxeo-default-search-results.html) contribute to the *Default Search* form and results layouts and the [nuxeo-expired-search-form.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/expired/nuxeo-expired-search-form.html) and [nuxeo-expired-search-results.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/expired/nuxeo-expired-search-results.html) contribute to the *Expired Search* form and results layouts.

```
$NUXEO_SERVER/nxserver/nuxeo.war/ui% tree
.
├── document
│   ├── ...
├── elements.html
├── favicon.ico
├── i18n
│   ├── ...
├── images
│   ...
├── index.jsp
├── manifest.json
├── nuxeo-admin
│   ├── ...
├── nuxeo-dam
│   ├── ...
├── nuxeo-drive
│   ├── ...
├── nuxeo-home.html
├── nuxeo-liveconnect
│   ├── ...
├── nuxeo-user-group-management
│   ├── ...
├── search
│   ├── nuxeo-saved-search-actions.html
│   ├── nuxeo-search-form.html
│   ├── default
│   │   ├── nuxeo-default-search-form.html
│   │   ├── nuxeo-default-search-results.html
│   ├── expired
│   │   ├── nuxeo-expired-search-form.html
│   │   ├── nuxeo-expired-search-results.html
├── ...
...
```

Referring to [Web UI deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-deployment_index) documentation, you can override these [nuxeo-default-search.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/default/nuxeo-default-search-form.html) and [nuxeo-expired-search-form.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/expired/nuxeo-expired-search-form.html) in order to customize the *Default Search* and *Expired Search* filter form. To do so, your own marketplace must deploy and override the proper HTML files in `$NUXEO_SERVER/nxserver/nuxeo.war/ui/search`.

### Add New Searches

You can insert a new search in the left drawer menu the same exact way you insert any slot contribution to it, by using the [DRAWER_ITEMS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-slots_index) slot.

#### The DAM Example

The [Nuxeo DAM](https://github.com/nuxeo/nuxeo-dam/blob/9.10/nuxeo-dam-web-ui/src/main/resources/web/nuxeo.war/ui/nuxeo-dam/nuxeo-dam.html) addon defines its own `Asset Search` with the following:

```
<nuxeo-slot-content name="damSearchMenuButtons" slot="DRAWER_ITEMS" order="45">
  <template>
    <nuxeo-menu-icon id="assetsSearchButton" name="assetsSearch" icon="icons:perm-media" label="dam.assets.heading">
    </nuxeo-menu-icon>
  </template>
</nuxeo-slot-content>
```

And the corresponding [DRAWER_PAGE](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-slots_index) slot, containing a `nuxeo-search-form` element.

```
<nuxeo-slot-content name="damSearchMenuButtons" slot="DRAWER_PAGES">
  <template>
    <nuxeo-search-form name="assetsSearch" search-name="assets" auto display-auto-control
                       provider="assets_search"
                       schemas="dublincore,common,uid,thumbnail"></nuxeo-search-form>
  </template>
</nuxeo-slot-content>
```

Here are some explanations about `nuxeo-menu-icon` and `nuxeo-search-form` properties:

```
name="assets"
```

The `name`property links the `nuxeo-menu-icon`to the `nuxeo-search-form`, so that clicking the former will trigger the latter to show.

```
search-name="assets"
```

The `search-name` property defines the name of the search and it is used to support the for the dynamic loading of the search-form as follows:

Navigating to `/search/assets` will display the search form and search results defined by [nuxeo-assets-search-form.html](https://github.com/nuxeo/nuxeo-dam/blob/9.10/nuxeo-dam-web-ui/src/main/resources/web/nuxeo.war/ui/search/assets/nuxeo-assets-search-form.html) and [nuxeo-assets-search-results.html](https://github.com/nuxeo/nuxeo-dam/blob/9.10/nuxeo-dam-web-ui/src/main/resources/web/nuxeo.war/ui/search/assets/nuxeo-assets-search-results.html). This is only possible because they follow the following convention:

- they are both located on the `$NUXEO_SERVER/nxserver/nuxeo.war/ui/search/assets` which has the same name as the `search-name` property
- the name of [nuxeo-assets-search-form.html](https://github.com/nuxeo/nuxeo-dam/blob/9.10/nuxeo-dam-web-ui/src/main/resources/web/nuxeo.war/ui/search/assets/nuxeo-assets-search-form.html) and [nuxeo-assets-search-results.html](https://github.com/nuxeo/nuxeo-dam/blob/9.10/nuxeo-dam-web-ui/src/main/resources/web/nuxeo.war/ui/search/assets/nuxeo-assets-search-results.html) are in the form `nuxeo-{searchName}-search-form.html` and `nuxeo-{searchName}-search-results.html` respectively where `{searchName}` is `assets`, matching the `search-name` property of the `nuxeo-search-form` element, and are both placed on the `assets` directory mentioned above.

```
search-name="assets"
```

Please refer to the [Web UI routing](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-routing_index) documentation for further details.

```
icon="icons:perm-media"
```

defines the icons to be displayed in the left drawer menu.

```
label="dam.assets.heading"
```

is the key label to be retrieved from [i18n](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-managing-translations_index) resources to be used as tooltip in the left drawer menu.

#### Meaningful Properties When Defining Your Own Search

As just explained, to create a search, you just need to deploy a new `nuxeo-{searchName}-search.html` element in your `$NUXEO_SERVER/nxserver/nuxeo.war/ui/search/{searchName}` directory and add it as a slot contribution using the `nuxeo-search-form` element. However, it is important that these elements provide the proper information to perform the search.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/nuxeo-search-form.html#L383">provider</a></td>
<td>The name of the page provider to be used, defined server side.</td>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-web-ui-bundle.html#L366">default_search</a> page provider</td>
</tr>
<tr>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/nuxeo-search-form.html#L402">schemas</a></td>
<td>A comma-separated value list of schema names to be fetched when loading documents retrieved by the search.</td>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-web-ui-bundle.html#L366">schemas</a> needed for default search</td>
</tr>
<tr>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/nuxeo-search-form.html#L408">queue</a></td>
<td>Boolean property. If true, then the queue will be displayed by default instead of search filters.</td>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-web-ui-bundle.html#L377">expired_search</a> displays a queue by default</td>
</tr>
<tr>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/nuxeo-search-form.html#L494">auto</a></td>
<td>Boolean property. If <code>true</code>, automatically executes the search each time a param is changed.</td>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-web-ui-bundle.html#L366">auto</a> search</td>
</tr>
<tr>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/nuxeo-search-form.html#L259">label</a></td>
<td>String property. The key to the <code>i18n</code> label to be shown as the search title</td>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-web-ui-bundle.html#L379">expiredSearch.expiredDocuments</a> search</td>
</tr>
<tr>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/search/nuxeo-search-form.html#L479">search-name</a></td>
<td>String property. The name of the search layout, as explained above</td>
<td><a href="https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-web-ui-bundle.html#L377">expired</a> name-search</td>
</tr>
</tbody>
</table>

**Nuxeo Studio Community Cookbook**

- [Custom Searches with Highlight](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/highlight)
