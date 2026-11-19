---
"ft:title": "Generating Packages and Installers"
"ft:originId": "nuxeo_corg_generating-packages-and-installers_index"
---
<!-- source: corg\generating-packages-and-installers\index.html -->

Here are steps for generating packages and installers, making them available for download.

## Nuxeo Packages

See [Creating Nuxeo Packages](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_creating-nuxeo-packages_index).

## Nuxeo Platform (CS, CAP, DM)

### ZIP

The ZIP is produced by [IT-nuxeo-5.4-build](http://qa.nuxeo.org/jenkins/view/Depl/job/IT-nuxeo-5.4-build/) (or [IT-release-on-demand-nuxeo-5.4-build](http://qa.nuxeo.org/jenkins/view/Depl/job/IT-release-on-demand-nuxeo-5.4-build/)) and pushed to the given UPLOAD_URL if [IT-nuxeo-5.4-tests-dm-tomcat](http://qa.nuxeo.org/jenkins/view/Depl/job/IT-nuxeo-5.4-tests-dm-tomcat/) (or [IT-release-on-demand-nuxeo-5.4-tests-dm-tomcat](http://qa.nuxeo.org/jenkins/view/Depl/job/IT-release-on-demand-nuxeo-5.4-tests-dm-tomcat/)) succeeds.

This is part of [the release process](https://docs.hyland.com/access?ft:originId=nuxeo_corg_releasing_index).

### IzPack (.jar, .app, .jnlp, .exe)

Run [IT-nuxeo-5.4-build-izpack](http://qa.nuxeo.org/jenkins/view/Depl/job/IT-nuxeo-5.4-build-izpack/) with parameters:

- NXVERSION
- ZIP_DIR: set a path to use local archives, else they will be retrieved from Maven repositories.
- CODEBASE_URL: for use by JNLP
- UPLOAD_URL

This is generating the jar, app, jnlp and exe installers.

### NSIS (.exe)

Run [IT-nuxeo-5.4-build-windows](http://qa.nuxeo.org/jenkins/view/Depl/job/IT-nuxeo-5.4-build-windows/) with parameters:

- LASTBUILD_URL: Jenkins job's URL for downloading artifact to package
- UPLOAD_URL

### Debian

Run [IT-nuxeo-5.4-build-debian](http://qa.nuxeo.org/jenkins/view/Depl/job/IT-nuxeo-5.4-build-debian/) with parameters:

- VERSION
- ARCHIVE_URL_JBOSS
- ARCHIVE_URL_TOMCAT

Debian packages are uploaded to the [Nuxeo APT repository](http://apt.nuxeo.org/pool/releases/).

### RPM

Currently not available.

### VMs

## Addons

Think about [building Nuxeo Packages for released addons](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_creating-nuxeo-packages_index) and [publishing them on Nuxeo Connect](https://docs.hyland.com/access?ft:originId=nuxeo_studio_delivering-a-customization-package-through-the-nuxeo-marketplace_index).

## Nuxeo CMF

### ZIP

Unzip, `chmod +x *.command bin/``**.sh bin/*ctl bin/**.command`, re-zip.

Upload to `nuxeo@styx:/var/www/www.nuxeo.org/static/staging/cmf-${version}/` and generate md5 checksums.

Download from [http://community.nuxeo.com/static/staging/cmf-${version}/](http://community.nuxeo.com/static/staging/cmf-$%7Bversion%7D/), test and validate.

If ok, move from cmf-${version}.tmp to cmf-${version}.

### IzPack (.jar, .app, .jnlp, .exe)

Script is not enough generic for now. Here's a patch for using [https://github.com/nuxeo/nuxeo-distribution-izpack](https://github.com/nuxeo/nuxeo-distribution-izpack) with CMF: [https://doc.nuxeo.com/assets/corg/generating-packages-and-installers/nuxeo-distribution-izpack-cmf.diff](https://docs.hyland.com/access?ft:originId=nuxeo_assets_corg_generating-packages-and-installers_nuxeo-distribution-izpack-cmf)

Then, steps for generating the jar, app, jnlp and exe are similar as for Nuxeo EP.

### NSIS (.exe)

### Debian

Debian packages are uploaded to the [Nuxeo APT repository](http://apt.nuxeo.org/pool/releases/).

### RPM

Currently not available.

### VMs

## Nuxeo DAM

### ZIP

### IzPack

### NSIS (.exe)

### Debian

Debian packages are uploaded to the [Nuxeo APT repository](http://apt.nuxeo.org/pool/releases/).

### RPM

Currently not available.

### VMs
