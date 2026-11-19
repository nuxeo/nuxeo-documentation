---
"ft:title": "NXR"
"ft:originId": "nuxeo_glos_nxr_index"
---
<!-- source: glos\nxr\index.html -->

## NXR (NuXeo application aRchive)

### Definition

The Nuxeo application archive is a structure built by a Nuxeo packaging process. That archive (a ZIP or an exploded directory) contains all the required Nuxeo bundles and third-party libraries assembled as an application. It may contain some configuration files even if those are usually stored either in the Nuxeo bundles, either outside the NXR in the configuration templates directory.

The NXR is aimed at being reorganized when being deployed in a server: it will then become an [EAR](https://docs.hyland.com/access?ft:originId=nuxeo_glos_ear_index), a [WAR](https://docs.hyland.com/access?ft:originId=nuxeo_glos_war_index), a Nuxeo Runtime, ...

Historically, the NXR was called a "Nuxeo EAR" or "Nuxeo assembly".

Main Nuxeo NXR are:

- [nuxeo-distribution-cap](https://maven.nuxeo.org/nexus/index.html#nexus-search;quick~nuxeo-distribution-cap)
- [nuxeo-distribution-dm](https://maven.nuxeo.org/nexus/index.html#nexus-search;quick~nuxeo-distribution-dm)
- [nuxeo-distribution-dam](https://maven.nuxeo.org/nexus/index.html#nexus-search;quick~nuxeo-distribution-dam)
- [nuxeo-distribution-social-collaboration](https://maven.nuxeo.org/nexus/index.html#nexus-search;quick~nuxeo-distribution-social-collaboration)

### Assembly

The NXR is built by Maven using [ant-assembly-maven-plugin](https://github.com/nuxeo/ant-assembly-maven-plugin). See for instance [nuxeo-distribution/nuxeo-distribution-cap](https://github.com/nuxeo/nuxeo-distribution/tree/master/nuxeo-distribution-cap).

### Usage

The NXR is used in the build process. It is repackaged in a [Marketplace Package](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_creating-nuxeo-packages_index) for being later deployed in a server. Both NXR and Marketplace Package are multi-server compliant.

Standard NXR content

```
 nuxeo.nxr/
|-- artifacts.properties
|-- test-artifacts.properties
|-- bundles (Nuxeo bundles)
`-- lib (third-party libraries)
```

The following resources are usually not included in NXR. Thus, they can be included in the Marketplace Package for being installed as part of a specific configuration template.

Sample resources usually moved out from NXR to the configuration templates

```
|-- META-INF
|   `-- templates
|-- config
`-- plugins
```
