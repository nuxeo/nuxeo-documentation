---
"ft:title": "Setup Best Practices"
"ft:originId": "nuxeo_nxdoc_910_setup-best-practices_index"
---
<!-- source: nxdoc\910\setup-best-practices\index.html -->

Nuxeo applications come as ready-to-use applications, that you can quickly install and evaluate. However, if you plan to go in production, have several Nuxeo applications on the same machine or do some performance tests, here are some changes of configuration that we recommend to do, especially for advanced testing or before going into production.

The steps given below are given using the [Admin tab](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_admin-tab-overview_index). They can of course also be done by [editing the `nuxeo.conf` file manually](https://doc.nuxeo.com/nxdoc/910/configuration-parameters-index-nuxeoconf/).

## Global Recommendation

Nuxeo is designed by and for customization and extensibility: it is never required to edit a Nuxeo file, thus it should never be done. Following that principle will greatly ease the maintenance.

You must never edit the content of the server but use [the configuration properties](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_configuration-parameters-index-nuxeoconf_index), [the configuration templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_configuration-templates_index) and the [contributions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-contribute-to-an-extension_index).

## Moving Configuration, data and log Directories Outside Nuxeo

The configuration of your application is saved in the `nuxeo.conf` configuration file, whatever the [means you use to configure your application](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_configuration-wizard_index) (manual edit, Startup Wizard or Admin tab). It is better, although not mandatory, to store your customized configuration outside the Nuxeo Platform. This way, you will be able to easily upgrade the Nuxeo Platform, keeping your configuration safely apart of Nuxeo directory.

**To move the configuration file outside the Nuxeo directory:**

1. Move the `nuxeo.conf` file from its default location.
2. After you moved `nuxeo.conf`, you need to define its location as an environment variable.

By default, `data` and `log` directories are stored inside the Nuxeo tree. To ease backup and upgrades, it is highly recommended to move them outside the Nuxeo tree.

**To move the data and log directories:**

!!! Note
    This requires to have the JSF UI addon installed on your server.


1. In the Admin tab **System Information** > **Setup** tab, type the path to the location where you want the directories to be stored (see the table below).
2. Click on **Save**.
3. Restart your server. The `data` and `log` directories are created at the location you typed.

**Data and log directories configuration**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field / Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Data directory <code>nuxeo.data.dir</code></td>
<td>Data directory (absolute or relative to NUXEO_HOME). It involves all data not being stored in the database. Linux recommended path: <code>/var/lib/nuxeo/...</code></td>
</tr>
<tr>
<td>Log directory <code>nuxeo.log.dir</code></td>
<td>Log directory (absolute or relative to NUXEO_HOME). Linux recommended path: <code>/var/log/nuxeo/...</code></td>
</tr>
</tbody>
</table>

## Defining Environment Variables

When the server starts, it guesses where the Nuxeo home directory and the Nuxeo configuration file (`nuxeo.conf`) are located. If it doesn't find it or if you want to force it to use a specific home directory and/or a specific configuration file, you can define their location as environment variables.

### NUXEO_HOME

Here is how Nuxeo home is guessed when the server starts: If `NUXEO_HOME` is not set, then we use the parent of the directory `nuxeoctl` is launched from.

Setting the Nuxeo home directory as an environment variable is recommended in the following cases:

- if you installed several Nuxeo applications on the same machine (for evaluation or production purpose),
- if you want to use other scripts than the `$NUXEO_HOME/bin/nuxeoctl` script (such as a service in `/ect/init.d`).

You must then set `NUXEO_HOME=/path/to/nuxeo/` in the system environment variables:

- Windows users must write `"set NUXEO_HOME=..."` or use the control panel interface to define user environment parameters (like it's done for `%PATH%`).
- Linux and Mac OS X users will write `"export NUXEO_HOME=...`." in `~/.bashrc` or `~/.profile`.

### NUXEO_CONF

You need to set the location of the `nuxeo.conf` file as an environment variable if you moved your configuration outside of the Nuxeo directory.

Moving the data and configuration outside the Nuxeo directory is recommended in a production environment because it makes upgrades easier and more secured: Your data and configuration won't risk to be overridden or lost. You must then set `NUXEO_CONF=/path/to/nuxeo.conf` in the system environment variables.

#### Windows Specific Case

Under Windows, the location of the `nuxeo.conf` is defined by that order of priority (i.e. first one of those found is used):

- Registry key `HKEY_LOCAL_MACHINE\SOFTWARE\%PRODNAME%\ConfigFile` with `%PRODNAME%` equals to "Nuxeo" (or in older versions, "Nuxeo CAP", "Nuxeo DM", "Nuxeo DAM", ...),
- Environment variable `NUXEO_CONF`,
- `"nuxeo.conf"` file in the working directory,
- `"nuxeo.conf"` file on the Desktop,
- `"nuxeo.conf"` file in the same location as `nuxeoctl.bat`.

## Changing the Default Embedded Database

The Nuxeo Platform provides a default embedded database for testing and evaluation purpose, called Derby. However, it is not adapted for a production environment (see the [H2 limitations page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_h2-limitations_index)).

Before going live, you should configure one of the production-safe database supported by the Nuxeo Platform. See the [Database](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_database-configuration_index) section of this documentation.

**Related content**

- [Admin Tab Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_admin-tab-overview_index)
- [Configuration Parameters Index (nuxeo.conf)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_configuration-parameters-index-nuxeoconf_index)
