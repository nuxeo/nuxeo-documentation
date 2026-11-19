---
"ft:title": "Web UI Upgrade Notes"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-upgrade-notes_index"
---
<!-- source: nxdoc\2021\web-ui-upgrade-notes\index.html -->

!!! Tip
    **Upgrade Notes:** This page mentions how to do a technical upgrade. Have a look at the [release notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes_index) to see what's new.


## Upgrading Web UI from LTS 2019 to LTS 2021

### Polymer 3 Migration

#### High Level Overview

Migrating to Polymer 3 is fairly transparent. Quoting the [Polymer dev team](https://polymer-library.polymer-project.org/3.0/docs/about_30#api-changes):

> The Polymer 3.0 API is almost 100% backward compatible with Polymer 2.x—the only changes are removing APIs related to HTML Imports (such as importHref), and converting Polymer's API to be module-based rather than globals-based.
>

#### Studio Projects

Studio configuration is made to be compatible and does not need to be migrated. If you did add customization in your project, see below for further details. Otherwise you can consider your project safe to use.

#### HTML Imports

Nuxeo added a compatibility layer to keep HTML imports working. There is no need to update HTML imports done in your code.

#### ES Modules

Because Polymer 3 relies on ES Modules, it no longer loads HTML files through HTML imports, which would set Polymer objects into the global `Polymer` namespace. Therefore, methods and objects that were available under the `Polymer` namespace will not work by default anymore: e.g. there is no `Polymer.dom.*`, you are supposed to do this instead:

```
import { dom } from '@polymer/polymer/lib/legacy/polymer.dom.js';
```

In order to keep compatibility, Nuxeo [exports some of the previous options](https://jira.nuxeo.com/browse/NXP-28411):

- `Polymer.dom()` => `@polymer/polymer/lib/legacy/polymer.dom.js`
- `Polymer.Async.*` => `@polymer/polymer/lib/utils/async.js`
- `Polymer.Debouncer` => `@polymer/polymer/lib/utils/debounce.js`
- `Polymer.importHref` => `@nuxeo/nuxeo-ui-elements/import-href.js`

You can keep using them, although we recommend limiting the imports to the subset that is required in order to get a better overall performance and to keep your code cleaner.

Further examples of exposed options in global namespace include:

- Iron Behaviors (see [NXP-28375](https://jira.nuxeo.com/browse/NXP-28375))
- Moment library (see [NXP-28401](https://jira.nuxeo.com/browse/NXP-28401))
- Routing override (see [WEBUI-15](https://jira.nuxeo.com/browse/WEBUI-15))
- Polymer Templatizer (see [WEBUI-69](https://jira.nuxeo.com/browse/WEBUI-69))

### Workflow Task Endpoint is Paginable

The *ActionContext* variable *does not* contain anymore an array called *tasks* with all the tasks available for the current user/group.

This means that all contributions relying on the existence of *tasks* array on *ActionContext* won't work properly and need to be adapted to use the new approach.

The new options available for the task endpoint to manage that pagination are the following:

- `currentPageIndex`: Index of the current page query (long)
- `offset`: Offset of the page to retrieve. If set, the 'currentPageIndex' parameter is ignored (long)
- `pageSize`: Size of the page to retrieve. Ignored if offset set query (long)
- `maxResults`: Maximum results to retrieve (long)
- `sortBy`: Property to sort by, for example 'dc:title' (string)
- `sortOrder`: Sort order, accepts 'asc' or 'desc', default is 'desc' (string)

The `workflowModelName` parameter is deprecated as it requires to retrieve all tasks in order to check their properties, hindering performance.

From now on, retrieving tasks needs to be made using a paginable approach. Some methods in the `DocumentRoutingService` have been deprecated to reflect that change and should be updated.

### Nuxeo Dropzone API Change

As of [NXP-28263](https://jira.nuxeo.com/browse/NXP-28263), `nuxeo-dropzone` exposes a new API that allows the element to be bound to a document field through the *value property*, which is more consistent with the API exposed by the other widgets. The previous API is deprecated but still supported (see [NXP-29391](https://jira.nuxeo.com/browse/NXP-29391)).

### Routing Behavior API Change

In order to support navigation by document UID ([WEBUI-14](https://jira.nuxeo.com/browse/WEBUI-14)) and cross repository navigation ([ELEMENTS-1211](https://jira.nuxeo.com/browse/ELEMENTS-1211)), the API of the Web UI Routing Behavior was extended. Previously, methods like `urlFor()` and `navigateTo()` would make use of two arguments:

```
// generates the URL to browse to the doc document
urlFor('browse', doc.path)

// navigates the UI to the browse view of the doc document
navigateTo('browse', doc.path)
```

Currently, the recommended way to use these methods is by passing the document object as the only argument:

```
// generates the URL to browse to the doc document
urlFor(doc)

// navigates the UI to the browse view of the doc document
navigateTo(doc)
```

In this format, a router resolver defined at the application level is used to compute the URLs. Although still supported, the previous format should only be used if there's the explicit need to specify the route.

For more information, please check the [Web UI Routing](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-routing_index) page.

### Use of Atomic Permissions

Several elements of Nuxeo Web UI and Nuxeo Elements were updated to make use of `atomic permissions` instead of composite permissions. This was once one of the major causes to fork actions elements, which should now be reverted (see [WEBUI-5](https://jira.nuxeo.com/browse/WEBUI-5)).

### Missing Labels on Actions Menu

Starting from 10.3, Nuxeo introduced an `actions menu` to wrap document actions (see [NXP-25146](https://jira.nuxeo.com/browse/NXP-25146)). Projects that forked action elements or have custom actions based on code from 9.10 won’t display a label unless they are upgraded as described in the documentation. This is mostly a cosmetic change, as actions will still work as they previously did, without the label.

### Reference to Invalid Packages in the Project

The reference to packages that no longer exist, such as `nuxeo-dam` or `nuxeo-spreadsheet`, or the presence of JSF specific contributions, might cause conflicts and prevent a project from working properly.

#### Nuxeo Dam Addon Integrated in Nuxeo Server

Nuxeo DAM no longer exists as an addon and its contributions are now default on Web UI. If you are using it in Nuxeo Studio, you will see the Nuxeo DAM in the removed addons list when upgrading your project through the application definition page.

<img src="../images/b47d5c8b-c1ba-4d2a-ab0b-8b8378d73c8d.png" alt="Package removal in Studio&#x27;s Application Definition" width="650">

#### Spreadsheet Addon Integrated in Nuxeo Server

Spreadsheet addon is now loaded by default but the button contribution is disabled. Users can rely on Studio Designer to re-enable the `spreadSheet` *button* in the `RESULTS_ACTIONS` slot (see [WEBUI-90](https://jira.nuxeo.com/browse/WEBUI-90)).

<img src="../images/b8fd28dd-0272-43b1-a083-dfde295c312b.png" alt="Spreadsheet package enable button in Designer" width="650">

### Rich Text Editor Uses QuillJS by Default

Since [ELEMENTS-1124](https://jira.nuxeo.com/browse/ELEMENTS-1124) and [NXP-28691](https://jira.nuxeo.com/browse/NXP-28691), [Quill](https://quilljs.com) is used as the solution for the rich text editor in Web UI instead of Alloy. Quill is more powerful and provides an overall better experience.

In LTS 2019, this change is already [available as an option](https://jira.nuxeo.com/browse/WEBUI-291). Feel free to activate it to test the editor and to allow your users to get accustomed to it before migrating.

### Upgrade Webdriver IO

The new version of Web UI introduces an upgrade on Webdriver IO, to its latest version, v7. With this upgrade there are a few things to consider when migrating:

#### Delete babel-preset-env

Projects relying on `babel-preset-env`, usually via a local `.babelrc` file, can now be deleted.

#### Cucumber v7 Update

With the latest Cucumber version, we need to make sure our imports are also updated from:

```
import { Given, When, Then } from 'cucumber';
```

to:

```
import { Given, When, Then } from '@cucumber/cucumber';
```

#### The New findElements

Webdriver IO 7 is using `findElements` as the new `elements` selector. To search for multiple elements on the page, starting from the root we now need to change:

```
const res = elements(...).value;
```

to:

```
const res = elements(...);
```

#### Node.js Supported Version Range

Our Functional Test Framework is now compatible with Node.js versions higher than `10.23` and lower than `15.0`.

### Breaking Changes

#### Cropper.js No Longer Shipped by Default on Web UI

Cropper is no longer part of our dependencies, as it was the case on previous versions of Web UI.

In case your project has a dependency on it, please consider the following steps:

1. Download the package from [cropper.js website](https://fengyuanchen.github.io/cropperjs/) and find two files called `cropper.min.js` and `cropper.min.css`;
2. In your Studio project, switch to Designer and click on the "Resources" tab;
3. Create a folder called `cropper` and upload `cropper.min.js` and `cropper.min.css` to it;
4. In your main bundle, add the following code:

         <link rel="stylesheet" href="cropper/cropper.min.css">
         <script src="cropper/cropper.min.js"></script>

5. Deploy the project to your server;
6. Check on your browser dev tools for the presence of Cropper.js in the global namespace:

         window.Cropper;


The console should return Cropper.js main function, thus confirming the presence of the package in the project.

#### BROWSER_ACTIONS Slot Removal

The `BROWSER_ACTIONS` nuxeo slot was removed under [NXP-26184](https://jira.nuxeo.com/browse/NXP-26184). It was already deprecated since Web UI 0.9 and had no known usage. It was replaced by the `RESULTS_SELECTION_ACTIONS` slot.

#### Forked nuxeo-document-content Might Lose Selection Actions

Since [NXP-25345](https://jira.nuxeo.com/browse/NXP-25345), Nuxeo Web UI introduced the ability to override selection actions. Elements that were forked from an older version of `nuxeo-document-content` and that override the `selectionActions` native slot with new content will be missing the contributions to the `RESULTS_SELECTION_ACTIONS` nuxeo slot. This can be rectified by adding the desired actions to the new slot, and by deleting the following piece of code:

```
<div slot=“selectionActions”>
  <nuxeo-slot slot=“BROWSE_ACTIONS” model=“[[browseActionContext]]“></nuxeo-slot>
</div>
```

#### nuxeo-picture-document-page Being Displayed on Doctypes Using the Picture Facet

Since [NXP-25740](https://jira.nuxeo.com/browse/NXP-25740), the `nuxeo-picture-document-page` is now displayed for documents with `Picture` **facet** instead of documents with `Picture` **type**. This means that on migrated projects, the `nuxeo-picture-document-page` might be displayed on documents where it was not expected. If this is not desirable, the contribution can simply be overridden to only display the page for documents with `Picture` **type**:

```
<nuxeo-slot-content name="pictureDocumentViewPage" slot="DOCUMENT_VIEWS_PAGES" order="5">
  <template>
    <nuxeo-filter document="[[document]]" type="Picture">
      <template>
        <nuxeo-picture-document-page name="view" document="[[document]]"></nuxeo-picture-document-page>
      </template>
    </nuxeo-filter>
  </template>
</nuxeo-slot-content>
```

### Deprecations

#### nuxeo-document-history Element

The use of `nuxeo-document-history` was deprecated in favor of `nuxeo-audit-search`.

#### Labels

Since [WEBUI-116](https://jira.nuxeo.com/browse/WEBUI-116), the `document history` and `audit page` use the same component and the new prefix `audit`. The following are some examples of the deprecated labels and their replacement:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Deprecated labels</th>
<th>New Labels</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>documentHistory.category</code></td>
<td><code>audit.category</code></td>
</tr>
<tr>
<td><code>documentHistory.comment</code></td>
<td><code>audit.comment</code></td>
</tr>
<tr>
<td><code>documentHistory.date</code></td>
<td><code>audit.date</code></td>
</tr>
<tr>
<td><code>documentHistory.filter.after</code></td>
<td><code>audit.filter.after</code></td>
</tr>
<tr>
<td><code>documentHistory.filter.before</code></td>
<td><code>audit.filter.before</code></td>
</tr>
</tbody>
</table>

#### CSS Variables

Deprecated variables should be replaced by the new ones on themes and custom elements making use of them:

- `--nuxeo-document-content-min-height`

    - in favor of `--nuxeo-document-content-height` (affects `nuxeo-document-content`).

- `--nuxeo-document-trash-content-min-height`

    - in favor of `--nuxeo-document-trash-content-height` (affects `nuxeo-document-trash-content`).

- `--nuxeo-document-creation-form-icon-width` and `--nuxeo-document-creation-form-icon-height`

    - in favor of the mixin `--nuxeo-document-create-selection-icon` (affects `nuxeo-document-create`).

- `--nuxeo-document-creation-form-icon-width` and `--nuxeo-document-creation-form-icon-height`

    - in favor of the `--nuxeo-document-create-selection-icon` (see [NXP-27037](https://jira.nuxeo.com/browse/NXP-27037)).


Additionally, the variable `--nuxeo-results-view-min-height` (added in 11.1 [NXP-27652](https://jira.nuxeo.com/browse/NXP-27652)) was removed and can now be safely deleted from your themes or elements.

#### Testing Helpers

With the extraction of the test helpers to a shared package (see [ELEMENTS-1153](https://jira.nuxeo.com/browse/ELEMENTS-1153)), the `login test helper` was deprecated in favor of the `MockClient`.

#### Slot Property in nuxeo-slots

Since [ELEMENTS-1012](https://jira.nuxeo.com/browse/ELEMENTS-1012), `nuxeo-slot` name is now defined by the `name` property, instead of `slot`.

### Drop Support for Edge Legacy

Starting from LTS 2021, Nuxeo Web UI no longer supports *Microsoft Edge Legacy*. See [here](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-overview_index) for the complete list of supported browsers.

## Upgrading to Web UI 3.0.20

### Improved Flexibility for Data Table Configuration

In order to provide the flexibility needed by our customers to cover both cases where a lot of content can be put in a cell (e.g., tens of tags or values) and cases where scrollbars are better avoided, we changed the way the element can be configured.

The `data-table-column` element now exposes a property named `overflow`. It controls how cells content is displayed when larger than their column and is configurable on a per column basis.

Authorized values are auto (display an horizontal scrollbar inside the cells when necessary, recommended for multivalued properties) or hidden (hide overflowing content, recommended for finer control over display).

The default value is set to hidden, in order to keep a consistent behavior with previous releases and to let developers decide where horizontal scrollbars should appear specifically.

Your existing configuration needs to be updated if you intend to display a horizontal scrollbar for specific columns.

Since this change should help with managing the various cases to display cell content, we reverted a previous change that was enforcing a minimum size for a column. You can again define a specific size for any column.

[[ELEMENTS-1576](https://jira.nuxeo.com/browse/ELEMENTS-1576)] <br>[[ELEMENTS-1570](https://jira.nuxeo.com/browse/ELEMENTS-1570)]

### Date-picker Shows a Clear Date Button

The `nuxeo-date-picker` element now shows again a button that allows a user to reset the date with a single click. This brings back a missing feature for users coming from LTS 2019 where this button was present.

Since this is considered an experience improvement, this behavior is enabled by default. The button can be hidden by setting the property `hideClearDateButton` to `true` on the element.

[[ELEMENTS-1569](https://jira.nuxeo.com/browse/ELEMENTS-1569)]

## Upgrading to NodeJS 18

Starting from Web UI version `3.0.31` (released in March 2024), Nuxeo Web UI will upgrade its requirements for its functional tests stacks and accessibility tests stack. Any UI functional tests written in your project using NodeJS 14 or lower will need to be migrated to NodeJS 18.

### Why Are You Doing This?

This change is necessary to keep our stack up to date and secure.

### What Is the Impact? Does It Impact My Projects?

This is a transparent technical change in one of our dependencies that serves us to automatically test the addon before we deliver it. It does NOT have any impact on your end except a potential code change if you specifically built custom functional tests for your UI on top of our own tooling.

The code of your functional tests will require an update only if ALL of these conditions apply:

- Your project includes one or more UI functional tests.
- These UI functional tests leverage the [functional test stack provided by Nuxeo Web UI](https://github.com/nuxeo/nuxeo-web-ui/tree/maintenance-3.0.x/ftest).
- These UI functional tests are written using a version of NodeJS < 18.

Otherwise, you can safely ignore this notice.

### How Can I Test and Get Ready?

First, you will need to get the appropriate version and source code to test this out.

A dedicated version of Nuxeo Web UI is provided for you to test this change. To leverage it, you need to request the following package in your dependencies: `nuxeo-web-ui-3.0.30-SNAPSHOT`

If your instance is not connected to internet, you can also retrieve this [Web UI NodeJS 18 upgrade test package for LTS 2021](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-web-ui?version=3.0.30-SNAPSHOT) directly from the marketplace.

The [related source code](https://github.com/nuxeo/nuxeo-web-ui/releases/tag/v3.0.30-rc.7) is available on GitHub.

With this, you should be able to update your code. The biggest change from NodeJS 14 to NodeJS 18 is that all tests need to be written using asynchronous methods. Nuxeo Web UI default tests will use this logic, and you need to adapt your own tests to follow.

### What Happens if I'm Not Ready in Time?

If you are not ready by the time this new version of Web UI is released, you can stay on your current Nuxeo Web UI version until you are ready to upgrade by explicitly setting a dependency to `nuxeo-web-ui-3.0.29`. That means you will not benefit from new fixes and features brought to Nuxeo Web UI until then.

Nuxeo Server can still be updated independently with newer versions to benefit from the latest updates, fixes and potential security fixes.

### Can I Upgrade to LTS 2021 Without Doing This First?

This change can be done separately from a technical upgrade to LTS 2021 and will most likely not impact you at all. You should first check if there is a code change for you to do with our guidelines above.

If a code change is required and you are in the process of upgrading from LTS 2019, you can first upgrade Nuxeo Web UI to version `3.0.29`. Any UI functional test that you wrote will remain compatible: LTS 2021 uses NodeJS 14 for its functional tests but provides a compatibility layer for tests written with previous NodeJS versions all the way to NodeJS v10. Once that your UI functional tests are compatible with NodeJS 18, you can then switch to the latest Nuxeo Web UI version.
