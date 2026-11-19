---
"ft:title": "First Package With Studio"
"ft:originId": "nuxeo_nxdoc_2023_first-package-with-studio_index"
---
<!-- source: nxdoc\2023\first-package-with-studio\index.html -->

This tutorial introduces you to a few important aspects of **Nuxeo Studio** so that you can take advantage of this great product as quickly as possible.

## Introduction

BigCorp has a very simple workflow on a `BCContract` document type, called `BCContractCancel_WF`, allowing any BigCorp employee to cancel a contract. Once launched, the request will pass through a manager to confirm the cancellation.

BigCorp needs a new feature added to this workflow: have someone from Accounting specify the amount to refund to the client, with a full refund automatically granted to cancellations that occur within 10 days of signing.

In the steps below, we will show you how to add custom schemas, automation chains and workflow steps to fulfill this feature request.

## Setting Up

First, we'll set up the Nuxeo Platform so it's ready for you to configure.

### Nuxeo Platform

DOWNLOAD AND REGISTER THE NUXEO PLATFORM

1. [Download Nuxeo Platform](https://www.nuxeo.com/downloads/) and unzip the archive.
2. Use your **Nuxeo Online Services** credentials to register your instance. If you don't have a **NOS** account yet, you can sign up for your 30-day free trial through the [registration page](https://connect.nuxeo.com/register)
3. Create a [Nuxeo Online Services token](https://docs.hyland.com/access?ft:originId=nuxeo_studio_token-management_index).
4. Register your Nuxeo Server, using your account ID and NOS token previously generated:

    ****macOS** / **Linux****

        $ chmod +x ./bin/nuxeoctl
        $ ./bin/nuxeoctl register

    ****Windows****

        > .\bin\nuxeoctl.bat register

5. Install Nuxeo Web UI:

    <!--
    Nuxeo DAM is included OOTB in the default Nuxeo distrib
    -->

    ****macOS** / **Linux****

         $ chmod +x ./bin/nuxeoctl
         $ ./bin/nuxeoctl mp-install nuxeo-web-ui

    ****Windows****

         > .\bin\nuxeoctl.bat mp-install nuxeo-web-ui

6. Open Chrome or Firefox and navigate to `http://NUXEO_SERVER/nuxeo`.
7. The server will restart at the end. While you're waiting for your server to restart, install [Nuxeo Dev Tools](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-dev-tools-extension_index) for Chrome or Firefox.
8. Start Nuxeo.

### Template

INSTALL THE GETTING STARTED TEMPLATE

1. Log into Nuxeo Platform with the credentials *Administrator* / *Administrator*.
2. Open [Nuxeo Dev Tools](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-dev-tools-extension_index) and under **Useful Links**, click on **Go To Studio Project**.
3. Log into Studio with your **NOS** credentials.
4. Under the **Configuration** menu in Studio, select **External Templates** and install the **Nuxeo Training: Getting Started** template by clicking on **Import this package**.
5. From Nuxeo Platform, open [Nuxeo Dev Tools](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-dev-tools-extension_index) again and click the **Hot Reload** button to update your instance with configurations from the template.

    !!! Caution
        You must have Administrator access and Dev Mode should be activated to use the hot reload.



### Users and Groups

CREATE SAMPLE USERS

1. Click on **Administration** <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-overview/administration.png" alt="Administration" width="25"> -->, then **Users & Groups**.
2. Click on **New** to create two new Users, **Jon Doe** and **Jane Smith**, setting passwords that you'll remember.
3. Create a Group, **managers** and add Jane Smith to the group, then create a group **accounting** and add Jon Doe.

### Custom Documents

CREATE SAMPLE DOCUMENTS

Nuxeo Studio allows you to create your own document types and customize the metadata for each one. Let's take a look at one of the customized document types that we created for this tutorial.

1. Click on **Browse** <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/web-ui-overview/browse.png" alt="Browse" width="25"> --> and select **Domain** > **Workspaces** in the drawer panel from the side menu.
2. Click on the **Create** <img src="../images/create_button.png" alt="image" width="25"> button and create a workspace named **BigCorp**.
3. Click on <img src="../images/create_button.png" alt="image" width="25"> again to create a BC Portfolio with the following metadata:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Title</strong></th>
<th>Generic Company</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Company Size</strong></td>
<td>(Select <strong>Medium</strong>)</td>
</tr>
<tr>
<td><strong>Company Industry</strong></td>
<td>(Select <strong>Information Technology</strong>)</td>
</tr>
<tr>
<td><strong>First Name</strong></td>
<td>Bob</td>
</tr>
<tr>
<td><strong>Last Name</strong></td>
<td>Jones</td>
</tr>
<tr>
<td><strong>Tel</strong></td>
<td>8765432</td>
</tr>
<tr>
<td><strong>Email</strong></td>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_cdn-cgi_l_email-protection_index">[email protected]</a></td>
</tr>
</tbody>
</table>

1. On the Permissions tab, give both groups the Read & Write permission on this document.
2. From within your created portfolio, click <img src="../images/create_button.png" alt="image" width="25"> again. You'll notice that the only document we can create in a BC Portfolio is **BC Contract**.

!!! Tip
    To modify this constraint, under the **Configuration** menu in Studio, select **Content Model** > **Document Types** > **BC Portfolio**. You can then add other document types to the **Accepted Children Types** on the **Definition** tab.


1. Create a contract with the following metadata:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Title</strong></th>
<th>GC Contract 1</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Type</strong></td>
<td>(Select <strong>Fixed fee contract</strong>)</td>
</tr>
<tr>
<td><strong>Contract Owner</strong></td>
<td>(Select <strong>Jon Doe</strong>)</td>
</tr>
<tr>
<td><strong>Signature Date</strong></td>
<td>February 28, 2017</td>
</tr>
<tr>
<td><strong>Start Date</strong></td>
<td>March 15, 2017</td>
</tr>
<tr>
<td><strong>Expiration Date</strong></td>
<td>March 15, 2018</td>
</tr>
<tr>
<td><strong>Amount</strong></td>
<td>25000</td>
</tr>
</tbody>
</table>

You should have something that looks like this:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/first-package-with-studio/bcportfolio_with_contract.png" alt="BC Portfolio with BC Contract" width="600"> -->

Now we can tinker with our Workflow!

## Schemas

CONFIGURE A NEW FIELD ON A CUSTOM DOCUMENT

First we'll need to add a metadatum to our schema to represent the **amount to be refunded**.

1. In Studio, under the **Configuration** menu, select **Content Model** > **Document Types** > **BCContract**, then click on the **Schema** tab.
2. Add a new field to the schema: `refundAmount` as a Floating point.

!!! Tip
    This field is directly related to the **BC Contract** document type, but if you want to create more general properties to be shared with other document types you can add them to a separate schema (**Configuration** > **Content Model** > **Schemas**), or create your own.


1. Save your changes and click on the **Designer** button.
2. Go to **Local Types** > **BCCONTRACT** and drag and drop the new property `refundAmount` from **Catalog** in the right menu to the view layout, then save.

!!! Tip
    Using the code editor , you can drag and drop the property into a Polymer `dom-if` template. The one we've created will only appear in the document view layout if the contract has been cancelled.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/first-package-with-studio/code_editor.png" alt="image" width="25"> -->


```
<template is="dom-if" if="[[document.properties.bccontract:cancelled]]">
  <div role="widget">
    <label>Refund Amount</label>
    <div>[[document.properties.bccontract:refundAmount]]</div>
  </div>
  <div role="widget">
    <nuxeo-tag class="cancelled">Cancelled</nuxeo-tag>
  </div>
  <div role="widget">
    <label>Cancellation Date</label>
    <div>[[formatDate(document.properties.bccontract:cancellationDate)]]</div>
  </div>
  <div role="widget">
    <label>Refund Amount</label>
    <div>€ [[document.properties.bccontract:refundAmount]]</div>
  </div>
</template>
```

## Automation Chains

CREATE A SIMPLE AUTOMATION CHAIN

Now let's create two simple automation chains to handle each refund case.

1. In **Studio** under **Automation** > **Automation Chains**, click on **New** to create a new automation chain, `BCContract_CancelFullRefund_AC`.
2. Drag and drop the **Document** > **Document.SetProperty** operation to the chain.
3. Reference the property to be set using the XPath, `bccontract:refundAmount`.
4. Reference the original contract amount (`@{Document.getProperty("bcsalescommon:amount")}`) as the value in order to perform a **full refund**.
5. Save your automation chain, then create another, `BCContract_CancelPartialRefund_AC`. This time instead of the full amount, we'll reference a workflow variable, `@{WorkflowVariables["refundAmount"]}` which we'll declare in the next step.

## Workflows

CONFIGURE A WORKFLOW

1. Under **Workflow** > **Process Definitions**, select **BCContractCancel_WF**.
2. On the **Variables** tab, add `refundAmount` as a **Floating Point** value.
3. On the **Graph** tab, under the **Automated tasks** menu, drag and drop a **Node** to the graph area, then click <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/editor_area.gif) --> to edit it.
4. Entitle the node, **Check Signature Date**.
5. On the **Transitions** tab, add the transition `refundFull`. We only want to run this transition if the contract was signed 10 or fewer days ago, so we'll add an expression to evaluate that condition:

        (CurrentDate.time - Fn.calendar(Document["bccontract:signatureDate"]).time) <= 864000000

6. Select the `BCContract_CancelFullRefund_AC` automation chain for this transition.
7. Create a second transition, `refundPartial` with a condition that checks for contracts more than 10 days ago, then save your node definition.
8. From the **User Tasks** menu, create a **Simple Task** entitled **Enter Refund Amount**.
9. BigCorp wants all partial refund amounts to be determined by someone on their accounting team, so we'll add `group:accounting` to the field **Assignees**.
10. On the Variables tab, ensure that the refundAmount variable is editable in this task.
11. On the **Transitions** tab, add a `confirmRefund` button, then link the confirm button to the `BCContract_CancelPartialRefund_AC` automation chain.
12. Finally, reorganize the nodes and transitions to implement our new logic, and save. You should have something like this:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/first-package-with-studio/workflow-final.png" alt="workflow" width="450"> -->

### Task Layouts

CONFIGURE THE DIALOG FOR EACH TASK

A few final touches to customize user interaction with our workflow.

1. In **Designer**, go to **UI** > **Layouts** to open up our workflow layouts.
2. Click on the **Enter Refund Amount** task layout to configure it.
3. From the catalog, select **task** > **variables** > **refundAmount : double** > **edit** to add the input widget, then save.

Return to Nuxeo Platform and perform another hot reload to deploy all your changes. Try creating documents with different signature dates and launching the **Cancel Contract** process from each one. You will have to log in as the other users you've created in order to complete all the tasks.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/first-package-with-studio/start_process.png" alt="Start Process" width="600"> -->

## Search

BigCorp wants to personalize a Search form in order to perform fulltext searches on contracts only and filter the results by size (amount).

### Page Providers

CREATE A PAGE PROVIDER FOR A CUSTOM DOCUMENT

1. In Studio, select **Page Providers**, then **New**.
2. We'll give our page provider the ID `contract`. To the existing query filter, we'll add:

```
AND ecm:primaryType = 'BCContract'
```

which will filter our custom document type, `BCContract`.

!!! Tip
    You can add to the query filter to further tailor your search results. Try filtering out contracts that haven't been cancelled!


1. Under **Predicates**, click **Add**. Click on **Edit binding** and select `schema:system` > `fulltext`.
2. Next to **Aggregates**, click **Add** and select **Range** from the proposed Aggregate Types.
3. Bind the `bcsalescommon:amount` field to the Aggregate, then add some ranges. For example:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Label</th>
    <th>From</th>
    <th>To</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td>Basic (up to €1,000)</td>
    <td>0</td>
    <td>1,000</td>
    </tr>
    <tr>
    <td>Silver (€1,001 - 5,000)</td>
    <td>1,001</td>
    <td>5,000</td>
    </tr>
    <tr>
    <td>Gold (€5,001 +)</td>
    <td>5,001</td>
    <td></td>
    </tr>
    </tbody>
    </table>

4. Save your Page Provider.

### Search Drawer

CUSTOMIZE A SEARCH

In **Designer**, go to **UI** > **Layouts** > **Page Providers**, select **contract** and open **form** to configure the form layout.

1. Drag the search elements from the menu on the right into the form and modify the labels as needed.
2. Then open **results** and drag columns from the menu on the right to customize your search results layout.
3. From the **UI** menu, select **Left Menu Items** and hover over <img src="../images/create_button.png" alt="image" width="25"> to select the Search drawer. Then fill in the form:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th><strong>Contract</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Available</td>
<td><strong><em>enabled</em></strong></td>
</tr>
<tr>
<td>Label</td>
<td><strong>Contract Search</strong></td>
</tr>
<tr>
<td>Icon</td>
<td>Select an icon of your choice.</td>
</tr>
<tr>
<td>Order</td>
<td>Enter a number to indicate the icon&#x27;s position in the left menu.</td>
</tr>
<tr>
<td>provider</td>
<td><code>contract</code></td>
</tr>
<tr>
<td>schemas</td>
<td><code>dublincore</code>, <code>bcsalescommon</code>, <code>bccontract</code></td>
</tr>
<tr>
<td>search-name</td>
<td><strong>contract</strong></td>
</tr>
<tr>
<td>auto</td>
<td><code>enabled</code></td>
</tr>
</tbody>
</table>

1. Finally, select **Translations** to modify the range labels. Following our previous example:

```
{
  "label.ui.aggregate.from_0_to_1000":"Basic (up to €1,000)",
  "label.ui.aggregate.from_1001_to_5000":"Silver (€1,000 - 5,000)",
  "label.ui.aggregate.from_5001":"Gold (€5,000 +)"
}
```

Return to Nuxeo Platform, perform a hot reload and your customized search should be available. Create a few contracts and test your new Search.

!!! Tip
    Try customizing your search to filter contract types or owners, then try modifying the columns in your search results layout in order to display more relevant contract information.


## Branding

By now, I'm sure you've noticed our custom login page with the ever-conspicuous Big Corp logo. Not a fan? No problem! Let's modify the background image.

### Login Page

CUSTOMIZE THE LOGIN PAGE

1. In Studio, select **Branding** from the **Configuration** menu, then **New**. Enter a name for your theme.
2. On the tab **Login Page**, select a background image or a background colors that matches your company's color scheme.
3. Select a logo to be displayed within the Login box.
4. Save, hot reload your project and log out of your Nuxeo instance to see the changes.

!!! Tip
    Our teams are working round the clock to improve the themes and styling of Web UI so that you can apply your own branding. Check in again soon to see the improvements we've made and to further customize your Nuxeo application.


## Application Definition

INSTALL NEW PACKAGES

1. In Studio, select **Application Definition** from the **Settings** menu.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/first-package-with-studio/AppDef1.png" alt="image" width="450"> -->

2. Enter the package name you are looking for in the **Package to Install** input, and select it. You should have a summary about packages changes.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/first-package-with-studio/AppDef2.png" alt="image" width="450"> -->

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/first-package-with-studio/AppDef3.png" alt="image" width="450"> -->

3. Save your changes. The package will be installed when installing the Studio package and its registries are available in the Studio project.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/first-package-with-studio/AppDef4.png" alt="image" width="450"> -->


## Going Further

Let's learn how to [create your own operation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_cloud_develop-with-nuxeo-platform_index).
