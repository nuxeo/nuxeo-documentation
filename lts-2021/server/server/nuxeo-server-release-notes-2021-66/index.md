---
"ft:title": "LTS 2021.66 / LTS 2021-HF66"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-server-release-notes-2021-66_index"
---
<!-- source: nxdoc\2021\nuxeo-server-release-notes-2021-66\index.html -->

## What's New in LTS 2021.66 / LTS 2021-HF66

### CSV Import Optional Trim

Trimming of imported CSV values can be disabled

You can disable trimming of the imported CSV values with the following contribution:

```
  <require>org.nuxeo.ecm.csv.core.properties</require>

  <extension point="configuration" target="org.nuxeo.runtime.ConfigurationService">
    <property name="nuxeo.csv.import.trim">false</property>
  </extension>
```

When importing a CSV with the `CSV.Import` automation operation, you can also set the new `trim` parameter to `false`

### Fix Thumbnail Rendition for JPG With Orientation in EXIF Metadata

Fixed thumbnail rendition for JPG File with orientation in EXIF metadata.
