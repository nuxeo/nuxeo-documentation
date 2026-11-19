---
"ft:title": "HOWTO: Insert a New Search Tab"
"ft:originId": "nuxeo_nxdoc_2023_how-to-new-tab_index"
---
<!-- source: nxdoc\2023\how-to-new-tab\index.html -->

In this tutorial you will learn how to add a new tab to your custom document type. This tab will help you to find other contracts created for the same contract owner. To do so, we'll be using a custom page provider linked to the Contract document type.

## Prerequisites

- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index) created in Nuxeo Modeler.
- Make sure that the [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index) addon is installed on your instance.

Once you are all set, you can navigate to Modeler to start creating your search.

## Create a Page Provider

1. In Studio Modeler, go to **Configuration** > **Page Providers**; click on **New** and name it `otherContracts`.
2. In the Query filter add the following line `AND ecm:primaryType='Contract'`. This will enable to only search contract documents.<br> You should end up with something like this:

        ecm:mixinType != 'HiddenInNavigation' AND ecm:isVersion = 0 AND ecm:isTrashed = 0 AND ecm:primaryType='Contract'


Now we will add aggregates to customize the search.

**The search by owner of the contract:**

<img src="../images/b3dac2ef-6a71-49a6-9136-708e52f07b39.png" alt="contract-owner-vd.png" width="250">

1. Add another new Predicates.
2. Click on **Edit binding** and select `schema:contract` > `owner`.

**The search by date range:**

<img src="../images/263526ac-16b3-41e3-b45c-5a23c98405b0.png" alt="creation-date-range-vd.png" width="250">

1. Next to **Aggregates** click on **Add**.<br> A popup window appears.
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

Once you are all set, click on **Configure layouts in Designer** at the top-right of your screen. You are now in Studio Designer, where you can configure the layouts of your Search.

### Configure Layouts

1. In Studio Designer, go to **UI** > **Layouts** > **Page Providers**.<br> You will find the page provider created previously.
2. Click on **form** and then **Configure**, it will automatically create the `nuxeo-othercontracts-search-form` layout.
3. Click on **result** and then **Configure**, the `nuxeo-othercontracts-search-results` layout is created.

### Configure Labels

You now need to add your labels to your translations file to display them correctly in the UI. To do so:

1. In Studio Designer and from the **UI** tab, open the **Translations** menu.
2. Create a new `messages.json` file.
3. Create a new entry in the JSON file with key `label.ui.aggregate.<label>` and the label as value. Here it's:

        {
         "label.ui.aggregate.from_now-1y_to_now-1M":"Last year",
         "label.ui.aggregate.from_now-1M_to_now-7d":"Last month",
         "label.ui.aggregate.from_now-7d_to_now-24H":"Last week",
         "label.ui.aggregate.from_now-24H_to_now":"Last 24H"
        }


You can now save your changes and go to the Designer.

## Create a Listing

From the Page Provider screen for **otherContracts**:

1. In **Bind more elements**, select **Tab**.
2. Name it `other-contracts`.
3. Fill in the creation form like this:

    <img src="../images/3d8705d7-1e9a-4752-84b7-cdbad6942986.png" alt="other-contract.png" width="450">

4. Fill in the **Element & Attributes** section like this:

    <img src="../images/209e3f72-ef8e-4fe9-847c-2b9e07a8c0b0.png" alt="other-contract-elements-attributes.png" width="450">

5. Fill in the Filters section like this:

    - **Document has one of the types**: `Contract`
    - **User has at least one of the permissions**: `ReadWrite`

6. Save your changes.

You can now deploy your project on your instance and see what it looks like!

<img src="../images/2409057b-9813-479c-83f5-8d753ad6a8be.png" alt="other-contract-result.png" width="500">
