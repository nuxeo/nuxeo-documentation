---
"ft:title": "Nuxeo Enhanced Viewer Release Notes"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes_index"
---
<!-- source: nxdoc\2023\nuxeo-enhanced-viewer-release-notes\index.html -->

## New major release of NEV: 2023.2.1

### Summary

Arender has released the new version of their enhanced viewer, Arender 2023.2.0. Below are the details of the offered enhancements and important points to consider when migrating from NEV 2.3.x to 2023.2.1. The NEV 2023.2.1 release introduces enhanced UI with consolidated annotation and redaction panels, along with support for audio annotations. Migration requires reconfiguring top panel widgets and annotation settings, with special steps for HA mode deployments.

## UI Overview

The user interface of NEV 2023.2.1 features significant upgrades, particularly in the areas of annotations and redactions. These controls are now organized into their own grouped views for enhanced usability.

The UI of NEV 2023.2.1 looks like:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2023-2-1/NewUI.png" alt="image" width="600"> -->

## Enhancements

Annotations and Redactions: These features are now consolidated into dedicated panels for better accessibility and organization.

### Annotation Toolbar:

Annotations are no longer available as individual actions in the top panel. Instead, they are accessed through a new Annotation Menu button <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2023-2-1/annotationbutton.png" alt="image" width="16"> -->

Upon selection, the annotation bar displays as shown below, containing all configured annotations. Desired annotations can be selected from this bar and applied to the documents.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2023-2-1/annotationbar.png" alt="image" width="600"> -->

The list of annotation beans in this toolbar can be configured using the property: toolbar.annotation.buttons.beanNames. NEV already includes possible annotation beans in this property, so it is recommended to use the top panel and annotation configuration properties to enable or customize specific annotations.

Refer to the migration guide bellow for more information.

### Dedicated Redaction Panel

Redaction controls provided by Arender are now part of a dedicated side panel in the new UI. Activate this panel by selecting the following button

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2023-2-1/redactionpanel.png" alt="image" width="350"> -->

The following side panel button:<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2023-2-1/redactbutton.png" alt="image" width="16"> --> must be selected to activate this and then the redact actions can be applied.<br>Older top panel actions like Redact Zone and Redact Text are now available as "On Text" and "Rectangle" options in the new redaction panel. Additionally, new redaction options include:

- All text on Page: Redacts all text on the current page.
- Whole Page: Redacts the complete current page.
- Manual Input: Allows for searching and redacting specific text in the current document.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2023-2-1/manualinput.png" alt="image" width="350"> -->

Configuration properties for the redaction feature:

- redactexplorer.enabled: Enable/Disable the entire redaction panel.
- redactexplorer.redact: Enable/Disable the redact text action.
- redactexplorer.redactZone: Enable/Disable the redact zone action.
- redactexplorer.manualInput: Enable/Disable the manual input redact action.
- redactexplorer.redactPageContent: Enable/Disable redact page action.
- redactexplorer.redactFullPage: Enable/Disable the full page redaction action. Note: The features of "Redact with reasons" and "Redact with rules" are not supported in this initial version of NEV 2023.2.1.

### Audio Annotations:

NEV 2023.2.1 now supports audio annotations. To enable this feature, set the following property to true: `toppanel.annotationmenu.sound`. This configuration can also be enabled via its environment variable equivalent using the ARENDER convention: `ARENDER_TOPPANEL_ANNOTATIONMENU_SOUND.`

Once enabled, audio annotations can be added by selecting the record action displayed in the annotation toolbar :<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2023-2-1/audiobutton.png" alt="image" width="16"> -->

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2023-2-1/audioannotation.png" alt="image" width="600"> -->

Limitation: The recording time for audio annotations is currently limited to 10 seconds.

To be able to use the audio annotation, make sure that the below nuxeo-arender connector versions installed in nuxeo instance:

- For LTS-2023 >= 2023.2.1
- For LTS-2021 >= 2021.5.1

## Migration Guide

### Configuring the Top Panel Widgets:

The configuration of widgets in the top panel has been updated. Instead of a single property, three different properties now control the placement of widgets:

- topPanel.section.left.buttons.beanNames
- topPanel.section.middle.buttons.beanNames
- topPanel.section.right.buttons.beanNames

Default values for these properties in NEV are as follows:

```
topPanel.section.left.buttons.beanNames=fullscreenButton, showAllAnnotationsButton, refreshAnnotation, showAllAnnotationsAndRotationsButton, addStickyNoteAnnotationButton,annotationCreationOpenCreation, documentBuilderButton, redactCompletionButton
```

```
topPanel.section.middle.buttons.beanNames=firstPageButton,previousPageButton,pageNavigation,nextPageButton,lastPageButton,zoomBox,zoomSelectableDropdown,rotateSelectableDropdown,cropBoxButton,selectAllTextDocument,multiViewTools
```

```
topPanel.section.right.buttons.beanNames=searchBox,printMenu,downloadMenu,imageProcessingMenu,saveDirtyAnnotations
```

Make the desired changes to specific deployment instances accordingly.

### Configuring Annotation Bar:

The list of beans in the annotation bar can be configured using the property: toolbar.annotation.buttons.beanNames. By default, NEV includes all possible beans in this property:

```
toolbar.annotation.buttons.beanNames=addStrikethroughTextAnnotationButton,addUnderlineTextAnnotationButton,addFreeTextAnnotationButton,addHighlightTextAnnotationButton,addHighlightRectangleAnnotationButton,addHighlightCircleAnnotationButton,addPolygonAnnotationButton,addPolylineAnnotationButton,addFreehandAnnotationButton,addArrowAnnotationButton,addArrowDistanceAnnotationButton,addStampAnnotationButton,addSoundAnnotationButton
```

It is recommended to use the documentation of the [Annotation Menu](https://docs.arender.io/guides/configurations/web-ui/properties/toppanel/) and [Annotations](https://docs.arender.io/guides/configurations/web-ui/properties/annotation/) to enable and customize specific annotations.

Refer to the following migration guides for [UI](https://docs.arender.io/guides/upgrade/4.8_to_2023.0/web-ui/) and [rendition](https://docs.arender.io/guides/upgrade/4.8_to_2023.0/rendition/) changes provided by Arender. This provides changes in the list of properties for their versions of 4.x to 2023.x Ensure the applicable property updates are performed in specific deployment instances respectively.

## Deployment Note

For existing instances configured in HA mode, follow these steps when upgrading to NEV 2023.x from 2.x:

1. Disable HA mode.
2. Update the version.
3. Re-enable HA mode.

This step-by-step approach is necessary because the Hazelcast instance needs to be redeployed to avoid serialization errors during a direct upgrade to the newer version.

For further details and comprehensive guidelines, refer to the official migration guide and technical documentation provided by Arender.

## NEV Release Notes Summary

<!--
| [NEV 2.3.0](/nxdoc/2023/nuxeo-enhanced-viewer-release-notes-2-3-0/)   | Improves compatibility when viewing microsoft office files            |
-->

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Version</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2-2-1_index">NEV 2.2.1</a></td>
<td>Security and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2-2-0_index">NEV 2.2.0</a></td>
<td>Introduces content redaction</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2-1-4_index">NEV 2.1.4</a></td>
<td>Security update</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2-1-3_index">NEV 2.1.3</a></td>
<td>Authenticate to NEV only, from a third-party system</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2-1-2_index">NEV 2.1.2</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2-1-0_index">NEV 2.1.0</a></td>
<td>Major observability improvements and bugfixes.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2-0-0_index">NEV 2.0.0</a></td>
<td>Major version with new features, UI improvements, architectural changes, bug fixes, and improvements.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2021-1-1_index">NEV 2021.1.1</a></td>
<td>Download with FDF annotations support</td>
</tr>
</tbody>
</table>
