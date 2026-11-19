---
"ft:title": "HOWTO: Insert a New Tab"
"ft:originId": "nuxeo_nxdoc_1010_how-to-new-tab_index"
---
<!-- source: nxdoc\1010\how-to-new-tab\index.html -->

In this tutorial you will learn how to add a new tab to your custom document type. This tab will help you to find other contracts created for the same contract owner. To do so, we'll be using a custom page provider linked to the Contract document type.

## Prerequisites

- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index) created in Nuxeo Modeler
- Make sure that the [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index) addon is installed on your instance.

Once you are all set, you can navigate to Modeler to start creating your search.

## Create a Page Provider

!!! Tip
    Jump between any Studio feature or menu in a snap by typing its name. This action can be triggered by clicking the **Jump To** option on the bottom left of your Studio project, or using the Ctrl + K / ⌘ + K shortcut.


1. In Studio Modeler, go to Customization, go to **Page Providers**, click on **New** and name it *otherContracts*.
2. In the Query filter add the following line `AND ecm:primaryType='Contract'`. This will enable to only search contract documents.<br> You should end up with something like this:

        ecm:mixinType != 'HiddenInNavigation' AND ecm:isVersion = 0 AND ecm:isTrashed = 0 AND ecm:primaryType='Contract'


Now we will add aggregates to customize the search.

**The search by owner of the contract:**

<img src="../images/contract-owner-vd_1.png" alt="image" width="250">

1. Add another new Predicates
2. Click on **Edit binding** and select `schema:contract` > `owner`

**The search by date range:**

<img src="../images/creation-date-range-vd_1.png" alt="image" width="250">

1. Next to **Aggregates** click on **Add** A popup window appears.
2. Fill the popup window like this:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Field</th>
    <th>dc:created</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Date Ranges</strong></td>
    <td><ul><li>Label: <code>Last year</code> From: <code>now-1y</code> To: <code>now-1M</code></li> <li>Label: <code>Last month</code> From: <code>now-1M</code> To: <code>now-7d</code></li> <li>Label: <code>Last week</code> From: <code>now-7d</code> To: <code>now-24H</code></li> <li>Label: <code>Last 24h</code> From: <code>now-24H</code> To: <code>now</code></li></ul></td>
    </tr>
    </tbody>
    </table>

3. Save your changes.

### Configure Layouts

Once you are all set, you can navigate to the Studio Designer to configure your layouts.

1. In **UI**, go to **Layouts** > **Page Providers** > **otherContracts**
2. Click on **form** and then **Configure**, it will automatically create the `nuxeo-othercontracts-search-form` layout.
3. Do the same with the **result** button, click on **Configure**, the `nuxeo-othercontracts-search-results` layout is created.

### Configure Labels

You now need to add your labels to your translations file to display them correctly in the UI. To do so:

1. Click on the **UI** table.
2. Click on **Translations**.
3. Use the default `messages.json` or create your own language.
4. Create a new entry in the JSON file with key `label.ui.aggregate.<label>` and the label as value. Here it's:

    - `"label.ui.aggregate.from_now-1y_to_now-1M":"Last year"`
    - `"label.ui.aggregate.from_now-1M_to_now-7d":"Last month"`
    - `"label.ui.aggregate.from_now-7d_to_now-24H":"Last week"`
    - `"label.ui.aggregate.from_now-24H_to_now":"Last 24H"`


You can now save your changes and go to the Designer.

## Create a Listing

Go to the Designer:

1. Click on **UI** > **Tabs**
2. Hover over the Create button <img src="../images/create_button_1.png" alt="image" width="20"> and select the **Listing** type <img src="../images/listing_button.png" alt="image" width="20">
3. Name it `other-contracts`.
4. Fill in the creation form like this:

    <img src="../images/other-contract.png" alt="image" width="450">

5. Fill in the **Element & Attributes** section like this:

    <img src="../images/other-contract-elements-attributes.png" alt="image" width="450">

6. Fill in the Filters section like this:

    1. **Current user has one of the permissions**: `Edit`
    2. **Current document has one of the types**: `Contract`

7. Save your changes.

You can now deploy your project on your instance and see what it looks like!

<img src="../images/other-contract-result.png" alt="image" width="500">
