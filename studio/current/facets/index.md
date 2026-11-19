---
"ft:title": "Facets"
"ft:originId": "nuxeo_studio_facets_index"
---
<!-- source: studio\facets\index.html -->

!!! Tip
    **Hyland University:** Watch the expert session on [Content Modeling Options](https://university.hyland.com/courses/e4025):<br>

    <img src="../images/3911d973-4b4e-44ae-906f-c6a2c7321352.png" alt="content-modeling-options.png" width="450">


## Concept

Facets can be seen as a property, a flag or configuration option of a document type:

- It can add schemas of properties to the document
- It can be defined as part of the default document type configuration in Nuxeo Studio
- It can be added/removed from a document using Automation

Document facets are part of the document definition.

## Available Facets

The default document facets are listed in the [Available Facets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_available-facets_index) documentation page.

## Creating a New Facet

To create a facet, click on **New**.

<img src="../images/71e42fbf-61d1-4348-8dd6-859c3d875c24.png" alt="New Facet" width="350">

- **Feature ID**: Technical ID of the feature
- **Label**: The label that will be displayed when selecting facets of a Document Type. Choose a short explicit name and capitalize it if you want it to appear before the built-in facets.
- **Description**: The description of the facet, its functional purpose and where/when to use it. This description is here for information purposes.

## Editing a Facet

Once created, your can attach schemas to your facet

<img src="../images/093b433e-ac0c-4c91-9b9d-dfddf2123e27.png" alt="Edit Facet" width="650">

- **Associated Schemas**: This is the list of schemas associated to your facet. You don't have to add anything here if you use the facet as a flag.

## Functional Use Cases

- When a document is validated, we need to store the validation period.<br> More details about this use case in the [HOWTO: Customize the Default Document View](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-update-default-nuxeo-page_index) documentation page.
- After a document is indicated as a "template", we need to store information about who can use and publish the document.
- We need to indicate which documents are "Assets" and should be returned in standard search results.
- To avoid having to determine if a document is linked to rights data, we will set a "Has Rights" facet.
- When a Document is sent to an external service, we need to store information on this service to know how to access that external instance of the document.

## Facets Used as Flag

Facets can be used to **filter searches**:

```
SELECT * FROM Document WHERE ecm:mixinType != 'HiddenInNavigation' AND ...
```

Facets can be used to **show-hide widgets**:

```
<template is="dom-if" if="[[hasFacet(document, 'MyFacet')]]">...
```

Facets can be checked in **automation or Java code**:

```
if(input.hasFacet("MyFacet")) {
  ...
} else …
```

## Use an External Facet

In order to reference an externally contributed Facet, you have to add it manually to the registries [using the custom facet registries](https://docs.hyland.com/access?ft:originId=nuxeo_studio_registries_index).
