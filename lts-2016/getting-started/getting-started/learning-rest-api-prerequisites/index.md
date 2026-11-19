---
"ft:title": "Learning REST API - Prerequisites"
"ft:originId": "nuxeo_nxdoc_810_learning-rest-api-prerequisites_index"
---
<!-- source: nxdoc\810\learning-rest-api-prerequisites\index.html -->

## Technical Prerequisites

### Mandatory Prerequisites

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Browser</strong></th>
<th>Google Chrome / Chromium browser with the <a href="https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop">Postman extension</a>, or Firefox web browser with the <a href="https://addons.mozilla.org/en-US/firefox/addon/rested/">RESTED extension</a><a href="https://addons.mozilla.org/en-us/firefox/addon/restclient/">https://addons.mozilla.org/en-us/firefox/addon/restclient/</a></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Nuxeo Studio project</strong></td>
<td>You need a Nuxeo Studio project. If you don&#x27;t have a Nuxeo Online Services account, you should sign up for a <a href="http://www.nuxeo.com/downloads/#online-trial">30-day free trial</a>.</td>
</tr>
<tr>
<td><strong>Node.js</strong></td>
<td>In this tutorial we will be using Nuxeo JS Client in <strong>node.js</strong>. Check the page <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_setting-up-your-javascript-environment_index">Setting up Your JavaScript Environment</a> for complete instructions on how to install both tools.</td>
</tr>
<tr>
<td><strong>Nuxeo JavaScript Client</strong></td>
<td>We will be using Nuxeo JavaScript Client to wrap our REST API calls. Nuxeo JS client is versatile enough to let you work in various contexts: in <strong>Node.js</strong>, in the browser by adding the library directly or through Bower, or in AngularJS applications. See above for instructions on how to install.</td>
</tr>
<tr>
<td><strong>cURL</strong></td>
<td>Available natively for Mac OS and Linux users, Windows users can <a href="https://curl.haxx.se/download.html#Win64">install it</a>. It may be useful to check your CORS configuration.</td>
</tr>
<tr>
<td><strong>Nuxeo DAM</strong></td>
<td>From Nuxeo Marketplace, install the <a href="https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-dam">Nuxeo DAM addon</a>. This will provide you with three extra multimedia Document Types to use and test throughout the tutorial: Picture, Audio and Video.</td>
</tr>
</tbody>
</table>

### Optional Prerequisites

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Nuxeo Showcase Content addon</strong></th>
<th>From Nuxeo Marketplace, install the <a href="https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-showcase-content">Nuxeo Showcase Content addon</a>. This will provide you with a stock of various documents to manipulate during the tutorial.</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Nuxeo Dev Tools browser extension</strong></td>
<td>Available for <a href="https://chrome.google.com/webstore/detail/nuxeo-dev-tools/kncphbjdicjganncpalklkllihdidcmh?hl=en">Chrome</a> and <a href="https://addons.mozilla.org/en-US/firefox/addon/nuxeo-dev-tools/">Firefox</a>, this handy little extension provides a number of <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-dev-tools-extension_index">useful shortcuts</a>. Be sure to set up a <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_cross-origin-resource-sharing-cors_index">CORS configuration</a> to fully benefit from its features.</td>
</tr>
</tbody>
</table>

## Required Knowledge

### Mandatory Knowledge

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Nuxeo Platform</strong></th>
<th>Understanding the <a href="https://university.hyland.com/catalog?query=nuxeo%20platform/understanding-document-concept">Nuxeo Platform&#x27;s document concept</a> is essential. Getting a grasp of the <a href="https://university.hyland.com/catalog?query=nuxeo%20platform">main Nuxeo Platform functionalities</a> is highly recommended.</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Nuxeo Studio</strong></td>
<td>Familiarity with the <a href="https://university.hyland.com/catalog?query=nuxeo%20studio">main Nuxeo Studio functionalities</a> is necessary, because you will call custom features created in Studio during this course.</td>
</tr>
<tr>
<td><strong>JavaScript</strong></td>
<td>JavaScript programming skills are required, as we will be using the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_javascript-client_index">Nuxeo JavaScript client</a> to practice.</td>
</tr>
</tbody>
</table>

### Optional Knowledge

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Java</strong></th>
<th>Java programming skills are needed if you want to cover the bonus section of this tutorial, extending the REST API.</th>
</tr>
</thead>
</table>

## Useful REST API Resources

Information about Nuxeo REST API can be found in various places. Here are some of the most relevant tools at your disposal:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>API Playground</strong></th>
<th>Available at <a href="http://nuxeo.github.io/api-playground/">nuxeo.github.io/api-playground</a>. It allows you to connect to a live Nuxeo Platform repository and try out the existing endpoints.</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>REST API Documentation</strong></td>
<td>Available at <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api_index">REST API</a> in our documentation center. It provides detailed technical documentation on the concepts, features and clients for Nuxeo REST API.</td>
</tr>
<tr>
<td><strong>Local Instance REST API Documentation</strong></td>
<td>Available in your Nuxeo Platform instance at <code>api/v1/doc</code>. Assuming a Nuxeo Platform instance is running on your machine, the URL would be <code>http://NUXEO_SERVER/nuxeo/api/v1/doc</code>. If you don&#x27;t have a local instance, you can try it at <a href="https://nightly.nuxeo.com/nuxeo/api/v1/doc">https://nightly.nuxeo.com/nuxeo/api/v1/doc</a>. The default login / password is <strong>Administrator</strong> / <strong>Administrator</strong>. It provides an automatically generated documentation with the available endpoints and what they expect. Use it to get an idea of what you need to send in a request body.</td>
</tr>
<tr>
<td><strong>JS Client Documentation</strong></td>
<td>Available at <a href="http://nuxeo.github.io/nuxeo-js-client/">nuxeo.github.io/nuxeo-js-client/</a>. It provides explanations about the available objects and methods in Nuxeo JS client, which we will use during this tutorial.</td>
</tr>
<tr>
<td><strong>REST API Video Course</strong></td>
<td>Available at Hyland University <a href="https://university.hyland.com/courses/e4138">REST API course</a>. Sign up for a free account in order to access the videos. It can help get you started quickly with Nuxeo REST API&#x27;s main concepts, and gives the relevant links to go further.</td>
</tr>
</tbody>
</table>

[https://doc.nuxeo.com/nxdoc/810/learning-rest-api/](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_learning-rest-api_index)

[&#8594;](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_rest-api-principles_index)
