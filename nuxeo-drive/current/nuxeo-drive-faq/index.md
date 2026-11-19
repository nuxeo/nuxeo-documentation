---
"ft:title": "FAQ"
"ft:originId": "nuxeo_client-apps_nuxeo-drive-faq_index"
---
<!-- source: client-apps\nuxeo-drive-faq\index.html -->

This page non exhaustively lists frequently asked questions about Nuxeo Drive

## What are the required Nuxeo versions/hotfixes when using a Drive client version?

In order to be fully compatible with Nuxeo Drive, the minimum required version of the `nuxeo-drive` server addon is:

- **LTS 2025**: no specific version
- **LTS 2023**: no specific version

And the minimum required installed Hotfix (HF) is:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Client</th>
<th>LTS 2025</th>
<th>LTS 2023</th>
</tr>
</thead>
<tbody>
<tr>
<td>6.x</td>
<td>n/a</td>
<td>n/a</td>
</tr>
<tr>
<td>5.x</td>
<td>n/a</td>
<td>n/a</td>
</tr>
<tr>
<td>4.x</td>
<td>n/a</td>
<td>n/a</td>
</tr>
</tbody>
</table>

## What are the supported OS?

Nuxeo Drive is guaranteed to run on ([history changes](https://github.com/nuxeo/nuxeo-drive/blob/master/docs/support.md#client)):

- GNU/Linux, 64 bits
- macOS >= 15, 64 bits and ARM64
- Windows 11, 64 bits
- Windows Server 2022, 64 bits

### macOS ARM64 Support

Nuxeo Drive 5.0 and newer will run on macOS ARM64 as soon as the 11.2.2 or newer OS update will be installed.

<!--
### Obsolete Windows version

For out-of-date Windows versions, Nuxeo Drive may not start on it.
You may need to install KB3063858.

You can install it with [chocolatey](https://chocolatey.org/packages/KB3063858):

```sh
choco install kb3063858
```

#### Windows 8 32 bits

- Download link: [Windows8-RT-KB3063858-x86.msu](https://download.microsoft.com/download/E/9/B/E9B2ACE6-4291-400E-86D0-B6E708B58843/Windows8-RT-KB3063858-x86.msu)
- Checksum (SHA256): `4643AEF02CCC6EB7BFA95DA515EC43520D7A4D7AB1CC745B006E2CA231B0438F`

#### Windows 8

- Download link: [Windows8-RT-KB3063858-x64.msu](https://download.microsoft.com/download/9/E/E/9EEB707E-2896-4890-8082-2D9FB930C615/Windows8-RT-KB3063858-x64.msu)
- Checksum (SHA256): `64ACF31484023625E19DD45613AA8926AA3837218AA5B2A955745EED9FBFF7DF`

#### Windows Server 2012

- Download link: [Windows8-RT-KB3063858-x64.msu](https://download.microsoft.com/download/9/E/E/9EEB707E-2896-4890-8082-2D9FB930C615/Windows8-RT-KB3063858-x64.msu)
- Checksum (SHA256): `64ACF31484023625E19DD45613AA8926AA3837218AA5B2A955745EED9FBFF7DF`
-->

### Supported GNU/Linux Distributions

!!! Note
    This list is non-exhaustive, Nuxeo Drive may work on non-listed distributions. If you successfully ran Nuxeo Drive on such OS, we would be pleased to update this page (you can [open an issue](https://github.com/nuxeo/doc.nuxeo.com-content/issues) or drop a line in whatever format you are familiar with).


Minimum supported versions:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Drive</th>
<th>Debian</th>
<th>Fedora</th>
<th>Manjaro</th>
<th>Ubuntu</th>
</tr>
</thead>
<tbody>
<tr>
<td>&gt;= 5.x</td>
<td>9.0.0</td>
<td>25</td>
<td>18.1.0</td>
<td>22.04</td>
</tr>
</tbody>
</table>

## What Actions Trigger a Synchronization?

### Server Actions

Server side actions are all reflected locally (rename, move, delete, permissions change).

### Local Actions

Those local actions will trigger a synchronization with the server:

- file/folder rename;
- file/folder move;
- file/folder delete.

Note that changes on file metadata at the OS level (like date modification) that do not alter the file integrity (e.g.: its digest has not changed) will **not** trigger the synchronization.

## How to Configure the Synchronization Delay

Since the version `1.3.1216` of Nuxeo Drive client, the synchronization delay is 30 seconds (5 seconds in the previous releases). There are three ways to change this value:

1. For test purpose, run Nuxeo Drive in console mode with the `--delay` parameter:

        ndrive --delay=120

2. Add a `config.ini` file in the folder `%HOME/.nuxeo-drive` with the following lines:

         [DEFAULT]
         env = longDelay

         [longDelay]
         delay = 120

    This example sets the delay to 120 seconds by activating the `longDelay` setting environment.

3. Finally, if you want to change the delay for all the Nuxeo Drive clients, you can update the `delay` setting of the [Nuxeo Drive global configuration](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_how-to-configure-nuxeo-drive-globally_index).

## How to Change the Log Verbosity

1. The simplest way is to access it in the Settings panel through:

    - the Advanced tab on Drive <= 2.4.0,
    - the General tab on Drive >= 4.1.0.

2. This can also be done by adding the following lines in the `config.ini` file:

    - Increase log verbosity:

            log-level-file = DEBUG

    - Decrease log verbosity:

            log-level-file = ERROR

3. Finally, if you want to change the log verbosity for all the Nuxeo Drive clients, you can update the `log_level_file` setting of the [Nuxeo Drive global configuration](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_how-to-configure-nuxeo-drive-globally_index).

## Access Control Popup on macOS

> "Nuxeo Drive" wants access to control "Finder". Allowing control will provide access to documents and data in "Finder", and to perform actions within that app.
>

![image](../images/drive-macos-security-finder.png)

Starting with macOS Mojave, the security layer has been enforced. And so when an application is trying to use another application or service, this new pop-up appears. Just click on **OK** and it will not show again.

## How to Enable Icon Overlays

### On macOS

They are available since Nuxeo Drive 3.1.0 and should be enabled by default. If not, you can do it manually in **System Preferences** > **Extensions**:

![image](../images/drive-macos-settings.png)

And ensure the Nuxeo Drive > Finder Extensions is checked:

![image](../images/drive-macos-settings-extensions.png)

### On Windows

1. Install nuxeo-drive.exe, nuxeo-drive-admin.exe and nuxeo-drive-addons.exe.
2. Once Drive installed, add an account and set local sync folder location. Turn on **Synchronization** and restart Nuxeo Drive.
3. a. Open the Registry Editor by pressing Windows + R, type regedit, and press Enter. b. Navigate to Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers. c. Identify the icon overlays started with Nuxeo. Typically there are six of them. For each, right-click the key and choose Rename.

         Now insert some spaces at the beginning of the name to bump it to the top of the list.

    d. Close Regedit.

4. Restart the PC.

## How to Make Nuxeo Drive Work with a Nuxeo Cluster

You only need to make sure that:

- Redis is enabled.
- The `$DATA_DIR/transientstores/default` directory is shared by all the Nuxeo instances, see the [related documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_transient-store_index) for details.

## How to Report Bugs or Problems about Nuxeo Drive Usage

If you want to report any issue regarding Nuxeo Drive, you need to provide these informations:

- Drive client version, for example `4.1.0`: this information can be found in the **Settings** > **About** menu when doing a right-click on Nuxeo Drive icon in the systray
- Drive package version, for example `1.8.1`: this information can be found in **Admin** > **Update Center** > **Local packages** (administrator rights are needed to access this section)
- Nuxeo Platform version, for example `10.10`, and the level of hotfixes installed
- Bug report generated by Nuxeo Drive, see **Settings > Generate a bug report**.
- Drive client logs, located in `$HOME/.nuxeo-drive/logs/nxdrive.log`
- Nuxeo Platform logs, located in `$NUXEO/log/server.log` by default

## How to Migrate Content

If you need to move your Nuxeo Drive content from one computer to another, we suggest you to just initiate an empty Nuxeo Drive on the new computer.

Another possibility is to use a [Microsoft Migration Tool](https://technet.microsoft.com/en-us/library/cc974331).

We do not recommend to copy the Nuxeo Drive files to USB keys to transfer them as it will not migrate all the data correctly.

## Windows CLI for Nuxeo Drive

Useful commands for sysadmin, but it can be helpful to everyone at times.

- Stop/Kill Nuxeo Drive:

```
taskkill /im ndrive.exe /f 2>null
```

- Silently uninstall Nuxeo Drive:

```
"%USERPROFILE%\AppData\Local\Nuxeo Drive\unins000.exe /VERYSILENT"
```

## Limitations

Currently Nuxeo Drive has some limitations:

- The target use case is not to synchronize a huge tree on a lot of desktops: Nuxeo Drive is not optimized to replicate the Document Repository on each desktop.
- Complex synchronization cases where you delete files that are being synchronized.
- Drive will generates errors and will ignore files that are duplicates on the server. Thus, it is not recommended to have an extensive usage of Nuxeo Drive with platform use cases implying file duplicates.

**Nuxeo Drive Related Documentation**

- [Nuxeo Drive developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index)
- [HOWTO: Configure Nuxeo Drive Globally](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_how-to-configure-nuxeo-drive-globally_index)
- [HOWTO: Manually Initialize or Deploy a Nuxeo Drive Instance](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_how-to-manually-initialize-or-deploy-a-nuxeo-drive-instance_index)
- [Nuxeo Drive Update Site](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive-update-site_index)
