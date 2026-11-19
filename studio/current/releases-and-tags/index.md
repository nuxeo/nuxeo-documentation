---
"ft:title": "Releases & Tags"
"ft:originId": "nuxeo_studio_releases-and-tags_index"
---
<!-- source: studio\releases-and-tags\index.html -->

The releases and tags tab allows to list each and every releases and tags that were performed on the project. It also allows to download the Nuxeo Package associated to a given release.

!!! Tip
    **recommended reading:** This screen will be populated if you have made a tag or release of your Nuxeo Studio project. We recommend checking our [how to create a tag or release](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-tag-or-release-your-nuxeo-studio-project_index) first.


## Releases Tab

A release is considered as a tested and validated version of your project. Once created, you will be able to use this stable version in production.

<img src="../images/e189beb3-48b9-41e5-a4d7-bfdf6c425d70.png" alt="Release Tab" width="650">

**Delete**: Deletes the release. This operation cannot be reverted.

**Maven GAV**: Displays the Maven coordinates so that you can add the release as a dependency on your Java project.

**Download Package**: You can download the release package and ask the administrator of the instance to install it using `nuxeoctl`.<br> See the page [Installing a New Package on Your Instance](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_installing-a-new-package-on-your-instance_index).

## Tags Tab

In order to identify specific state of your work, you may want to tag any given commit. Once created, you will find your tag in the tags list on the [Releases & Tags page](https://docs.hyland.com/access?ft:originId=nuxeo_studio_releases-and-tags_index), which will allow you to download, revert your working state to that specific tagged state, etc.

<img src="../images/c02c1808-8630-4498-894c-47c829c512cd.png" alt="Tags Tab" width="650">

**Delete:** Delete the specific tag

**Download JAR:** Download the JAR

**Download Package:** You can download the tag package from this tab and then ask the administrator of the instance to install it using `nuxeoctl`. <br> See the page [Installing a New Package on Your Instance](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_installing-a-new-package-on-your-instance_index).

!!! Caution
    This must not be used for production (a tag package is built on demand).


**Revert to:** [Revert](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branch-management_index) to the state in history where the tag is.
