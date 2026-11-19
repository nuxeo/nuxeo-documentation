---
"ft:title": "LTS 2023.52 / LTS 2023-HF52"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-52_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes-2023-52\index.html -->

## What's New in LTS 2023.52 / LTS 2023-HF52

### Use Versity S3 Gateway in Benchmark to Eliminate Cross-Cloud I/O Bottleneck During Data Import

Benchmark now uses a Versity S3 gateway.

### DublinCoreListener Throws NPE When Dc:contributors Contains a Null Entry, Degrading MoveToColdStorage Throughput Under Batch Load

Stop persisting null values in dc:contributors.

A `WARN` is logged with the message "Skipping null contributor(s) for doc: {}" when a `null` value is submitted for `dc:contributors`.

The `org.nuxeo.ecm.platform.dublincore.service.DublinCoreStorageServiceImpl` logger can be enabled at `DEBUG` level to print a stack trace when a null value is submitted for `dc:contributors`.

### Security Fixes

This release also contains security fixes.
