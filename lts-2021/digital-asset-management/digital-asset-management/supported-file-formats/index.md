---
"ft:title": "Supported File Formats"
"ft:originId": "nuxeo_nxdoc_2021_supported-file-formats_index"
---
<!-- source: nxdoc\2021\supported-file-formats\index.html -->

Nuxeo Platform supports a large number of file formats: Office documents, pictures, videos etc. This page provides a non-exhaustive list of the supported file format, and how they are, processed within Nuxeo Platform.

## Introduction

The file support table is based on the standard set of engines typically deployed with Nuxeo Platform. We have noted where other engines could be used. The standard engines are ImageMagick, FFMPEG, OpenOffice and accessing various embedded previews (referenced in the [Installing and Setting Up Related Software](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_installing-and-setting-up-related-software_index) page).

In case there are format limitations:

- It is always possible to manage the native files and supply Nuxeo a readable preview (e.g. export from native app before upload).
- Nuxeo can integrate [new converters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-contribute-a-command-line-converter_index) and generate a new format which can be correctly interpreted.

!!! Tip
    **Hyland University:** Watch the related courses on Hyland University: [DAM Concepts](https://university.hyland.com/courses/e4098)

    <img src="../images/ed2467b9-4529-4cca-9843-0b46f8cd3d62.png" alt="university_dam.png" width="650">


## File Support Table

The support table contains the following columns:

- **Metadata extraction**: Nuxeo Platform can capture basic file information. As an example, Nuxeo Platform can extract the dimensions, format, color profile, bit depth by channel, EXIF / IPTC information from picture documents.
- **Preview**: Nuxeo Web UI can display a preview of the document without having to download it.
- **Encode / Transcode**: Nuxeo Platform can create different conversions / renditions of the file.
- **Mimetype recognition**: Nuxeo Platform can associate a specific file extension to a particular document type.
- **NEV Support**: The file can be previewed and annotated thanks to the [Nuxeo Enhanced Viewer](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-enhanced-viewer_index)

You can read the following extension point to understand the default DAM contributions, and extend it when needed:

- [Extension point for supported file mimetypes](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.mimetype.service.MimetypeRegistryService--mimetype)
- [Extension point related to the fileManager, and map file extensions with document types](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.filemanager.service.FileManagerService--plugins)

You can use this URL to access sample files: [https://filesamples.com/](https://filesamples.com/).

### Picture Files

Most picture formats are supported via [ImageMagick](https://imagemagick.org/index.php).

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Metadata Extraction</th>
<th>Preview</th>
<th>Encode / Transcode</th>
<th>Mimetype Recognition</th>
<th>NEV Support</th>
<th>Additional Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>.jpeg</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.jpg</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.png</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.ps</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Image saved in the PostScript</td>
</tr>
<tr>
<td>.psd</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Photoshop file</td>
</tr>
<tr>
<td>.raw</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.svg</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.xmp</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Metadata file used by Adobe programs such as Photoshop and Bridge</td>
</tr>
<tr>
<td>.tif</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.tiff</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.eps</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Graphics file saved in the Encapsulated PostScript (EPS) file format</td>
</tr>
<tr>
<td>.gif</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.ai</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Drawing created with Adobe Illustrator</td>
</tr>
<tr>
<td>.bmp</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.jp2</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.emf</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Vector graphic saved in the Enhanced Windows Metafile (EMF) format</td>
</tr>
<tr>
<td>.cr2</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Raw camera image created by various Canon digital cameras</td>
</tr>
<tr>
<td>.crw</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Uncompressed and unprocessed Camera RAW image file from a Canon digital camera</td>
</tr>
<tr>
<td>.nef</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Raw photo captured by a Nikon digital camera</td>
</tr>
<tr>
<td>.dng</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>RAW camera image saved in the Digital Negative (DNG) format</td>
</tr>
<tr>
<td>.heif</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>So far, encoding in this format is proprietary to Apple. Besides like camera RAW is seems a one-way conversions since data is lost when moving to raster format like TIFF etc.</td>
</tr>
<tr>
<td>.cdr</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.dwg</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>AutoDesk has free player which can be integrated and used for UI display. Or as noted above save off another format to use for the preview like stl, fbx etc.</td>
</tr>
<tr>
<td>.iff</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>Engines like LeadTools can support it</td>
</tr>
<tr>
<td>.mos</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>Uncompressed digital images</td>
</tr>
<tr>
<td>.wmf</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>ImageMagick renders WMF files using the dimensions specified by the metafile header.</td>
</tr>
<tr>
<td>.tga</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td></td>
</tr>
</tbody>
</table>

#### Image Profiles / Resolutions

The following picture profiles can be correctly interpreted by Nuxeo Platform (Metadata extraction, preview, encode / transcode and mimetype recognition):

- 72 RGB DPI
- 150 DPI (CMYK, 39L, RGB)
- 300 DPI (CMYK, 39L, SWOP, Gracol)
- 600 DPI (CMYK, 39L, SWOP, Gracol)

### Video Files

Most video formats are supported via [FFMPEG](https://www.ffmpeg.org/general.html).

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Metadata Extraction</th>
<th>Preview</th>
<th>Encode / Transcode</th>
<th>Mimetype Recognition</th>
<th>NEV Support</th>
<th>Additional Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>.avi</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.flv</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.m4v</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.mov</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.mp4</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.mpeg</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.mpg</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.ogg</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.ogv</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Part of OGG format, which is supported.</td>
</tr>
<tr>
<td>.wmv</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.fla</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>This is native flash editable - not an output from Flash - but can render from flv or swf.</td>
</tr>
<tr>
<td>.hdv</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>Recording of high-definition video on DV cassette tape. Not supported in FFMPEG. May be other engines - or if you use existing transcode software.</td>
</tr>
<tr>
<td>.hevc</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>High Efficiency Video Coding, also known as H.265 and MPEG-H Part 2, is a video compression standard designed as part of the MPEG-H project as a successor to the widely used Advanced Video Coding</td>
</tr>
<tr>
<td>.qt</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>QuickTime files</td>
</tr>
<tr>
<td>.swf</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Not tested</td>
<td>SWF is an Adobe Flash file format used for multimedia, vector graphics and ActionScript</td>
</tr>
</tbody>
</table>

#### Video Profiles / Resolutions

The following video profiles can be correctly interpreted by Nuxeo Platform:

- 16:9
- 1200kbps or higher bit rate
- 4K, 1080p, 720p, or 480p largest frame size possible(frame size should support 1080p or 720p resolutions)
- original aspect ratio (ideally, no black bars)
- de-interlaced or progressive scan

### Audio Files

Most audio formats are supported via [FFMPEG](https://www.ffmpeg.org/general.html).

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Metadata Extraction</th>
<th>Preview</th>
<th>Encode / Transcode</th>
<th>Mimetype Recognition</th>
<th>NEV Support</th>
<th>Additional Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>.mp3</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.mpga</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Compressed audio file encoded with MPEG-1 Layer 3 compression</td>
</tr>
<tr>
<td>.mp2</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.m3u</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Media playlist file</td>
</tr>
<tr>
<td>.wav</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.aif</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>Standard data format for Audio Interchange File format</td>
</tr>
<tr>
<td>.aifc</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.aiff</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.ogg</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.oga</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.spx</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td>CAM (computer-aided manufacturing) file that contains stitching instructions for creating embroideries with a Pfaff sewing machine</td>
</tr>
<tr>
<td>.flac</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.ogm</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.ogx</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.aac</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
</tbody>
</table>

### Artworks Files / 3D Format

Nuxeo offers multiple approaches to 3D support. The [Nuxeo 3D addon](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-3d_index) is available as well as an alternative approach that relies on a viewer that displays GLB files that serve as previews for any native formats. The Nuxeo 3D addon uses Blender as the render engine and three.js for the embedded viewer in Nuxeo Web UI.

All formats are rendered into GTLF for display in the viewer and can natively read any of the formats indicated below. Formats that can’t be natively rendered are supported using supplied GLB files that serve as the preview.

!!! Tip
    **Compound Asset Support:** Compound Asset Support refers to supporting a set of files as a single asset object while preserving the subcomponents as individual assets and recording the relationships among them all. This is especially important most 3D formats require a set of files.


!!! Caution
    **NEV Support:** The NEV Support is not provided for 3D files for now.


<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Metadata Extraction</th>
<th>Preview</th>
<th>Compound Relationship Support</th>
<th>Encode / Transcode</th>
<th>Mimetype Recognition</th>
<th>Additional Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>.dae</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Collada format</td>
</tr>
<tr>
<td>.3ds</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>3D Studio format</td>
</tr>
<tr>
<td>.fbx</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>FBX format</td>
</tr>
<tr>
<td>.ply</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Stanford format</td>
</tr>
<tr>
<td>.obj</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Wavefront format</td>
</tr>
<tr>
<td>.x3d</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>X3D Extensible 3D format</td>
</tr>
<tr>
<td>.stl</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.blend</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
<td>Blender format. 3D Plug-in is Blender-based so naturally supported</td>
</tr>
<tr>
<td>.bip</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Keyshot format</td>
</tr>
<tr>
<td>.ksp</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Keyshot package format</td>
</tr>
<tr>
<td>.mb</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Maya format</td>
</tr>
<tr>
<td>.ixo</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Modo format. Note extant integration with Modo (described below)</td>
</tr>
<tr>
<td>.glTF</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>GL Transmission format. 3D plug in renders GLTF format to display in UI. Stand-along viewer also uses GLB previews. Usually the common transmission format across company (gltf/glb). Conversions also allowed though ketchFab support</td>
</tr>
<tr>
<td>.abc</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Via SketchFab support</td>
<td></td>
<td>Alembic format. 3D plug in renders GLTF format to display in UI. Stand-along viewer also uses GLB previews. Usually the common transmission format across company (gltf/glb)</td>
</tr>
<tr>
<td>.dxf</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Via SketchFab support</td>
<td></td>
<td>Autodesk format</td>
</tr>
<tr>
<td>.3dm</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>McNeel Rhino format</td>
</tr>
<tr>
<td>.bw</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Vstitcher format</td>
</tr>
<tr>
<td>.zprj</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Clo format</td>
</tr>
<tr>
<td>.u3ma</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Browzwear fabric format. Previews are done by default since they are supplied as image files and rendering not required</td>
</tr>
<tr>
<td>.zfab</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Clo3d fabric format</td>
</tr>
<tr>
<td>.cway</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>Colorway format</td>
</tr>
<tr>
<td>.dci</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td>DCI (Deep Color Image) format</td>
</tr>
<tr>
<td>.iges</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td></td>
</tr>
<tr>
<td>.step</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td></td>
</tr>
<tr>
<td>.indd</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>Also offer <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-for-adobe-cc_index">Nuxeo Adobe CC Connector</a> and URL-based placed object linking</td>
</tr>
<tr>
<td>.idml</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
<td>Also offer <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-for-adobe-cc_index">Nuxeo Adobe CC Connector</a> and URL-based placed object linking</td>
</tr>
<tr>
<td>.prt</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td></td>
</tr>
<tr>
<td>.sldprt</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td></td>
</tr>
<tr>
<td>.f3d</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td></td>
</tr>
<tr>
<td>.axf</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td></td>
</tr>
<tr>
<td>.c4d</td>
<td>with a GLB</td>
<td>✓</td>
<td>✓</td>
<td>Conversion requires proprietary engine</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

## Office File Support Table

### Document Files

Most document file formats are supported via [LibreOffice](https://www.libreoffice.org/).

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Preview</th>
<th>Encode / Transcode</th>
<th>Mimetype Recognition</th>
<th>NEV Support</th>
<th>Additional Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>.doc</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.docx</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.odt</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.rtf</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.pdf</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.ppt</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.pptx</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.xls</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.xlsx</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.txt</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.key</td>
<td></td>
<td></td>
<td>✓</td>
<td>Not tested</td>
<td>Apple Keynote files (for presentations)</td>
</tr>
</tbody>
</table>

### Container Files

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Preview</th>
<th>Mimetype Recognition</th>
<th>NEV Support</th>
<th>Additional Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>.rar</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.sit</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
<tr>
<td>.zip</td>
<td>✓</td>
<td>✓</td>
<td>Not tested</td>
<td></td>
</tr>
</tbody>
</table>

### Mail Files

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Metadata extraction</th>
<th>Preview</th>
<th>Encode / Transcode</th>
<th>Mimetype Recognition</th>
<th>NEV Support</th>
<th>Additional Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>.eml</td>
<td>Only with the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-outlook-connector_index">Nuxeo Outlook Connector</a></td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td>This format contains HTML which can be extracted and displayed.</td>
</tr>
<tr>
<td>.msg</td>
<td>Only with the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-outlook-connector_index">Nuxeo Outlook Connector</a></td>
<td>Only with the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-outlook-connector_index">Nuxeo Outlook Connector</a></td>
<td>✓</td>
<td></td>
<td>✓</td>
<td>This format contains HTML which can be extracted and displayed.</td>
</tr>
</tbody>
</table>

### Internet Files

Web files can be managed and code viewed but that's different than rendering a web page based on all these web-code files. Direct preview of web code has been done but requires UI customization depending on how you want these pages to display.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Preview</th>
<th>Mimetype Recognition</th>
<th>NEV Support</th>
<th>Additional Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>.css</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.htm</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.html</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.xml</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
<tr>
<td>.js</td>
<td>✓</td>
<td>✓</td>
<td>✓</td>
<td></td>
</tr>
</tbody>
</table>
