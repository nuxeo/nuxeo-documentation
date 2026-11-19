---
"ft:title": "HOWTO: Implement Features Using Branches"
"ft:originId": "nuxeo_studio_how-to-implement-features-using-branches_index"
---
<!-- source: studio\how-to-implement-features-using-branches\index.html -->

The principal goal is to create feature branches that will enable developers to work on the same branch without impacting the `master` branch. They can work together or on their respective sides and merge their work when the features are done.

!!! Tip
    **Hyland University:**

    Watch the related courses on Hyland University

    - [Course on Branch Management](https://university.hyland.com/courses/e4012).

        <img src="../images/university-source-control.png" alt="image" width="450">



## Before You Start

### Scenario

A team of developers needs to put in production two new features for their application:

1. Evolution of the Search screen
2. A connector to fetch data from an ERP system and add them automatically on the contract document types inside the Nuxeo Platform

These two features will be developed at the same time but the second one will take more time than the first one. They need to go on production at the end of the first feature without waiting for the second one.

The scenario for this how-to is the following:

- A first version of the Studio project has been approved and deployed in production.
- Two features are developed in two different features branches.
- Once the search screen is tested and approved, it is deployed in production.
- The connector is developed on the other feature branch.
- After the connector is tested and approved, it is deployed in production.
- A second version of the Studio project is ready that includes the two brand new features.

### Requirements

This how-to requires to have access to the [advanced features of Nuxeo](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branch-management_index). Please contact your sales representative to activate them.

## Creating Branches

We need to create two branches, one for each feature:

1. In the **Branch Management** menu, click on the **New Branch** button.
2. Name your branch `searchScreen` and save. Your new branch is displayed on the list.
3. Repeat the step 1 and name the second branch `ERPConnector` and save.

    <img src="../images/branches.png" alt="image" width="600">


## Preparing and Merging the Search Screen

1. In the **Branch Management** menu, click on the **Checkout** button of branch `searchScreen` You are now working on the `searchScreen` branch.
2. Follow [this how-to](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-configure-a-search-filter-with-facets-and-other-aggregates_index) to improve the search screen.
3. Test your developments: Deploy the branch `searchScreen` on your Nuxeo instance and validate the behavior of your feature.

Once your feature is validated, you can now merge it to your `master` branch:

1. In **Branch Management**, go on the `master` branch by clicking its **Checkout** button.
2. Click on the button ****Merge into my workspace**** of the branch `searchScreen`.
3. Deploy the `master` branch to test that the merge didn't break any existing feature.

## Releasing and Deploying the Search Screen

After you have approved the behavior of the `master` branch, you can release and deploy your feature:

1. In **Branch Management**, click on the `master` branch. The history of the branch commits is displayed.
2. Click on the **Release** button of the last approved commit.
3. Name the release `1.0.1` and click on the **OK** button.

Now deploy the release of the `master` branch on your production instance:

1. In your Nuxeo instance, go to **Update Center** > **Nuxeo Studio**. The release is displayed in the **Production mode** section.

    <img src="../images/production_mode_1.0.1.png" alt="image" width="600">

2. Install the release like you would install a Nuxeo Package and restart.

## Developing the ERP Connector

In our scenario, the search screen is put in production while the development of the connector is still in progress in its dedicated branch. The development of the connector follows the same steps as the search screen evolution.

1. Develop and configure all the features required by the connector in the `ERPConnector` branch.
2. Deploy the branch `ERPConnector` on your Nuxeo instance and validate the behavior of your feature.
3. Once it is validated merge it to the `master` branch.
4. Test the integration of the connector developments on `master`.
5. When the status of `master` is approved, release a version `1.0.2` of the branch and deploy it. Your project is now updated with two new features.

**Related Studio Documentation**

- [Commit Preferences](https://docs.hyland.com/access?ft:originId=nuxeo_studio_commit-preferences_index)
- [Branch Management](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branch-management_index)
- [Working in Studio Modeler](https://docs.hyland.com/access?ft:originId=nuxeo_studio_working-in-studio_index)

**Related How-Tos**

- [How to Collaborate on a Studio Project](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-collaborate-on-a-studio-project_index)
- [How to Work with Maintenance Branches](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-work-with-maintenance-branches_index)
