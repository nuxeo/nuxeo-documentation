---
"ft:title": "Nuxeo Office Online Integration"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2025"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_nuxeo-office-online-integration_index"
---
<!-- source: nxdoc\nuxeo-office-online-integration\index.html -->

The Nuxeo Office Online Integration addon adds the ability to view/edit Microsoft Office documents through Office Online.

The Office Online integration is done thanks to the Web Application Open Platform Interface (WOPI) protocol provided by Microsoft. The WOPI protocol enables Office Online to access and change files that are stored in a Nuxeo server.

You can find more information on the WOPI protocol for the Office Online integration [here](https://docs.microsoft.com/en-us/microsoft-365/cloud-storage-partner-program/online/).

Two deployment options are officially supported by Hyland:

- The Microsoft-hosted **Office Online** cloud service.
- An **Office Online Server (OOS)** deployed **on-premises** within your own infrastructure. See Office Online Server On-Premises for the specific configuration.

## Functional Overview

### Office Online Check-In

When an office document (Excel, Word or PowerPoint files) is stored in Nuxeo Platform, whether it’s an attachment or the main file, this addon displays a new action slot enabling a check-in into the Office Online web interface to preview and edit the document:

<img src="images/589b97ec-7f95-495b-a6dc-5c0d57b17f78.png" alt="office-online-checkin.png" width="650">

### Office Online Authentication

When a user is authenticated to Nuxeo, checking in a new office document for the first time will trigger an authentication attempt to Office Online services in a new window. <br> A work or school account is required:

<img src="images/4e7749bf-1c78-4a0d-a5e4-71b9463527a2.png" alt="office-online-authentication.png" width="450">

Once authenticated, the user can choose to keep authenticated to his Microsoft account for future usage.

<img src="images/8bcabfa6-c6ca-47de-b275-e465de680c93.png" alt="office-online-sign-in.png" width="250">

### Office Online Documents Preview

The preview is available for user who only has read access, or only requires to preview the document, with the Office online web user interface.

### Office Online Documents Edition

Once in edition mode, every modification done on the Office document will be saved to Nuxeo Platform:

1. Initial State:

    <img src="images/c65cd4ef-351d-4b43-b775-332fa2f2dfbd.png" alt="office-online-initial-state.png" width="650">

2. Edition (Office 365 Application Check-in):

    <img src="images/38bfb820-74c5-46f8-b36f-25b5a73fb0f2.png" alt="office-online-edition-mode.png" width="650">

    !!! Note
        The mention “Saved to Nuxeo” is automatic (auto-saving feature of Office Online), however modifications are propagated in the server with a delay, see the “Office online limitations” section.


3. The document is updated on Nuxeo Platform side for all users, as well as its preview:

    <img src="images/811c7981-5178-4d9a-89f1-6355a7d2cd39.png" alt="office-online-preview-updated.png" width="650">


<!--
TODO
### Office Online Documents Versions Increment
![office-online-tracked-version.png](/nx_assets/a4572e58-6fa2-4a5e-9cd6-235250303a31.png ?w=650)

### Co-Authoring
-->

## Requirements

### WOPI Domain Allow List

Office Online only makes requests to trusted partner domains, so the domain of your Nuxeo server needs to be added to the [WOPI domain allow list](https://docs.microsoft.com/en-us/microsoft-365/cloud-storage-partner-program/online/build-test-ship/settings#wopi-domain-allow-list).

Nuxeo has currently registered `*.nuxeocloud.com` as an allowed domain.

!!! Note
    This applies to the Microsoft-hosted **Office Online** cloud service only. An on-premises Office Online Server manages this trust itself.


### HTTPS

As stated [here](https://docs.microsoft.com/en-us/microsoft-365/cloud-storage-partner-program/online/build-test-ship/environments#production-environment), the WOPI host, here the Nuxeo server, must use HTTPS.

## Configuration

### JWT Authentication

The Office Online integration relies on the JWT authentication. You need to enable it by setting the `nuxeo.jwt.secret` parameter in your `nuxeo.conf`. See [Configuration Parameters Index (nuxeo.conf)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuration-parameters-index-nuxeoconf_index) for more information.

### Office Online Discovery

To allow the integration between Nuxeo and Office Online, Nuxeo needs to discover the Office Online client. To do that, you need to set the `nuxeo.wopi.discoveryURL` parameter in your `nuxeo.conf` to the Office Online Production discovery URL `https://onenote.officeapps.live.com/hosting/discovery`. See [WOPI discovery URLs](https://docs.microsoft.com/en-us/microsoft-365/cloud-storage-partner-program/online/build-test-ship/environments#wopi-discovery-urls) for more information.

If you target a WOPI client other than the Office Online cloud service, just set its discovery URL instead of the Office Online one. This is notably the case for an on-premises Office Online Server.

### Base URL for Office Online Calls

By default, Office Online will call your Nuxeo server based on the default base URL of your Nuxeo server. You can change it by setting the `nuxeo.wopi.baseURL` parameter in your `nuxeo.conf`.

For instance, if your Nuxeo server public domain is `bar.com` which is not in the WOPI domain allow list, but you also have another technical domain pointing to your Nuxeo server `tech.com` which is in the WOPI domain allow list, you can tell Office Online to use that one for its calls by setting the `nuxeo.wopi.baseURL` parameter to the allowed domain:

```
nuxeo.wopi.baseURL=https://tech.com/nuxeo
```

### Office Online Server On-Premises

Hyland officially supports and maintains the integration of an **Office Online Server (OOS)** deployed **on-premises** within your own infrastructure. An on-premises server exposes the same WOPI protocol as the cloud service, so the only difference is the discovery URL Nuxeo points to:

1. Meet the general Requirements — notably HTTPS. The WOPI domain allow list does not apply; trust is managed on the Office Online Server side.
2. Enable JWT Authentication.
3. Set the `nuxeo.wopi.discoveryURL` parameter in your `nuxeo.conf` to your server's discovery endpoint, that is, its host followed by `/hosting/discovery`:

         nuxeo.wopi.discoveryURL=https://your-office-online-server.example.com/hosting/discovery

4. If needed, set the Base URL for Office Online Calls.

!!! Note
    Your Office Online Server must in turn be configured to trust the Nuxeo host. Refer to the [Microsoft Office Online Server documentation](https://learn.microsoft.com/en-us/officeonlineserver/office-online-server) for its installation and administration.


### Office Online Related Limitations

Editions and co-authoring have inherent auto-save frequencies and priorities. The rules are detailed between Word, Excel and PowerPoint:

| Application | Auto-save frequency | PutFile access token |

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Application</th>
<th>Auto-save frequency</th>
<th>PutFile access token used</th>
<th>Permissions check frequency</th>
</tr>
</thead>
<tbody>
<tr>
<td>Word</td>
<td>Every 30 seconds if the document is updated.</td>
<td>The access token of the user who made the most recent change to the document.</td>
<td>At least every 5 minutes.</td>
</tr>
<tr>
<td>Excel</td>
<td>Every 2 minutes.</td>
<td>The access token of the user who joined the editing session most recently.</td>
<td>At least every 15 minutes.</td>
</tr>
<tr>
<td>PowerPoint</td>
<td>Every 60 seconds if the document is updated.</td>
<td>The access token of the user who made the most recent change to the document.</td>
<td>At least every 5 minutes.</td>
</tr>
</tbody>
</table>

Please refer to the [WOPI documentation](https://docs.microsoft.com/en-us/microsoft-365/cloud-storage-partner-program/online/scenarios/coauth) for more information.
