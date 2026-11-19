---
"ft:title": "Nuxeo 3D Viewer"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2023"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-3d-viewer_index"
---
<!-- source: nxdoc\2023\nuxeo-3d-viewer\index.html -->

The Nuxeo 3D Viewer connector adds the capabilities of preview and annotation of the 3D model files to the Nuxeo Platform.

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

## Prerequisites

1. Nuxeo Platform: LTS-2023
2. Nuxeo Web UI: dependent package which will be installed if not present.
3. CLI Tools: [gltf-pipeline](https://github.com/CesiumGS/gltf-pipeline), [gltf-transform](https://gltf-transform.dev/cli) and [obj2gltf](https://github.com/CesiumGS/obj2gltf)

## Current Scope

- Supported 3D Model Files: OBJ and GLB
- Supported Functionalities:

    - Ability to create 3D Model files under new document type – 3D
    - Preview of 3D Model files
    - Conversion generation (Optimized GLB and OBJ to GLB )
    - Annotation of 3D Model Files


## Functional Overview

After installation of the package, upon trying to create a new document in web UI, a new option of 3D Model would appear as shown in the image below:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-3d-viewer/3d-doc-creation.png" alt="image" width="600"> -->

Upon clicking this button, users can create a document of this type.<br> The 3D Model files can be selected as primary blobs of this document.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-3d-viewer/3D-doc-listview.png" alt="image" width="600"> -->

### 3D Model File Preview and Conversion

The document preview is now capable to giving a 3D experience.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-3d-viewer/3D-doc-view.png" alt="image" width="600"> -->

If a pure GLB file is uploaded, the conversions section could contain an optimized GLB version.

In case when an OBJ file is uploaded, the conversions section could contain the above optimized and an equivalent GLB version of the same file.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-3d-viewer/3D-doc-sneakerview.png" alt="image" width="600"> -->

Considering the performance aspects, optimized conversions, if available, would be used for the preview.

The preview and conversions/rendition views are available as standalone web components and can be included in any custom document layout views using:

```
<nuxeo-3d-viewer-model-preview document="[[document]]"></nuxeo-3d-viewer-model-preview>
```

```
<nuxeo-3d-viewer-renditions document="[[document]]"></nuxeo-3d-viewer-renditions>
```

### Annotating Files

A new tab named 3D Annotations is available in the document preview page.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-3d-viewer/3D-doc-view-tab.png" alt="image" width="600"> -->

Upon clicking it, the page that allows to annotate current 3D Model file shows up. A new annotation button shows up in the right panel clicking which, the annotate mode is activated and a point click on the specific area of 3D Model to annotate can be achieved.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-3d-viewer/3D-doc-new-annotation.png" alt="image" width="600"> -->

The annotation section is also available as standalone web component and can be included in any custom document layout using:

```
<nuxeo-3d-viewer-annotation document="[[document]]"></nuxeo-3d-viewer-annotation> 
```

## Known Limitations

- Only 3D Model files of types: GLB and OBJ are supported for now.
- Dependency on several CLI tools demands a pre-requisite for deployment.

## Future Scope

- Support for thumbnail and multi angle views of the 3D Model file.
- Support for additional Model file types.
