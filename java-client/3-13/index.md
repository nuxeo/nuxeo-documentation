---
"ft:title": "Java Client"
"prodname": "Nuxeo"
"component": "Client SDKs"
"vrm_release": "3.13"
"ft:locale": "en-US"
"ft:originId": "nuxeo_client-java_3.13_index"
---
<!-- source: client-java\3.13\index.html -->

The Nuxeo Java Client is a Java client library for Nuxeo REST API.

It is compatible with all Nuxeo versions as of LTS 2015.

!!! Caution
    **breaking changes:** Method calls to *Repository#queryByProvider* with `queryParam = null` won't compile anymore because of the introduction of `namedParameters` to the *queryByProvider* method. You need to remove the `null` given to `queryParam` parameter.


## Getting Started

Follow this [tutorial](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_setting-up-your-nuxeo-environment_index) to have a running Nuxeo instance on your local machine.

## Installation

To use nuxeo-java-client, you can download it from our Nexus: [Nuxeo Client Library 3.13.0](https://packages.nuxeo.com/#browse/search/maven=attributes.maven2.artifactId%3Dnuxeo-java-client%20AND%20version%3D3.13.0).

If you use Maven, you need to have nuxeo-java-client as dependency:

```
<dependency>
  <groupId>org.nuxeo.client</groupId>
  <artifactId>nuxeo-java-client</artifactId>
  <version>3.13.0</version>
</dependency>

<repository>
  <id>public-releases</id>
  <url>https://packages.nuxeo.com/repository/maven-public</url>
</repository>
```

## Client Creation

Nuxeo Java Client is created with help of its `Builder`. Once every options are submitted, last step is to build the client and test the connection to Nuxeo Server:

```
NuxeoClient client = new NuxeoClient.Builder()
                                    .url("http://localhost:8080/nuxeo")
                                    .authentication("Administrator", "Administrator")
                                    .schemas("*") // fetch all document schemas
                                    .connect();
```

Client is now ready to execute requests to Nuxeo Server. After its creation, it will contain the current Nuxeo user and the Nuxeo Server version.

More documentation about client [options](https://docs.hyland.com/access?ft:originId=nuxeo_client-java_3.13_configuration_index).

!!! Note
    **just build the client:** You can use `build` instead of `connect` to not perform any request to check the authentication.


## Fetch Your First Document

Below is how we can retrieve default domain from a stock Nuxeo Server:

```
Document domain = client.repository().fetchDocumentByPath("/default-domain");
String title = domain.getPropertyValue("dc:title"); // should be equal to "Domain"
```

## Compatibility

The 3.13 Nuxeo Java Client version is compatible with Java 11 and greater.

**Related sections in this documentation**

- [Nuxeo - Getting Started](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_getting-started_index)
- [Nuxeo - Setting up your environment](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_setting-up-your-nuxeo-environment_index)
