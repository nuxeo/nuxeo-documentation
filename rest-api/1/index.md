---
"ft:title": "REST API"
"prodname": "Nuxeo"
"component": "REST API"
"vrm_release": "1"
"ft:locale": "en-US"
"ft:originId": "nuxeo_rest-api_1_index"
---
<!-- source: rest-api\1\index.html -->

The Nuxeo REST API is available on a Nuxeo Server. <br> All endpoints follow the URL:

```
https://NUXEO_SERVER/nuxeo/api/v1/ENDPOINT
```

This page explains the organization and scope of the existing endpoints and other additional mechanisms which extend the behavior of the API.

!!! Tip
    **Nuxeo University:** Watch the related [course on Nuxeo University](https://university.nuxeo.com/learn/public/course/view/elearning/66/rest-api).


## Example

Get the `default-domain` document by its path:

```
curl -u Administrator:Administrator  https://nightly.nuxeo.com/nuxeo/api/v1/path/default-domain
```

## Scope and Concepts

The Nuxeo REST API is the best way to remotely integrate portals, workflow engines, Enterprise Service Bus (ESBs) and custom applications written in JavaScript, Ruby, etc, with a Nuxeo Server.

See [Endpoints](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_endpoints_index) for more detailed information on the provided endpoints and how to contribute your own.

## Additional Features

The Nuxeo REST API offers several additional features compared to a standard REST API:

- The use of [Content enrichers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-enrichers_index) in request headers which allow you to request more information with the returned resources (for example, receiving all of a document's children in addition to the document itself).
- The use of [Web Adapters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api-web-adapters_index) which transform the resources returned (for example, getting all the tasks of a document, or its related documents).
- The ability to pipe command calls on a resource.

## Learn More

- Visit the [Nuxeo API Playground](http://nuxeo.github.io/api-playground/) to experiment with different endpoints on your Nuxeo instance. You can read the [Nuxeo API Playground](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-api-playground_index) documentation for more information on how to use it.
- Discover the Nuxeo Platform and its features through its [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_discover-nuxeo-platform-apis_index).
- Check out some [consecutive cURL calls to get familiar with the resource/command variations of the API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_using-curl_index)

## Available Client SDKs

<!--
// TODO
-->

We provide several client SDKs to make it even easier to use the API integrated with the Nuxeo Platform:

- [Java client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_java-client_index)
- [JavaScript client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_javascript-client_index)
- iOS client
- [PHP client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_php-automation-client_index) (partial implementation)
- [DART client](https://github.com/nelsonsilva/nuxeo-dart-client)
- [.NET Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_net-client_index)
