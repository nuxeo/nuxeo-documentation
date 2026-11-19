---
"ft:title": "Microsoft Azure Online Storage"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2021"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_2021_microsoft-azure-online-storage_index"
---
<!-- source: nxdoc\2021\microsoft-azure-online-storage\index.html -->

The [Microsoft Azure Online Storage](https://connect.nuxeo.com/nuxeo/site/marketplace/package/microsoft-azure-online-storage) addon is a Nuxeo Binary Manager that stores binaries in an Azure Storage container.

## Prerequisites

- You should be familiar with [Azure](https://azure.microsoft.com/en-us/) and their Management Portal.
- You have to create a dedicated Azure blob Container.
- You must be in possession of your Storage access keys.

## Configuration

Be sure to protect your access keys using the [Configuration Data Encryption](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_sensitive-configuration-data-encryption_index).

Configuration properties you have to set in your [`nuxeo.conf` file](https://doc.nuxeo.com/nxdoc/2021/configuration-parameters-index-nuxeoconf/).

## Enabling Azure Blob Provider

Set up the default BinaryManager that stores all your blobs in Azure:

`nuxeo.core.binarymanager=org.nuxeo.ecm.blob.azure.AzureBlobProvider`

### Enabling CDN Azure Blob Provider

If you want to use Azure CDN as a front instead of Azure Storage:

1. Read the [Microsoft Azure documentation](https://azure.microsoft.com/en-us/documentation/articles/cdn-overview/) page and create a CDN bound to your container.
2. Define the Azure CDN URL with the following `nuxeo.conf` property: `nuxeo.storage.azure.cdn.host=azure_cdn_url`

### Mandatory Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter</th>
<th>Default Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nuxeo.storage.azure.container</code></td>
<td></td>
<td>The name of the Azure container</td>
</tr>
<tr>
<td><code>nuxeo.storage.azure.account.name</code></td>
<td></td>
<td>Your Azure storage account name</td>
</tr>
<tr>
<td><code>nuxeo.storage.azure.account.key</code></td>
<td></td>
<td>Your Azure storage access key. Do not forget to use <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_sensitive-configuration-data-encryption_index">data encryption</a></td>
</tr>
</tbody>
</table>

### Optional Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter</th>
<th>Default value (&quot;|&quot; separates possible values)</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nuxeo.storage.azure.endpointProtocol</code></td>
<td>HTTPS</td>
<td>The URL protocol</td>
</tr>
<tr>
<td><code>nuxeo.storage.azure.cachesize</code></td>
<td>100MB</td>
<td>The size of the local cache</td>
</tr>
<tr>
<td><code>nuxeo.storage.azure.directdownload</code></td>
<td>false</td>
<td>Enables direct download from Azure servers</td>
</tr>
<tr>
<td><code>nuxeo.storage.azure.cdn.host</code></td>
<td></td>
<td>Your Azure CDN host where your blobs are available.<br> <strong>Note:</strong> Only if you enable direct download and use the Azure CDN.</td>
</tr>
</tbody>
</table>

## Limitations

### Maximum File Upload Size

- Standard, 2 GB
- V1 Medium WAF gateways, 100 MB
- V1 Large WAF gateways, 500 MB
- V2 WAF, 750 MB

**Related Documentation**

- [File Storage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_file-storage_index)
- [Amazon S3 Online Storage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_amazon-s3-online-storage_index)
