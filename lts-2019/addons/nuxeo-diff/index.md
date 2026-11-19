---
"ft:title": "Nuxeo Diff"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-diff_index"
---
<!-- source: nxdoc\1010\nuxeo-diff\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index) or [from the Update Center](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index).

## Functional Overview

[Nuxeo Diff](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-diff) enables to compare two documents or two versions of a document to see the differences between documents or versions.

When you compare two documents or versions of a document, the elements below are compared:

- The metadata (title, coverage, modification date, etc).
- The content (note or main attachment depending on the document involved).
- The attached files.

The only requirements for Nuxeo Diff to compare files is that their content can be converted into TXT or HTML format, which is the case for PDF and Office files using the default converters of the Nuxeo Platform.

You can compare documents in any space of the Nuxeo Platform: workspaces, sections...

### Comparing a Document's Versions

**To compare two versions of a document:**

1. On the document's **History** tab, click on the **Archived Versions** sub-tab.
2. Select the two versions you want to compare by checking the corresponding boxes.
3. Click on the **Compare** button. The fields for which there has been changes between the two versions are displayed in a table, with the first version's values on the left and the second version's values on the right.

    <img src="images/Diff-compare-screen.png" alt="image" width="550">

4. If you want to visualize the content changes, click on the icon ![image](images/action_diff.png) on the right. A window pops up showing what's been added in green and what's been removed in red.

    <img src="images/Diff-content-detail.png" alt="image" width="550">


### Comparing Documents

It is also possible to compare two distinct documents.

**To compare two documents in the same workspace:**

1. Select the documents to be compared using the checkboxes.

    <img src="images/Diff-compare-docs-1.png" alt="image" width="550">

2. Click on the **Compare** button below the list of documents. The fields that have different contents are displayed in a table, with the first document's values on the left and the second document's values on the right.

    <img src="images/Diff-compare-docs-view.png" alt="image" width="550">

3. If you want to visualize the content changes, click on the icon ![image](images/action_diff_formatted.png) on the right. A window pops up showing what's been added in green and what's been removed in red.

**To compare two documents in different workspaces:**

1. Add the documents to compare to your worklist.
2. Click on the **Compare** link in the worklist. The fields that have different contents are displayed in a table, with the first document's values on the left and the second document's values on the right.
3. If you want to visualize the content changes, click on the **Detail** link on the right. A window pops up showing what's been added in green and what's been removed in red.

## Technical Overview

Check the [README](https://github.com/nuxeo/nuxeo-jsf-ui/blob/master/code/nuxeo-diff/README.md) for a technical overview.
