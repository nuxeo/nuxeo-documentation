---
"ft:title": "Nuxeo Enhanced Viewer"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2025"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_nuxeo-enhanced-viewer_index"
---
<!-- source: nxdoc\nuxeo-enhanced-viewer\index.html -->

The more people involved on a document, the more difficult it becomes to collaborate and communicate because every participant has their own device (PC, mobile, tablet, etc.) and their own tools, which means different formats to preview.

The Nuxeo Enhanced Viewer addon allows users to preview and annotate any document stored in the Nuxeo repository: Office documents, PDF, images, videos, etc., on any device with the ARender previewer from [Arondor](https://www.arondor.com/en/).

!!! Tip
    **University:** Watch the related course on Hyland University:<br> [Nuxeo Enhanced Viewer - Product News](https://university.hyland.com/courses/e4044)

    <img src="images/1f9785fd-83b6-4a98-9579-0871b3c15f04.png" alt="university-nev.png" width="450">


## Functional Overview

Once the Nuxeo Enhanced Viewer is properly [installed and configured](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-enhanced-viewer-installation_index) a new **Annotations** tab is available on each document:

<img src="images/17173c2a-48b6-47d0-8b16-f47b0b76c220.png" alt="annotation-tab.png" width="350">

### Annotations

You can access the different types of annotations available by default directly from the top bar:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="images/7749f97c-548e-446c-8542-97fd35bfb6ff.png" alt="annotations-draw-arrows.png" width="40"></th>
<th>Add an arrow.<br> Repeat mode enabled by default.</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="images/275b858a-e1e6-4d6d-9d70-cc505bb120e9.png" alt="annotations-add-freehand.png" width="40"></td>
<td>Draw different shapes with the Freehand.<br> Repeat mode enabled by default.</td>
</tr>
<tr>
<td><img src="images/63ec2953-c04a-4eb3-87fe-b2bbfac763ef.png" alt="annotations-sticky-note.png" width="40"></td>
<td>Add a sticky note.</td>
</tr>
<tr>
<td><img src="images/2a874c02-8282-459f-a511-80d524f05ad5.png" alt="annotations-free-text-box.png" width="40"></td>
<td>Add a text box.</td>
</tr>
<tr>
<td><img src="images/eef983e3-10bd-4d9f-be66-982990bf7aa8.png" alt="annotations-highlight-rectangle.png" width="40"></td>
<td>Add a highlighted rectangle.<br> Once your rectangle is created you can modify the color and opacity of the highlight.<br> Repeat mode enabled by default.</td>
</tr>
<tr>
<td><img src="images/a12f0162-1971-4a00-8f60-cf71df4c7199.png" alt="annotations-draw-circle.png" width="40"></td>
<td>Add a circle.<br> Repeat mode enabled by default.</td>
</tr>
<tr>
<td><img src="images/bad65cf1-4779-459c-9bd6-74283ef88cbd.png" alt="annotations-highlight-text.png" width="40"></td>
<td>Highlight text.<br> Once your text is selected you can modify the color and opacity of the highlight.</td>
</tr>
<tr>
<td><img src="images/463ebd3a-e506-4f3b-b52a-7f122aa48456.png" alt="annotations-strikethrough-text.png" width="40"></td>
<td>Add strikethrough text.</td>
</tr>
<tr>
<td><img src="images/171fa367-db1a-4376-aed8-d56d0acaacf2.png" alt="redact-text.png"></td>
<td>Redact text (since NEV 2.2.0, <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-use-content-redaction_index">requires the Redact permission</a>). <br> Repeat mode enabled by default.</td>
</tr>
<tr>
<td><img src="images/042a0a3a-e921-4eb5-919f-cdbbc8deaf60.png" alt="redact-area.png"></td>
<td>Redact a zone (since NEV 2.2.0, <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-use-content-redaction_index">requires the Redact permission</a>). <br> Repeat mode enabled by default.</td>
</tr>
<tr>
<td><img src="images/efee161c-ab85-4f44-a90f-0527d37b0c2b.png" alt="generate-permanently-redacted-version.png"></td>
<td>Generate a permanently redacted version (since NEV 2.2.0, <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-use-content-redaction_index">requires the Redact permission</a>).</td>
</tr>
</tbody>
</table>

**Repeat mode**: For annotations with repeat mode enabled, once the annotation is selected, you can add several annotations in a row. To disable the repeat mode, click on the annotation icon again.

Other buttons are available on the top bar to optimize the visualization of the document: zoom, rotation, full screen, pagination, height and width adjustment, etc.

**To add an annotation:**

1. On the top bar, click on an annotation type, like the sticky note.<br> An empty box is displayed on your document.

    <img src="images/f5c28202-b89c-424a-af48-503602b2a8a4.png" alt="annotation-sticky-note-empty.png" width="150">

2. Write your annotation and press **Enter**<br> Your annotation is directly displayed, the autosave is enabled by default.

    <img src="images/9800ba81-ea6f-469d-8861-48ec1a216e2b.png" alt="annotation-sticky-note-displayed" width="450">


**To access annotations:**

Three views are available on the left panel:

<img src="images/ecddf886-5f7d-4a24-8fa1-66a1e1819d58.png" alt="annotation-views.png" width="150">

- <img src="images/b397f86b-bae4-4d55-bb49-2b7ea8893a3b.png" alt="annotation-document-pages-thumbs.png" width="20">: Document page thumbnails, opened by default
- <img src="images/e819376d-cc8d-490b-b10b-b12e58b8ca00.png" alt="annotation-browser-navigation.png" width="20">: Annotations Browser
- <img src="images/d1f71ecc-0afb-4bbf-92d7-e721518e66c3.png" alt="annotation-browser-navigation.png" width="20">: Advanced Search

From the annotations browser, you can see the list of all the annotations made on the document you are viewing, grouped by document pages.<br> From this view, you can **delete annotations** by clicking on the delete icon <img src="images/927311de-2cdc-497c-9efc-5beb09750968.png" alt="delete-icon-arender.png" width="15"> next to it.

Still from the annotations browser view, 2 icons are available on each annotation:

- <img src="images/56a7f5df-93f1-4423-b12f-4e5a0cc06178.png" alt="annotations-target-annotation.png" width="20">: This action will localize the annotation, for example, if you have a PDF of several pages, it will directly lead you to the annotation but won't hide the other annotations.
- <img src="images/4271cd6f-9b4f-4082-94fb-046c879348c6.png" alt="annotations-show-one-annotation.png" width="20">: This action will only display the annotation concerned and hide the others.

Different filters are available, you can search for and **filter any annotation by metadata** (status, document, annotation type, etc.), and also **filter annotation by the current user**, that means that only the annotations that the current user created will be displayed on the left panel.

<img src="images/24fd947d-4c73-47fa-b13b-e714c8466f33.png" alt="annotation-search.png" width="350">

You can also **manage annotations** by:

- Adding a comment
- Replying to a comment
- Deleting a comment

<img src="images/13a08f40-f5c6-4bba-afbf-2c377c0839ab.png" alt="annotation-comment-replied.png" width="350">

Once added, these comments are available from the view tab of your document.

### Arrow

1. To **create an arrow**, click on the **Add arrow** button <img src="images/7749f97c-548e-446c-8542-97fd35bfb6ff.png" alt="annotations-draw-arrows.png" width="20"> then click and drag to draw an arrow.
2. Once your arrow is drawn, you can customize its direction, color, opacity, style, etc.

    <img src="images/0facae06-cc18-44ad-b7d6-e1686e87c112.png" alt="annotations-arrow-options.png" width="650">


Arrows can also be used to take measurements on a document. To do so, once an arrow is drawn, click on **Show measurement** on the customization top bar and the measurement will be displayed in your preferred unit (inches, centimeters or pixels).

<img src="images/2a574eee-9949-4050-a8b6-651257e41aa8.png" alt="annotations-jacket-measure.png" width="650">

### Watermark

To watermark a document, two solutions are available: Add a watermark to each page before printing, as explained in the section below or use a stamp annotation.

To **add a stamp annotation**, click on the stamp button <img src="images/409a9ec4-2d9c-401b-bb3a-3be8036ad6ae.png" alt="annotations-stamps.png" width="20">.<br> A popup window is displayed:

<img src="images/d62c56eb-5f8b-4980-93d9-45c5c2364a90.png" alt="annotations-popup-stamps.png" width="450">

Different options are available: "Urgent", approved on the current date, "Insert signature here:", "draft", or a signature.

### Download

Click on the download menu button ![annotations-download-button.png](images/f08c3d19-0da2-43b8-a023-622aa785f8db.png) to display the download menu with several available actions:

- Download current file
- Download current file as PDF
- Download current file with annotations
- Download with redactions (since NEV 2.2.0, [requires the Redact permission](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-use-content-redaction_index))
- Download CSV annotations
- Download current file with FDF annotations

### Print

Click on the Print menu button ![annotation-print-button.png](images/3b7d1e22-e007-4b92-bac0-0be6ca81bc9b.png) to display the print menu with several available actions:

- Print with options will open a popup window with several print options:

    - Print the current document
    - Print all documents

        <img src="images/e8393e2c-ba21-4c98-a8ce-c0ec40f7a5c2.png" alt="annotation-popup-print.png" width="350">


You can select “Include annotations” to print all annotations on a document, or select "Include watermark" to display the selected watermark on all pages of the document.

Once your choice is made, click on “Ok” button, and the page(s) will be printed.

- Print with redactions (available since NEV 2.2.0) only appears if you have the [Redact permission](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-use-content-redaction_index)). It allows you to print the document with the redactions (and only them, no other kind of annotations), as choosing a print option without the annotations would not include the redactions otherwise. If you do not have the Redact permission, printing will always include the redactions.
- Print all pages.

### Document Comparison

With the Nuxeo Enhanced Viewer, you can compare the text of two different versions of a file. By default, the addon compares the binary stored in the `file:content` property corresponding to the main file. You can access this feature from the [Compare Versions Screen](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_compare_index) by clicking on the **eye icon**.

<img src="images/fb24e3d8-b22d-45ca-820e-f8b1bb8b17a4.png" alt="compare-arender" width="650">

A new window is opened with the two documents side-by-side, highlighting text which has been deleted, modified or added.

<img src="images/7be7595f-3e11-468a-a004-1700e45e3ab3.png" alt="compare_arender_2" width="650">

You can see the annotations linked to each version on the same screen, and even annotate one file from this view.

### Content Redaction

Nuxeo Enhanced Viewer can also be used to redact content, for example to remove personal identifying information (PII) from your documents. This use case is described in a dedicated [How to Use Content Redaction](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-use-content-redaction_index) page.

### Open Several Documents Within the Same Viewer

With the Nuxeo Enhanced Viewer, you can open several documents within the same viewer and so view all your documents at the same time. And you can scroll from one to the other and view/edit the annotations of each of them:

<img src="images/035e295f-88a1-4060-b764-ed315e340794.png" alt="nev-open-several-view" width="650">

This feature is available in all results views of Nuxeo Web UI. Once you have selected at least 2 documents, the action is available into the action list:

<img src="images/849311f1-68fe-485e-946f-93d4295e199b.png" alt="nev-open-several-action" width="650">

### Dynamic Selection of the Layers

With the Nuxeo Enhanced Viewer, you can select which layers to be displayed into the viewer and change it anytime.

This is available into a dedicated menu of the left section which appears only for documents with layers:

<img src="images/bd328034-ffcc-4f77-8021-674f533c0058.png" alt="nev-layers-menu" width="650">

This menu displays all the layers of the document and allow to select / unselect all of them, and update in real time the document view regarding the select layers.

## Supported File Formats

The annotations module supports a large number of file formats.

- **PDF** - PDF (Portable Document Format, Portable Document Format Archive, Portable Document Format Portfolio), FDF, XFDF
- **Image** - JPEG, PNG, TIFF, GIF, BMP, PSD, EPS, DCM (Format DICOM), PCX, JP2, HEIF, WEBP
- **Email** - MSG, EML
- **Web** - HTML
- **Office Word** - DOC, DOT, DOCX, DOTX, DOCM, DOTM, RTF, ODT, ODM, OTT
- **Office Presentation** - PPT, POT, PPS, PPA, PPTX, POTX, PPTM, POTM, ODP
- **Office Excel** - XLS, XLT, XLA, XLSX, XSLM, XLTX, XLTM, ODS
- **Office Visio** - VSD, VSDX, ODG
- **Microsoft Project** - MPP
- **Microsoft Publisher** - PUB
- **Text** - TXT
- **Video** - MP4, MOV, QT, 3GPP, FLV, MPEG, AVI, MKV, WMV, MP2P
- **Audio** - MP3, WAV, MPEG, AIFF
- **AFP** - AFP, MDA
- **AutoCAD** - DWG, DXF, DWF, DGN, IFC
- **Archives** - ZIP, 7Z, JAR
- **Visit Card** - VCF

<!--
## Roadmap

The Nuxeo Enhanced Viewer is constantly improved. You can monitor its roadmap below. </br>
You can also submit your feedback on the [Nuxeo Server feedback portal](https://portal.prodpad.com/7cdff94a-f166-11e7-93bc-06df22ffaf6f).

<iframe src='https://roadmap.prodpad.com/fa6f47de-d314-11ea-8254-0abbec7104a5' height='900' width='100%' frameborder='0'></iframe>
-->

## Going Further

The connector can be customized in many different ways, such as adding new watermark stamps, displaying different actions/tools etc.
