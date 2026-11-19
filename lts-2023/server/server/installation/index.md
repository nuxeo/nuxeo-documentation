---
"ft:title": "Installation"
"ft:originId": "nuxeo_nxdoc_2023_installation_index"
---
<!-- source: nxdoc\2023\installation\index.html -->

Nuxeo Platform LTS 2023 can be deployed with the **Nuxeo Docker image** (recommended) or using the **ZIP distribution**. It can be installed on all major operating system such as Windows (client or server), Linux distributions, macOS, etc.

- [Install Nuxeo with the Docker Image](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_docker-image_index)
- [Install Nuxeo with the ZIP distribution](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_tomcat-server-zip_index)

You can also deploy Nuxeo Platform in [Kubernetes](https://kubernetes.io/) (K8s) with the [Nuxeo Helm Chart](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_kubernetes-helm-chart_index).

You need to check the following items in order to install Nuxeo Platform LTS 2023:

- Get a Nuxeo Online Services account. If not, please check the [Nuxeo Download page](https://www.nuxeo.com/downloads/) and create a trial account.
- Make sure you have a valid Nuxeo Connect token to register your instance. Please check the [Token Management](https://docs.hyland.com/access?ft:originId=nuxeo_studio_token-management_index) documentation page.

!!! Tip
    These steps are not required if you **only** pull the default Nuxeo Docker image.


## Why using the Nuxeo Docker Image?

In terms of software, the only requirement to run the Nuxeo Docker image is [Docker](https://docs.docker.com/get-docker/) itself: Java, as well as all the external software, are integrated in the Docker image.

!!! Caution
    **PRIVATE IMAGE:** You should have access to our private [Docker registry](https://packages.nuxeo.com/#browse/search/docker=attributes.docker.imageName%3Dnuxeo%2Fnuxeo%20AND%20attributes.docker.imageTag%3D2021*%20AND%20repository_name%3Ddocker-private). If you are a Nuxeo client, please ask access to the Docker image through a support ticket. Once provided, follow [these instructions](https://docs.hyland.com/access?ft:originId=nuxeo_corg_maven-usage_index). If not, contact your Nuxeo Administrator or Nuxeo sales representative to get access to this image.


The [Nuxeo Platform](https://www.nuxeo.com/content-services-platform/) can be installed on many operating systems by running the Nuxeo [Docker image](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_docker-image_index).

Using a Docker image has several advantages:

- It is OS-independent, can be run in any container runtime.
- It provides an abstraction layer that eases installation and administration. For instance, the Docker image embeds most of the external software needed by the Nuxeo Platform.
- It's what we're using internally at Nuxeo, especially in [Nuxeo Cloud](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-cloud_index).
- Docker and the container ecosystem are widely maintained by the open source community.

## Hardware and Software Requirements

The following table lists the *current* requirements for running the Nuxeo Platform.

If you have requirements and/or constraints are not reflected below, **do not hesitate to contact the Nuxeo team** to evaluate the feasibility of running Nuxeo on any other environment.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Hardware Requirements</th>
<th>Minimum requirement to start a Nuxeo server: <ul><li>2 CPU</li> <li>2 GB RAM</li> <li>1 GB of disk space</li></ul></th>
<th>Note: a production-ready setup for the Nuxeo Platform may require several servers and different hardware sizing, depending on your SLA and planned usage. Contact Nuxeo for more information and for assistance with sizing your production architecture.</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Database</strong></td>
<td><ul><li>Recommended, validated by continuous integration: <ul><li>MongoDB 6.0.2</li> <li>PostgreSQL 13</li></ul></li> <li>Supported, not validated by continuous integration: <ul><li>MongoDB 4.0, 4.2, 4.4, 5.0, 7.0, 8.0 and 8.1</li> <li>PostgreSQL 11 and 12</li> <li>MariaDB 10.3</li> <li>MySQL 8.0</li> <li>Oracle 18c</li> <li>SQL Server 2017</li></ul></li></ul></td>
<td>Nuxeo Platform will likely work with greater versions of the aforementioned databases. Do not hesitate to inform Nuxeo support of your attempts with different versions. More information can be found on the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_database-configuration_index">Database Configuration</a> page.<br> Note that Nuxeo Server is shipped with an embedded H2 database, for quick evaluation purposes. One of the listed databases is required for a production set up or for a more thorough evaluation, like performance testing.</td>
</tr>
<tr>
<td><strong>Authentication and User Management</strong></td>
<td>The Nuxeo Platform provides its own user and group directories and authentication solutions. It is also compatible with multiple cloud and enterprise solutions: <ul><li>LDAP protocol (Open LDAP)</li> <li>Active Directory</li> <li>SAML Providers</li> <li>OpenId</li> <li>Kerberos</li> <li>CAS</li></ul></td>
<td>See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_authentication-and-user-management_index">Authentication and User Management section</a>.</td>
</tr>
<tr>
<td><strong>Client-Side Requirements</strong></td>
<td>The Nuxeo Platform comes with several applications for business users, which have their own requirements: <ul><li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui_index">Web UI</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index">Nuxeo Drive</a></li> <li><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-jsf-ui_index">JSF UI</a></li></ul></td>
<td></td>
</tr>
</tbody>
</table>
