---
"ft:title": "HOWTO: Display a Children Documents Listing"
"ft:originId": "nuxeo_nxdoc_2023_how-to-display-children-documents-listing_index"
---
<!-- source: nxdoc\2023\how-to-display-children-documents-listing\index.html -->

In Nuxeo Web UI, if you want to build a custom page provider to retrieve children documents, for a folderish document type for example, you should use predicates instead of query parameters that were used on JSF UI side.

In this tutorial, you will learn to display interesting business properties when listing the children documents of a contract portfolio:

- Owner
- Policy
- Start date
- End date

## Prerequisites

- A [Contract document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-document-layouts_index)
- The Nuxeo [Web UI addon](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-web-ui) is installed on your instance.
- In Studio Modeler > **Settings** > **Application Definition**, make sure that Nuxeo Web UI is in the **Packages to Install** list.

## Create a Contract Portfolio

1. In Studio Modeler, go to **Configuration** > **Content Model** > **Document Types**.<br> Click on the **New** button.
2. Fill in the creation form as follows and click on **Next**:

    - **ID**: contractsPortfolio
    - **Extends**: Folder
    - **Label**: Contracts Portfolio

3. Fill in the Definition tab:

    - Select an icon for your portfolio, from your resources or from your desktop
    - **Accepted Children Types**: contract
    - **Document Facets**: Document is folderish

4. Save your changes by clicking on **Save** at the top right corner of the page.

Now click on **Configure layouts in Designer** at the top right of the page and configure the 5 layouts under your `contractsPortfolio` document type by clicking on **Configure Missing Layouts** at the bottom of the list and save your changes.

Optional: **You can configure the table layout of your folderish document:**

1. In the **view** layout, click **Edit**.
2. Select **nuxeo-results** and click **Edit** <img src="../images/c3c451b4-5953-4659-a98c-86e6d6affe16.png" alt="Edit icon folderish configuration" width="20">.<br> You are now in the Results Editor, where you can configure the table and the grid layouts for your document.
3. In **table**, click **Edit**.
4. At the bottom-right of your screen, click **Switch to table editor**.
5. Drag and drop in the Main View the properties your want to see as table headers.
6. Click **Save**.

<img src="../images/37d8c54d-cf66-431c-8464-cd0794a930da.png" alt="Table layout editor" width="600">

## Create a Page Provider

1. Now in Studio Modeler, under **Configuration**, Click on **Page Providers**, then on **New** button.
2. Fill in the creation form as follows and click on Next:

    - **Feature ID**: portfolioContent
    - **Use ElasticSearch Index**: Yes

3. Fill in the query filter like this:

         ecm:mixinType != 'HiddenInNavigation'
         AND ecm:isVersion = 0
         AND ecm:isTrashed = 0

4. Add a predicate on field: `Schema` > `System` > `ParentId` and take note of the name that has been given to it (likely to be `system_parentId`)

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-display-children-documents-listing/portfolioContent-web-ui-modeler.png" alt="image" width="650"> -->

!!! Tip
    Contrary to JSF UI, parameters are not inserted in the query then resolved using MVEL query parameters. Instead, we use predicates to define parameters in Modeler and resolve them using JavaScript in Designer.


## Configure a Listing

1. In Modeler, on your portfolioContent page provider, click on **Configure layouts in Designer** at the top-right of the screen. You are now in Studio Designer.
2. On the **results** field, click on **Configure**.
3. On the **table** results listing, click on **Edit**.
4. At the bottom right of the page, click on **Switch to table editor**.
5. Remove the **Modified** and **last Contributor** columns by clicking on the delete icon <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/icon-trash.png" alt="image" width="20"> -->.
6. In the right column, select **contract** > **owner : string** in *view* mode and drag and drop it after the title column.
7. Do the same with the **contract** > **policy : string**, **contract** > **start : date** and **contract** > **endDate : date**. <br>
8. On the **Owner** and **Policy** column, click on the eye icon <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-search/icon-eye.png" alt="image" width="20"> -->.<br> The 2 columns become grey. We will see after the deployment what this feature does.

    You should end up with the following screen:<br>

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-display-children-documents-listing/portfolioContentListing-table-editor.png" alt="image" width="650"> -->

9. Save your changes by clicking on the **Save** button at the top right of the page

## Create a Tab

1. In Designer, on your portfolioContent page provider screen, in Bind more elements, select **Tabs**.
2. Fill in the page like this:

    - **Name**: portfolioContentListing
    - **Label**: Content
    - **Order**: 1
    - **Provider**: portfolioContent
    - **Schemas**: dublincore, contract
    - **Search-name**: portfoliocontent

3. Unfold the down arrow at the bottom of the **Elements & Attributes** section.
4. Add the following line next to the **params** > `system_parentId` field:<br>`[[document.uid]]`

    <img src="../images/80c2f9b2-87f2-40e9-bd6f-274b8f4158fc.png" alt="Mapped parameters portfolioContentListing" width="650">

    !!! Tip
        **Some explanations for params:** Elements are configured using JavaScript (JS). We are putting a JS object here (`{"key": "value", "anotherKey": "anotherValue"}`) that will be inserted in the element.<br> `system_parentId` is the name of the predicate we defined in Modeler. We are saying here that we want to assign a value to it.<br> `[[document.uid]]` is the value we assign to our predicate. In this case, we are using one way binding (symbolized by the double square brackets) to forward a value dynamically. The `document.uid` variable can be guessed easily once you know that you are parsing a [document entity-type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api-entity-types_index) using JS.


5. At the bottom of the page, define the activation filter:<br> **Document has one of the type**: `contractsPortfolio`

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-display-children-documents-listing/portfolioContentListing-web-ui-designer-part2.png" alt="image" width="650"> -->

6. Save your modification and deploy your Studio project.

As we modified the **Owner** and **Policy** columns, they are optional. By clicking on **Columns Settings** icon, you can decide to display them or not.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-display-children-documents-listing/portfolioContentListing-columns-settings.png" alt="image" width="350"> -->
