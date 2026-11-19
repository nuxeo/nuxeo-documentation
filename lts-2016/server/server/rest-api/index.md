---
"ft:title": "REST API"
"ft:originId": "nuxeo_nxdoc_810_rest-api_index"
---
<!-- source: nxdoc\810\rest-api\index.html -->

Nuxeo REST API is available on Nuxeo Platform server. All endpoints follow the URL:

`http://NUXEO_SERVER/nuxeo/api/v1/*`

This page explains the organization and scope of the existing endpoints and other additional mechanisms which extend the behavior of the API.

## Scope and Concepts

Nuxeo provides a complete API accessible via HTTP/HTTPS. This API is the best way to remotely integrate portals, workflow engines, ESBs and custom applications written in JavaScript, Ruby, etc, with the Nuxeo Platform repository. See [REST API Endpoints](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_rest-api-endpoints_index) for more detailed information on the endpoints provided by Nuxeo REST API and how to contribute your own.

### Additional Features

The Nuxeo REST API offers several additional features compared to a standard REST API:

- the ability to pipe command calls on a resource
- the use of [Content enrichers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_content-enrichers_index) in request headers which allow you to request more information with the returned resources (for example, receiving all of a document's children in addition to the document itself)
- the use of [Web Adapters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_rest-api-web-adapters_index) which transform the resources returned (for example, getting all the tasks of a document, or its related documents)

## Learn more

- Visit the [Nuxeo API playground](http://nuxeo.github.io/api-playground/) to experiment with different endpoints on your Nuxeo instance. You can read the [Nuxeo Platform API Playground documentation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_howto-nuxeo-api-playground_index) for more information on how to use it.
- Follow our [Working with the REST API](https://university.hyland.com/courses/e4138) course at [Hyland University](https://university.hyland.com).
- Follow a cURL tutorial on how to [create a document in the repository and bind a binary to it](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_howto-upload-file-nuxeo-using-rest-api_index)
- Check out some [consecutive cURL calls to get familiar with the resources/command variations of the API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_using-curl_index)
- Read a [blog post](http://blogs.nuxeo.com/development/2013/10/building-pluggable-rest-api/) that discusses advanced concepts of Nuxeo REST API with a few examples.
- A client sample [nuxeo-travel-expenses](https://github.com/nuxeo/nuxeo-travel-expenses) (available on [GitHub](https://github.com/nuxeo/nuxeo-travel-expenses)) based on web components and [polymer framework](https://www.polymer-project.org/) demonstrating how to use the workflow REST API.

## Available Client SDKs

We provide several client SDKs to make it even easier to use the API integrated with the Nuxeo Platform.

- [JavaScript Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_javascript-client_index)
- [Java Client](https://docs.hyland.com/access?ft:originId=nuxeo_client-java_3.2_index)
- [Python Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_python-client_index)
- [.NET Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_net-client_index) — Nuxeo .NET Client is a cross-platform client library developed in C# for the Nuxeo Automation and REST API.
- [iOS Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_ios-client_index)
- [Android Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_android-client_index)
- [PHP Automation Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_php-automation-client_index) — A PHP automation client is made available on GitHub. You can use it and ask for commit rights on the project if you want to improve it or fix a bug. The project contains the library and some sample use cases.
- [Client API Test suite (TCK)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_client-api-test-suite-tck_index) — This chapter provides a test suite that can be used to test the implementation of an automation client library.
- [DART Client](https://github.com/nelsonsilva/nuxeo-dart-client)
- [Using cURL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_using-curl_index) — In this example we are using the UNIX curl command line tool to demonstrate how to invoke remote operations.
