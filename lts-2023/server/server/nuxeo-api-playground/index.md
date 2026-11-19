---
"ft:title": "Nuxeo API Playground"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-api-playground_index"
---
<!-- source: nxdoc\2023\nuxeo-api-playground\index.html -->

Nuxeo offers an [API Playground](http://nuxeo.github.io/api-playground/), an interactive way to discover the Nuxeo Platform REST API. This module runs fully client-side in JavaScript. You can use it on any server as long as you deploy a CORS configuration on it.

## Functional Overview

Nuxeo API Playground can be used [online](http://nuxeo.github.io/api-playground/) or locally at `http://NUXEO_SERVER/nuxeo/playground` after you install the Nuxeo Package on your server (see the Installation and Configuration section).

Note that the online version of API Playground connects to our `https://demo.nuxeo.com` instance by default, but you can use it with your own Nuxeo server.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_server_login_box.png" alt="image" width="500"> -->

### Repository

Playing with the API will modify the content of the repository. The **Repository** section of the playground will let you verify the impact of your API call attempts.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_repository_section.png" alt="image" width="300"> -->

The content is represented in a tree structure which allows you to navigate the repository. Unfold the tree and click on a document. Its content is retrieved through REST API with JSON responses and headers displayed in the right panel.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_repository_document.png" alt="image" width="500"> -->

The left side panel allows you to explore the [REST API endpoints](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api-endpoints_index) available for the selected document. The tabs allow you to switch between HTTP methods (**GET**, **PUT**, **POST** and **DELETE**) enabling you to read, update, create and delete documents.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_repository_PUT_tab.png" alt="image" width="300"> -->

The default **GET** tab allows you to invoke [adapters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api-web-adapters_index) on the current document as well as toggle [content enrichers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-enrichers_index). By default the `thumbnail` and `breadcrumb` enrichers are selected since they are used to build the header where this information is shown. Selecting an adapter displays a form where you can enter the parameters, if any.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_repository_GET_tab.png" alt="image" width="400"> -->

### Data Structure

We use the API to create/read/update documents. But to do so, you need to know which properties are expected for your document. The **Data Structures** section helps you understand this by listing all the document types, facets and schemas that have been configured on your Nuxeo Platform repository.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_data_structures_section..png" alt="image" width="300"> -->

For example, to get information about the `userWorkspaceRoot` document:

1. In **Types**, click on the `userWorkspaceRoot` document type.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_document_type_properties.png" alt="image" width="300"> -->

    The schemas and facets of the document are displayed.

2. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_sitemap_icon.png) -->. The complete inheritance structure of `userWorkspaceRoot` is displayed.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_inheritance_structure.png" alt="image" width="500"> -->

3. Click on one of the schema names, like **dublincore** for instance, to see its structure.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_schema_structure.png" alt="image" width="500"> -->


### Resources Endpoints

In this section you can perform calls to all the [Resources Endpoints](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api-endpoints_index).

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_resources_endpoints_section.png" alt="image" width="300"> -->

Depending on the endpoint, you can do **GET**, **PUT**, **POST** or **DELETE** calls to read, update, create and delete documents.

1. Click on the resource endpoint you want to work with and then on the call you want to make.
2. Fill in the Parameters form.

    **Tips:**

    - For [Document Resources](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_document-resources-endpoints_index), you can select the document in the repository tree by clicking on the icon <!-- ![image](https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_browse_icon.png) -->, without having to type in its exact ID.
    - For all the resources, when you perform a PUT request (usually to update the resource), you can click on the **Fetch Document** button to automatically fill in the body parameter of your request with the document JSON definition. Then you just need to modify the property you want to update.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_fetch_document_PUT.png" alt="image" width="300"> -->

    - When you perform a POST call and need an example of the expected JSON object, click on the value displayed in the **Type** column. The documentation of the corresponding JSON structure opens up.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_fetch_document_POST.png" alt="image" width="500"> -->

3. Optionally click on the icon <!-- ![image](https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_settings_icon.png) --> to update the [request headers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_special-http-headers_index) before running the call.
4. Click on the **Run** button. You get three tabs:

    - The **Response** content, most of the time a JSON string, but sometimes the returned error, or a byte stream if the answer was a binary.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_response_tab.png" alt="image" width="500"> -->

    - The **headers** both of the request and the response:

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_headers_tab.png" alt="image" width="500"> -->

    - **The CURL syntax of the request** This tab is key as it allows you to reproduce the same call in your own environment/shell to ensure you're not missing anything to build a successful request.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_curl_requests_tab.png" alt="image" width="500"> -->


### Command Endpoint

The command endpoint section lists all the available [operations and chain of operations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_automation_index) available on the server. You can then run an operation by filling in the expected input (nothing, documents or binaries) and then get the output.

1. Click on the operation category and then on the operation you want to run.
2. Fill in the operation parameters form. See [Operation Parameters documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-automation-concepts_index) or the [list of Operations on Nuxeo Explorer](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/listOperations) for more information on the parameters.

    **Tip:** For document input, click on the icon <!-- ![image](https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_browse_icon.png) --> to browse the repository tree and select your document instead of typing the whole document path.

3. Optionally click on the icon <!-- ![image](https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_settings_icon.png) --> to update the [request headers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_special-http-headers_index) before running the call.
4. Click on the **Run** button. You get three tabs:

### Batch Upload

The [Batch Upload Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_batch-upload-endpoint_index) provides a way of uploading one or more files and then referencing that set of files from the API (**PUT** and **POST** calls, operation parameters, etc.). This approach is favored over regular HTTP MultiPart encoding uploads in the following cases:

- When you have several files to upload
- When your client does not natively support MultiPart encoding
- When you want to upload files as soon as possible and then run the operation when everything has been uploaded on the server

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_batch_upload.png" alt="image" width="500"> -->

#### Pre-Requisites

Because the Nuxeo API Playground currently uses the old API, you need to do some configuration to enable it. See the section Enabling Batch Upload.

#### Creating a Batch Upload

1. Select one or more files to upload.
2. Click the **Upload** button. Once your files are uploaded the batch will be displayed in the list of batches. You can create any number of batches before referencing them in your requests.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_batch_upload_batch_uploaded.png" alt="image" width="500"> -->

#### Using a Batch Upload

1. Click on the **Reference a Batch** button which is displayed for any JSON document parameter.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_batch_upload_batch_selection.png" alt="image" width="500"> -->

    A dialog containing the required `file:content` value is displayed.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_batch_upload_JSON_definition.png" alt="image" width="500"> -->

2. Copy the relevant part of the JSON definition in the form.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-api-playground/playground_batch_upload_JSON_pasted.png" alt="image" width="500"> -->

3. Click on the **Run** button.

## Installation and Configuration

### Installing Nuxeo Playground

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

After you've installed the Nuxeo Package, go to `http://NUXEO_SERVER/nuxeo/playground` to use the API Playground. It suggests that you log in to the public website `demo.nuxeo.com` by default. Make sure you change the URL to use your server's (`http://NUXEO_SERVER/nuxeo/` by default).

### Enabling Batch Upload

Batch Upload on the API Playground currently uses the old API which is deprecated but kept for backward compatibility. It also relies on client-side generated batch IDs which must be enabled so that the upload from the API Playground UI works.

To enable Batch upload set the runtime configuration property `allowClientGeneratedBatchId` to "true", [using an XML extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index).

nxserver/config/batch-upload-config.xml

```
<component name="org.nuxeo.ecm.automation.server.BatchManager.configuration.test">
  <extension target="org.nuxeo.runtime.ConfigurationService" point="configuration">
    <property name="allowClientGeneratedBatchId">true</property>
  </extension>
</component>
```

### Setting up a CORS Configuration

If your Nuxeo server and the API Playground are not in the same domain, you need to set up a CORS configuration. We provide a [sample configuration](https://docs.hyland.com/access?ft:originId=nuxeo_assets_nxdoc_2023_nuxeo-api-playground_cors-config) file that works as long as you put it in the `NUXEO_HOME/nxserver/config` folder. Read the [CORS documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_cross-origin-resource-sharing-cors_index) for more details.

**Related Documentation**

- [Special HTTP Headers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_special-http-headers_index)
- [Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_automation_index)
- [Document Resources Endpoints](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_document-resources-endpoints_index)
- [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api_index)
