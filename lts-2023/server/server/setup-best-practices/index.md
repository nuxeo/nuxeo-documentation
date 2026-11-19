---
"ft:title": "Setup Best Practices"
"ft:originId": "nuxeo_nxdoc_2023_setup-best-practices_index"
---
<!-- source: nxdoc\2023\setup-best-practices\index.html -->

Nuxeo applications come as ready-to-use applications, that you can quickly install and evaluate. However, if you plan to go in production, here are some changes of configuration that we recommend to do.

## Global Recommendation

Nuxeo is designed by and for customization and extensibility: it is never required to edit a Nuxeo file, thus it should never be done. Following that principle will greatly ease the maintenance.

You must never edit the content of the server but use [the configuration properties](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuration-parameters-index-nuxeoconf_index), [the configuration templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuration-templates_index) and the [contributions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index).

## Mounting Data, Log and Temporary Directories as Volumes

!!! Tip
    The following recommendations are for the Nuxeo Docker image. If you are using the Tomcat server ZIP, please read the related section.


Any data written by Nuxeo should be stored outside the container run from the Nuxeo Docker image. This ensures that the data is persisted and independent from the container that could be killed and removed at any time. It also eases backups and upgrades.

Thus, the following directories should be mounted as external volumes in the container run from the Nuxeo Docker image:

```
/var/lib/nuxeo
/var/log/nuxeo
/tmp
```

For instance:

```
docker run --name nuxeo \
  -p 8080:8080 \
  -v /path/to/nuxeo/data:/var/lib/nuxeo \
  -v /path/to/nuxeo/log:/var/log/nuxeo \
  -v /path/to/tmp:/tmp \
  docker-private.packages.nuxeo.com/nuxeo/nuxeo:2021
```

## Add Configuration Properties

To add or update some configuration properties for the Nuxeo Platform, please read the related section about [nuxeo.conf](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuration-parameters-index-nuxeoconf_index).

## Changing the Default Embedded Database

The Nuxeo Platform provides a default embedded database for testing and evaluation purpose, called H2. However, it is not adapted for a production environment (see the [H2 limitations page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_h2-limitations_index)).

Before going live, you should configure one of the production-safe database supported by the Nuxeo Platform. See the [Database](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_database-configuration_index) section of this documentation.

## Java Virtual Machine Settings

Since Java 10, the JVM has better support for container environments. It offers some new options to control the JVM heap size: `InitialRAMPercentage` and `MaxRAMPercentage.` They are respectively equivalent to the `Xms` and `Xmx` options, using a percentage of the Control Group memory limit (`cgroup`), the memory available for the Java process. The default values are:

```
InitialRAMPercentage = 3
MaxRAMPercentage = 25
```

The historical requirements for Nuxeo are `-Xms512m -Xmx1024m`.

Let's see how we satisfy this minimum `Xmx` requirement using the new options.

### Development Settings

By default, in `nuxeo.conf`, we define the following settings:

```
JAVA_OPTS=-XX:InitialRAMPercentage=3 -XX:MaxRAMPercentage=25
```

By setting the minimum and maximum heap size to respectively 3% and 25% of the available memory, we get the following equivalent of the `Xms` and `Xmx` options:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Available memory</th>
<th>Xms</th>
<th>Xmx</th>
</tr>
</thead>
<tbody>
<tr>
<td>4 GB</td>
<td>128 MB</td>
<td>1 GB</td>
</tr>
<tr>
<td>8 GB</td>
<td>256 MB</td>
<td>2 GB</td>
</tr>
<tr>
<td>16 GB</td>
<td>512 MB</td>
<td>4 GB</td>
</tr>
<tr>
<td>32 GB</td>
<td>1 GB</td>
<td>8 GB</td>
</tr>
</tbody>
</table>

Therefore, a server or container with 4 GB of memory satisfies the 1 GB minimum heap size.

### Production Settings

In production, it is recommended to have the minimum heap size equal to the maximum heap size. This way, the JVM doesn't have to expand the heap size at runtime, which is more efficient and prevents possible out of memory errors.

#### Container Environment

When running in a Linux container, the JVM will automatically detect the `cgroup` memory limit with the `UseContainerSupport` option, enabled by default.

By default, the Nuxeo Docker image overrides the `JAVA_OPTS` property in `nuxeo.conf` to set the heap size to a fixed size, equal to 50% of the `cgroup` memory limit. This is achieved by using the same percentage for `InitialRAM` as for `MaxRAM`, resulting in equal `Xms` and `Xmx`.

```
JAVA_OPTS=-XX:InitialRAMPercentage=50 -XX:MaxRAMPercentage=50
```

You can override or add some JVM setting by passing the `JAVA_OPTS` environment variable to the Nuxeo Docker image.

For instance, to make the Nuxeo Launcher display the JVM settings in the console, run:

```
docker run --name nuxeo \
  -p 8080:8080 \
  -e JAVA_OPTS=-XshowSettings:vm \
  docker-private.packages.nuxeo.com/nuxeo/nuxeo:2021
```

#### Non Container Environment

You can either:

- Use the same settings as for a container environment.
- Choose the exact heap size with, at the very least:

```
JAVA_OPTS=-Xms1g -Xmx1g
```

## Tomcat Server ZIP

### Moving Configuration, data and log Directories Outside Nuxeo

The configuration of your application is saved in the `nuxeo.conf` configuration file, whatever the means you use to configure your application (manual edit or Admin tab). It is better, although not mandatory, to store your customized configuration outside the Nuxeo Platform. This way, you will be able to easily upgrade the Nuxeo Platform, keeping your configuration safely apart of Nuxeo directory.

**To move the configuration file outside the Nuxeo directory:**

1. Move the `nuxeo.conf` file from its default location.
2. After you moved `nuxeo.conf`, you need to define its location as an environment variable.

By default, `data` and `log` directories are stored inside the Nuxeo tree. To ease backup and upgrades, it is highly recommended to move them outside the Nuxeo tree.

**To move the data and log directories:**

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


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
<td>Data directory<br> <code>nuxeo.data.dir</code></td>
<td>Data directory (absolute or relative to NUXEO_HOME). It involves all data not being stored in the database.<br> Linux recommended path: <code>/var/lib/nuxeo/...</code></td>
</tr>
<tr>
<td>Log directory<br> <code>nuxeo.log.dir</code></td>
<td>Log directory (absolute or relative to NUXEO_HOME).<br> Linux recommended path: <code>/var/log/nuxeo/...</code></td>
</tr>
</tbody>
</table>

### Defining Environment Variables

When the server starts, it guesses where the Nuxeo home directory and the Nuxeo configuration file (`nuxeo.conf`) are located. If it doesn't find it or if you want to force it to use a specific home directory and/or a specific configuration file, you can define their location as environment variables.

#### NUXEO_HOME

Here is how Nuxeo home is guessed when the server starts: If `NUXEO_HOME` is not set, then we use the parent of the directory `nuxeoctl` is launched from.

Setting the Nuxeo home directory as an environment variable is recommended in the following cases:

- if you installed several Nuxeo applications on the same machine (for evaluation or production purpose),
- if you want to use other scripts than the `$NUXEO_HOME/bin/nuxeoctl` script (such as a service in `/ect/init.d`).

You must then set `NUXEO_HOME=/path/to/nuxeo` in the system environment variables:

- Windows users must write `"set NUXEO_HOME=..."` or use the control panel interface to define user environment parameters (like it's done for `%PATH%`).
- Linux and macOS X users will write `"export NUXEO_HOME=...`." in `~/.bashrc` or `~/.profile`.

#### NUXEO_CONF

You need to set the location of the `nuxeo.conf` file as an environment variable if you moved your configuration outside of the Nuxeo directory.

Moving the data and configuration outside the Nuxeo directory is recommended in a production environment because it makes upgrades easier and more secured: Your data and configuration won't risk to be overridden or lost. You must then set `NUXEO_CONF=/path/to/nuxeo.conf` in the system environment variables.

##### Windows Specific Case

Under Windows, the location of the `nuxeo.conf` is defined by that order of priority (i.e. first one of those found is used):

- Registry key `HKEY_LOCAL_MACHINE\SOFTWARE\%PRODNAME%\ConfigFile` with `%PRODNAME%` equals to "Nuxeo" (or in older versions, "Nuxeo CAP", "Nuxeo DM", "Nuxeo DAM", ...),
- Environment variable `NUXEO_CONF`,
- `"nuxeo.conf"` file in the working directory,
- `"nuxeo.conf"` file on the Desktop,
- `"nuxeo.conf"` file in the same location as `nuxeoctl.bat`.

**Related content**

- [Admin Tab Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_admin-tab-overview_index)
- [Configuration Parameters Index (nuxeo.conf)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuration-parameters-index-nuxeoconf_index)
