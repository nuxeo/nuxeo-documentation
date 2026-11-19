---
"ft:title": "LTS 2023.34 / LTS 2023-HF34"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-34_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes-2023-34\index.html -->

## What's New in LTS 2023.34 / LTS 2023-HF34

### The Number of Documents in a Collection Should Be Capped

Number of documents in a Collection is now capped.

The number of documents in a collection is now capped at 10000 for LTS-2025 and 100000 for LTS-2023. This value can be customized with the `nuxeo.collection.max.size` Nuxeo configuration property.

Fields `collection:documentIds` and `collectionMember:collectionIds` are no longer added to the fulltext index.

### Fix Broken Annotation Json Writer Marshaller When Overriding Comment Json Writer Marshaller

Improve Marshaller resolution algorithm.

The Marshaller resolution algorithm has been improved for `Collection` entities by taking into account their parameter type.

This fixes several Marshaller resolution issues, not necessarily tied to Collection, because the `Comparable` contract imposed by the JDK was not respected.

One of those fixes is to effectively disable a marshaller by contributions.

### Remove Buildnumber-Maven-Plugin From Default Execution

The buildnumber-maven-plugin has been removed from default Maven execution.

### Make Possible to Relax Package Installation With Docker Image

You can now relax package installation when building your Nuxeo Docker image.

The `install-packages.sh` script present in the Nuxeo Docker image has been improved to be able to get the `--relax [no|yes]` option. It defaults to `no` if not provided.
