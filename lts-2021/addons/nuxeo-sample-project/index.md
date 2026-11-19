---
"ft:title": "Nuxeo Sample Project"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2021"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-sample-project_index"
---
<!-- source: nxdoc\2021\nuxeo-sample-project\index.html -->

[Nuxeo Sample](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-sample) registers bare contributions defined in [https://github.com/nuxeo/nuxeo-sample-project](https://github.com/nuxeo/nuxeo-sample-project) to help developers discover contributions mechanism.

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

## Samples

### Content Enricher

[Documentation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-enrichers_index)

Related files:

- `Enricher`: [SampleDocumentEnricher.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/java/org/nuxeo/sample/SampleDocumentEnricher.java)
- `Contribution`: [sample-document-enricher-contrib.xml](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/resources/OSGI-INF/sample-document-enricher-contrib.xml)
- `Unit Test`: [SampleDocumentEnricherTest.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/test/java/org/nuxeo/sample/SampleDocumentEnricherTest.java)

### Asynchronous Listener

[Documentation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_events-and-messages_index)

Related files:

- `Listener`: [SampleAsyncListener.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/java/org/nuxeo/sample/SampleAsyncListener.java)
- `Contribution`: [sample-async-listener-contrib.xml](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/resources/OSGI-INF/sample-async-listener-listener-contrib.xml)
- `Unit Test`: [TestSampleAsyncListener.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/test/java/org/nuxeo/sample/TestSampleAsyncListener.java)

### Synchronous Listener

[Documentation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_events-and-messages_index)

Related files:

- `Listener`: [SampleSyncListener.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/java/org/nuxeo/sample/SampleSyncListener.java)
- `Contribution`: [sample-sync-listener-contrib.xml](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/resources/OSGI-INF/sample-sync-listener-listener-contrib.xml)
- `Unit Test`: [TestSampleSyncListener.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/test/java/org/nuxeo/sample/TestSampleSyncListener.java)

### Operation

[Documentation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_contributing-an-operation_index)

Related files:

- `Operation`: [SampleOperation.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/java/org/nuxeo/sample/SampleOperation.java)
- `Contribution`: [sample-operation-contrib.xml](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/resources/OSGI-INF/sample-operation-operation-contrib.xml)
- `Unit Test`: [TestSampleOperation.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/test/java/org/nuxeo/sample/TestSampleOperation.java)

### Service

[Documentation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_runtime-and-component-model_index)

Related files:

- `Service Interface`: [SampleService.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/java/org/nuxeo/sample/SampleService.java)
- `Service Implementation`: [SampleServiceImpl.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/java/org/nuxeo/sample/SampleServiceImpl.java)
- `Contribution`: [sample-service.xml](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/main/resources/OSGI-INF/sample-service-service.xml)
- `Unit Test`: [TestSampleService.java](https://github.com/nuxeo/nuxeo-sample-project/blob/master/nuxeo-sample/src/test/java/org/nuxeo/sample/TestSampleService.java)

## To Go Further

Do not hesitate to give a look to [Nuxeo CLI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-cli_index). We built it to help you reducing the amount of boilerplate you have to write.
