---
"ft:title": "Reverse Proxy"
"ft:originId": "nuxeo_nxdoc_2023_reverse-proxy-architecture_index"
---
<!-- source: nxdoc\2023\reverse-proxy-architecture\index.html -->

## Concept

A reverse proxy is used to avoid users from accessing the Nuxeo server directly. One simple rule you have to follow is that on a production setup, your Nuxeo server should *never* be exposed directly. Setting up a reverse proxy brings many benefits to performance and security aspects:

- HTTPS/SSL encryption
- HTTP caching
- URL rewriting

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/reverse-proxy-architecture/reverse.png" alt="image" width="500"> -->

Additionally, when some clients use a WAN to access the server, the reverse proxy can be used to protect the server against slow connections that may use server-side resources for a long time. You may refer to the [reverse proxy configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_http-and-https-reverse-proxy-configuration_index) for more details.

## Recommendation

A reverse proxy **to protect each Nuxeo server node** (usually Apache or Nginx).

**Going further**

- [HTTP and HTTPS Reverse-Proxy Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_http-and-https-reverse-proxy-configuration_index)
