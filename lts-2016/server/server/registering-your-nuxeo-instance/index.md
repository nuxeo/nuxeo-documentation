---
"ft:title": "Registering your Nuxeo Instance"
"ft:originId": "nuxeo_nxdoc_810_registering-your-nuxeo-instance_index"
---
<!-- source: nxdoc\810\registering-your-nuxeo-instance\index.html -->

Registering your Nuxeo application with [Nuxeo Online Services](https://docs.hyland.com/access?ft:originId=nuxeo_studio_index) will give you access to the Update Center, so that you can easily install patches and bug fixes, install addons from the [Nuxeo Marketplace](http://marketplace.nuxeo.com/), or update your application with your Nuxeo Studio customization, all that directly from the Nuxeo Platform.

The registration process only copies a file on your file system. This enables the Nuxeo Online Services portal to identify the instance among all the registered instances. You can register multiple instances.

!!! Note
    The instance registration is only valid for your current subscription contract dates, and needs to be renewed on a regular basis. Please refer to the registration renewal section for further information.


## How to Register

To be able to register, you need to have a Nuxeo Online Services account.

Registration can be done during the installation steps using the configuration wizard or at any time later, through the **Admin** tab or using the [`nuxeoctl` script](https://doc.nuxeo.com/nxdoc/810/nuxeoctl-and-control-panel-usage/).

Registration does not require an Internet access. If your server cannot connect to the Internet, follow the offline registration steps. Otherwise, follow the online registration steps.

For development instances on which you may need to remove your data, you may need to re-register your instance.

### Registering Using nuxeoctl

Registration using `nuxeoctl` requires an Internet connection.

Since 8.3, the `nuxeoctl` script allows you to register your instance using an existing Nuxeo Online Services or to subscribe to a trial as you register your instance.

```
// Linux and Mac OS
// You don't have a Nuxeo Online Service account
$ $NUXEO_HOME/bin/nuxeoctl register-trial
// OR you already have a Nuxeo Online Service account
$ $NUXEO_HOME/bin/nuxeoctl register

// Windows
// You don't have a Nuxeo Online Service account
$ .\$NUXEO_HOME\bin\nuxeoctl.bat register-trial
// OR you already have a Nuxeo Online Service account
$ .\$NUXEO_HOME\bin\nuxeoctl.bat register
```

For more information about the `nuxeoctl` script, read [nuxeoctl and Control Panel Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeoctl-and-control-panel-usage_index).

### Creating your Nuxeo Online Services Account

If you already have an account for Nuxeo Online Services, either because you are a Nuxeo customer, or because you created a trial account, you can continue to the [Registering Online](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_registering-your-nuxeo-instance_index) step. If not, follow those steps to get credentials to Online Services.

To subscribe to a Nuxeo Online Services trial:

1. Go to the [Nuxeo Online Services trial registration form](https://connect.nuxeo.com/register/#/).
2. Fill in the form. Provide a valid email address or else registration will not be completed.
3. Confirm registration by clicking on the link sent to the email address in the previous step. You can now use the [Nuxeo Platform online](https://www.nuxeo.com/downloads/#online-trial) or [download it](http://www.nuxeo.com/downloads/) if you want to use it on premises.

### Registering Online through the Admin Tab

1. Start your Nuxeo instance and connect as an administrator (Administrator/Administrator by default).
2. Click on the **Admin** tab.
3. In the **Nuxeo Online Services** tab, click on **Register this instance**. A Nuxeo Connect login window pops up.
4. Authenticate to Nuxeo Online Services portal by giving your credentials.
5. Select the project to associate with your instance. The pop-up closes. Your instance is now registered. You can now browse the various tabs of the Update Center area, and install addons from the [Nuxeo Marketplace](https://marketplace.nuxeo.com) (see the page [Installing a New Package on Your Instance](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installing-a-new-package-on-your-instance_index)).

### Registering Offline

Offline registration can be used when the server does not connect to the Internet. It enables to remove the Nuxeo Online Services registration message.

**To register your instance for the first time:**

1. On the offline server:

    1. Start your Nuxeo instance and connect as an administrator (Administrator/Administrator by default).
    2. Click on the **Admin** tab. The **Nuxeo Online Services** tab is displayed.
    3. Copy the **instance technical identifier** called CTID (ex:`Mac OS X-EbMKUsirT9WQszM5mDkaKAp=-BhnJsMDaabDHAQ0A300d6Q==`) displayed in the **No network access?** box.

        <img src="../images/AdminCenter-offline-registration.png" alt="image" width="500">

    4. Store the CTID in a file that you can use from another computer that can connect to the Internet.

2. From an Internet-connected computer:

    1. Go to the [Nuxeo Online Services portal](https://connect.nuxeo.com).
    2. Click on the `My Applications` tab
    3. Click on the application name for which you want to register your Nuxeo Platform to access its settings.
    4. Click on the `Instances` tab
    5. Click on the `Register Instance` button
    6. Fill in the registration form and submit it.<br> The instance is registered.
    7. Copy the identifier (CLID) from the instance you just registered.

3. On the offline server:

    1. In the Admin tab, fill in the instance description, paste the CLID from Nuxeo Online Services and click on the **Register this instance** button.

        <img src="../images/AdminCenter-offline-registration-3.png" alt="image" width="500">

        The registration is approved and the registration summary is displayed. The Nuxeo Online Services registration message is not displayed anymore after you browse the application, although registration cannot be validated on the Nuxeo Online Services server.

        <img src="../images/AdminCenter-offline-registration-done.png" alt="image" width="600">


## Renewing Registration for Your Nuxeo Instance

Renewing your Nuxeo instance registration can be done anytime while you have an active Nuxeo Online Services subscription using the nuxeoctl script:

1. Make sure your instance is stopped

```
// Linux and Mac OS
$ $NUXEO_HOME/bin/nuxeoctl stop

// Windows
$ .\$NUXEO_HOME\bin\nuxeoctl.bat stop
```

1. Renew the registration

```
// Linux and Mac OS
// Requires an active Nuxeo Online Services subscription
// An internet connection
$ $NUXEO_HOME/bin/nuxeoctl register

// Windows
// Requires an active Nuxeo Online Services subscription
// An internet connection
$ .\$NUXEO_HOME\bin\nuxeoctl.bat register
```

!!! Note
    Using hotfixes on your instance requires a valid subscription. If your instance is not registered anymore but still uses hotfixes, you will receive specific warnings in the logs during startup explaining the situation. If it happens, your Nuxeo instance will stop after a certain number of commits or when too many users are connected at the same time. You should make sure to register your instance as soon as you can to prevent this.


## Re-Registering your Nuxeo Instance

If you have removed your data from your Nuxeo application, in case of a development instance, for example, you will need to register your instance again.

**To re-register your instance:**

1. Log in to the [Nuxeo Online Services portal](http://connect.nuxeo.com).
2. Click on the `My Applications` tab
3. Click on the application name for which you want to register your Nuxeo Platform to access its settings.
4. Click on the `Instances` tab
5. Copy the Identifier of the instance you want to register.<br> In the Nuxeo Admin tab, paste this identifier in the CLID field and click on the **Register this instance** button.

    <img src="../images/AdminCenter-offline-registration-3.png" alt="image" width="450">

    Your instance is registered again and the registration summary is displayed.

    <img src="../images/Admin-Center-Connect_1.png" alt="image" width="650">
