---
"ft:title": "Nuxeo 3D"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2021"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-3d_index"
---
<!-- source: nxdoc\2021\nuxeo-3d\index.html -->

[Nuxeo Platform 3D](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-platform-3d) provides support for 3D file types.

## Installation and Configuration

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

However this addon depends on external software - [Docker](https://www.docker.com/) - for conversion and rendering.

After the Nuxeo 3D addon is installed, the new 3D document type is available.

<img src="images/available-doc-types.png" alt="image" width="600">

### Docker usage

Nuxeo Platform 3D requires Docker to perform content conversion and rendering. Using Docker makes the installation process simpler, freeing from installing and configuring specific versions of several third party software.

To install Docker:

1. Follow the instructions at [Get Docker](https://www.docker.com/products/overview) on Docker's official site.

    To check if Docker is properly installed, run `docker -v` anywhere on the command line console. As result, Docker version and build information should be shown.

2. In Docker settings, make sure that the server where the Nuxeo instance and Docker are installed can access the repository ([https://hub.docker.com/_/nuxeo)](https://hub.docker.com/_/nuxeo)). If that's not the case, add it to the repositories.

Nuxeo Platform 3D relies on two Docker images that are available on [Nuxeo's Docker Hub account](https://hub.docker.com/u/nuxeo/). The Nuxeo server will trigger the download and installation of these two images, so you don't need to set them up in Docker.

The required Docker images are:

- [Blender image](https://hub.docker.com/r/nuxeo/blender/) - This image installs the correct version of Blender with the needed plugins on it.

    [Blender](https://www.blender.org/) is a free and open source 3D content suite. In Nuxeo Platform 3D, it is used to convert several 3D formats to Collada - as an intermediate format - to be later processed. It is also used to render canonical views that can be defined. These renderings are generated with [Cycles Render Engine](https://www.blender.org/manual/render/cycles/). It allows for a ray-tracing rendering which produces high quality results. In order to convert Blender materials to Cycles materials, a plugin is activated and set up. 3D content support is therefore limited to Blender support which is best-in-class on the open source landscape.

- [Collada2glTF](https://hub.docker.com/r/nuxeo/collada2gltf/) - This image installs v1.0-draft2 of [Collada2glTF](https://github.com/KhronosGroup/COLLADA2GLTF/wiki).

    Collada2glTF is the official converter from Collada format to glTF - transmission format - developed by the Khronos Group to allow a broad adoption of glTF 3D format. It converts from the intermediate format to the final transmission format made available with level of detail on the content's view.


!!! Caution
    **JSF UI:** If you are working on JSF UI (DEPRECATED), make sure to install the JSF UI version of this addon, available [here](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-platform-3d-jsf-ui).


## Functional Overview

The 3D document type is fully integrated in the Nuxeo Platform and is available alongside the other document types. It can be created the same way as the platform default document types, getting the same metadata and collaborative features (see details below).

The supported 3D file formats are:

- Collada (.dae)
- 3D Studio (.3ds)
- FBX (.fbx)
- Stanford (.ply)
- Wavefront (.obj)
- X3D Extensible 3D (.x3d)
- Stl (.stl)

A 3D document is typically composed of a 3D main file and attachments for the 3D assets, such as textures. When a main 3D model file is assigned to a 3D document, a processing routine is initiated to extract metadata from the model, create 2D renditions (render views) and build the model's transmission formats. When this processing is completed, the 3D document view shows a 3D preview of the document, the configured render views, the transmission formats' details and the files that make up the content of the 3D document. Replacing the main file or the attachments of a 3D document also triggers the processing routine, so that the render views and transmission formats can be updated.

To create a 3D document, you can either attach the 3D file as main content of the document and then attach the textures files, or you can directly attach a standalone ZIP file as main content of the 3D document, that holds all the 3D resources for the document. This second way to proceed allows a directory structure inside the ZIP.

Available features on 3D document type:

- Edit metadata
- Versioning of document
- [Tagging](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_tags_index)
- Add to collections
- Relations
- Publishing

Features not available on 3D document type:

- Default workflows

<img src="images/full.png" alt="image" width="600">

#### 3D Preview

The 3D preview allows a complete visualization of the 3D document in real-time: you can rotate, pan and zoom on the 3D model.

<img src="images/preview.png" alt="image" width="350">

Preview is done through a WebGL rendering.

#### Render Views

The configured render views are presented as a set of 2D orthographic renderings of the original 3D model. These renders provide an exact representation of the model in the parametrized views. The render views can be downloaded in full resolution. Clicking on a render view changes the camera position of the currently loaded model in the 3D Preview to match the rotation of the render view.

<img src="images/renders.png" alt="image" width="600">

#### Transmission Formats

Transmission formats are useful to represent the original 3D model as compact (if configured to restrict the level of detail) and fast loading assets. Various options are available to restrict the level of detail of a model:

- Geometry: A transmission format can be configured to limit the number of polygons of a model by setting a percentage and/or a maximum number of polygons. If both options are set, the transmission format geometry will be limited by the stricter limit.
- Textures: A transmission format can be configured to limit the size of each texture file (2D image) by setting a percentage and/or a maximum resolution. If both options are set, each transmission format texture will be limited by the stricter limit.

In order to prevent destructive effects of level of detail reductions on model geometry and textures, heuristics are used to evaluate whether or not a level of detail reduction can be applied to a model. If a level of detail reduction is successful, a check-mark symbol is shown. Symbols are displayed if a reduction in level of detail could be applied or not (check-mark and warning symbols, respectively). When a level of detail ratio cannot be applied to a model, the lowest non-destructive ratio is used.

Details for each transmission format include the number of polygons and combined file size of all textures (if any are used).

Each transmission format can be loaded and viewed directly on the 3D Preview and can be downloaded as a glTF file.

<img src="images/transmissions.png" alt="image" width="600">

## Technical Overview

### Schema

- `transmissionFormats`: Fast loading format created from the original model. These can configured to represent lower levels of detail of the original model. Stored as glTF files.
- `renderViews`: Renditions of the model (2D renderings).
- `info`: Geometric properties and metadata of the 3D model.

### Facets

- `ThreeD`: The facet to put on document types that should be considered as 3D. This facet comes with the following schemas:

    - `file`: Main model file.
    - `files`: Resources that are referenced by the main model file (i.e. textures, materials, etc.).
    - `threed`: Metadata, transmission formats and renditions of the 3D model.


### Document Type

- `ThreeD`: Default type in Nuxeo that handles 3D model files. It comes with the `ThreeD`, `Commentable`, `Versionable` and `Publishable` facets.

#### Listeners

- `ThreeDBatchGenerationListener`: Updates the transmission formats and render views of the 3D document if the main model file or attachment is changed.
- `ThreeDBatchCleanerListener`: Checks if 3D information has changed and cleans the 3D document data when a the transmission formats and render views are scheduled to be updated.

#### File Manager Plugin

The plugin `ThreeDPlugin` is contributed to the [File Manager](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_file-manager_index) to create `ThreeD` documents when the imported file mime type matches one of the following:

- `model/vnd.collada+xml` (Collada)
- `application/x-3ds` (3D Studio)
- `application/octet-stream` (FBX)
- `text/x-c` (Stanford)
- `text/wavefront-obj` (Wavefront)
- `model/x3d+xml` (X3D Extensible 3D)
- `application/sla` (STL)
- `model/gltf+json` (glTF)
- `application/zip` (Zip Archive)

#### Exposed Extension Points

The `ThreeDService` exposes three extension points:

- `renderViews`: Configurations of the available render views. It uses Spherical Coordinate System for camera position.

        <extension target="org.nuxeo.ecm.platform.threed.service.ThreeDService" point="renderViews">
          <renderView name="isometric" azimuth="225" zenith="45" width="1920" height="1080"
            enabled="true" rendition="true" renditionVisible="true"/>
        </extension>

- `automaticRenderViews`: Default render views to be generated when a 3D document is created or updated.

        <extension target="org.nuxeo.ecm.platform.threed.service.ThreeDService" point="automaticRenderViews">
          <automaticRenderView order="0" name="isometric" enabled="true"/>
        </extension>

- `automaticLOD`: Default transmission formats to be generated when a 3D document is created or updated. Ideally, these represent different levels of detail of the same original 3D model.

        <extension target="org.nuxeo.ecm.platform.threed.service.ThreeDService" point="automaticLOD">
          <automaticRenderLOD order="0" name="Full" percPoly="100" percTex="100"
            enabled="true" rendition="true" renditionVisible="true"/>
          <automaticRenderLOD order="1" name="Half" percPoly="50" percTex="50"
            enabled="true" rendition="true" renditionVisible="true"/>
          <automaticRenderLOD order="2" name="ThousandPolysMax" percPoly="100" maxPoly="1000"
            percTex="100" enabled="true" rendition="true" renditionVisible="true"/>
          <automaticRenderLOD order="3" name="HDTexturesMax" percPoly="100" percTex="100"
            maxTex="1280x720" enabled="true" rendition="true" renditionVisible="true"/>
        </extension>


**Related Documentation**

- [DAM documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_digital-asset-management-dam_index)
