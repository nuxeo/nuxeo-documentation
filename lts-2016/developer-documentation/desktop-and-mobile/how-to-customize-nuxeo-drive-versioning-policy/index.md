---
"ft:title": "How to Customize Nuxeo Drive Versioning Policy"
"ft:originId": "nuxeo_nxdoc_810_how-to-customize-nuxeo-drive-versioning-policy_index"
---
<!-- source: nxdoc\810\how-to-customize-nuxeo-drive-versioning-policy\index.html -->

## How to Configure the Versioning Delay or Version Increment

You can configure two parameters of Nuxeo Drive versioning policy thanks to the extension point [fileSystemItemFactory](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewContribution/org.nuxeo.drive.adapters--fileSystemItemFactory): the last edit delay until a new version is created and which version increment will occur (minor or major).

For example, to create a major version if the document is modified 30 minutes after the last change, use this contribution:

```
  <require>org.nuxeo.drive.adapters</require>

  <extension target="org.nuxeo.drive.service.FileSystemItemAdapterService"
    point="fileSystemItemFactory">

    <fileSystemItemFactory class="org.nuxeo.drive.service.impl.DefaultFileSystemItemFactory" name="defaultFileSystemItemFactory" order="40">
      <parameters>
        <parameter name="versioningDelay">1800</parameter>
        <parameter name="versioningOption">MAJOR</parameter>
      </parameters>
    </fileSystemItemFactory>

  </extension>
```

## How to Change Nuxeo Drive Versioning Policy

If you need to make more changes on the versioning mechanism in Nuxeo Drive:

1. Write your own implementation of [VersioningFileSystemItemFactory](http://community.nuxeo.com/api/nuxeo/8.2/javadoc/org/nuxeo/drive/service/VersioningFileSystemItemFactory.html) interface, and in particular write the expected behavior in the [needsVersioning](http://community.nuxeo.com/api/nuxeo/8.2/javadoc/org/nuxeo/drive/service/VersioningFileSystemItemFactory.html#needsVersioning%28org.nuxeo.ecm.core.api.DocumentModel%29) method.
2. Contribute to the `fileSystemItemFactory` extension point to use your new class:

```
  <extension target="org.nuxeo.drive.service.FileSystemItemAdapterService"
    point="fileSystemItemFactory">

    <fileSystemItemFactory class="com.sample.drive.CustomFileSystemItemFactory" name="customFileSystemItemFactory" order="20"/>

  </extension>
```

**Related Documentation**

- [Nuxeo Drive developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-drive_index)
- Nuxeo Drive FAQ
- [How to Manually Initialize or Deploy a Nuxeo Drive Instance](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-manually-initialize-or-deploy-a-nuxeo-drive-instance_index)
