---
"ft:title": "Nuxeo IMAP Connector"
"ft:originId": "nuxeo_userdoc_2023_nuxeo-imap-connector_index"
---
<!-- source: userdoc\2023\nuxeo-imap-connector\index.html -->

The [Nuxeo IMAP Connector](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-imap-connector) provides email folders in which you can fetch emails to store and share them in your Nuxeo application. Email folders are not intended to be webmails. It will fetch the unread emails on your email server either when you manually trigger the fetch from Nuxeo interface or automatically at regular intervals.

When emails are imported in Nuxeo, some metadata is automatically extracted from the email:

- Subject
- Sender
- Sending date
- Recipients
- CC Recipients
- Text: content of the email
- Attachments

!!! Note
    The emails imported in the email folder cannot be modified in the Nuxeo Platform.


## Creating an Email Folder

**To create an email folder**

Required below changes in Gmail account.

1. Turn on [2-step verification](https://support.google.com/accounts/answer/185839).
2. Create an [app password](https://support.google.com/mail/answer/185833).
3. Enable POP for [all mail](https://support.google.com/mail/answer/7104828).

### Web UI

1. In a workspace click on the **Create** button
2. Select the Email Folder document type.<br> The email folder creation form is displayed.
3. Fill in the creation form (see parameters below) and click on the **CREATE** button.

!!! Note
    Enter the created app password in the password parameter.


<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-imap-connector/emailFolder-created-web-ui.png" alt="image" width="650"> -->

The **View** tab of the email folder is displayed. You can now fetch emails.

### JSF UI

1. In a workspace, click on the **New** button.
2. In the modal window displayed, click on **Email folder** The email folder creation form is displayed.
3. Fill in the creation form (see parameters below) and click on the **OK** button. The **Content** tab of the email folder is displayed.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-imap-connector/DM-emailFolder-created.png" alt="image" width="650"> -->

    You can now fetch emails.


!!! Caution
    **JSF UI:** If you are working on JSF UI (DEPRECATED), make sure to install the JSF UI version of this addon, available [here](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-imap-connector-jsf-ui).


### Email folder parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Title</td>
<td>Name of your email folder</td>
</tr>
<tr>
<td>Email</td>
<td>Email address of the account from which the emails will be fetched.</td>
</tr>
<tr>
<td>Password</td>
<td>Password of the email account from which the emails will be fetched.</td>
</tr>
<tr>
<td>Protocol</td>
<td>Select the receive protocol used for the email account.</td>
</tr>
<tr>
<td>Host</td>
<td>Type the name of the host of the email account.</td>
</tr>
<tr>
<td>Port</td>
<td>Type the port number.\ Default value is 993, which should be ok in most cases. Check with your administrator if this value should be changed.</td>
</tr>
<tr>
<td>Socket factory fallback</td>
<td>Default value is set to &quot;Yes&quot;. This parameter sets the behaviour in case the socket used to connect the Nuxeo server to the email server fails to be created using the implemented socket factory.</td>
</tr>
<tr>
<td>Socket factory port</td>
<td>Port used to connect the Nuxeo server to the email server. Default value is set to 993.</td>
</tr>
<tr>
<td>Start TLS (IMAP)</td>
<td>Default value is set to &quot;Yes&quot; to secure exchanges with the email server.</td>
</tr>
<tr>
<td>SSL protocols (IMAP)</td>
<td>Default value is &quot;SSL&quot;. You can add other protocols, separated by whitespace.</td>
</tr>
<tr>
<td>Limit of new fetched emails</td>
<td>Indicate the maximum number of emails to be fetched at the same time.</td>
</tr>
</tbody>
</table>

The actions available on an email folder are:

- Edit the folder (see parameters above),
- Subscribe to [alerts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_collaborative-features_index),
- [Manage the access](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-permissions_index) to the folder,
- [Manage the trash](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_deleting-content_index) of the folder.

### Email Folder Parameters for a Gmail Account

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Title</th>
<th>Name of your email folder</th>
</tr>
</thead>
<tbody>
<tr>
<td>Email</td>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_cdn-cgi_l_email-protection_index">[email protected]</a></td>
</tr>
<tr>
<td>Password</td>
<td>Password of the email account from which the emails will be fetched.   <div class="admonition note"><p class="admonition-title">Note</p><div>If you have set the 2 steps Verification, you need to generate a dedicated password.</div></div></td>
</tr>
<tr>
<td>Protocol</td>
<td>IMAPS</td>
</tr>
<tr>
<td>Host</td>
<td>imap.gmail.com</td>
</tr>
<tr>
<td>Port</td>
<td>993</td>
</tr>
<tr>
<td>Socket factory fallback</td>
<td>No</td>
</tr>
<tr>
<td>Socket factory port</td>
<td>993</td>
</tr>
<tr>
<td>Start TLS (IMAP)</td>
<td>Yes</td>
</tr>
<tr>
<td>SSL protocols (IMAP)</td>
<td>TLSv1.2</td>
</tr>
<tr>
<td>Limit of new fetched emails</td>
<td>100</td>
</tr>
</tbody>
</table>

## Fetching Emails

**To fetch emails:**

### Web UI

1. In your email client, mark the emails you want to fetch as unread.
2. Go to your email folder on Nuxeo Platform side. The **View** tab is displayed.
3. Click on the **Check Email** button. The unread emails are imported in the email folders.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-imap-connector/emailFolder-content-web-ui.png" alt="image" width="650"> -->

4. To open a mail, click on its subject.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-imap-connector/emailFolder-summary-web-ui.png" alt="image" width="650"> -->


### JSF UI

1. In your email client, mark the emails you want to fetch as unread.
2. In Nuxeo, open the email folder. The **Content** tab is displayed.
3. Click on the **Check email** button. The unread emails are imported in the email folders.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-imap-connector/DM-emailFolder-content.png" alt="image" width="650"> -->

4. To open a mail, click on its subject.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-imap-connector/DM-emailFolder-summary.png" alt="image" width="650"> -->


Emails cannot be edited, but you can [comment](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_collaborative-features_index) them, [link](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_editing-content_index) them to other documents and [follow the email folder's activity](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_collaborative-features_index).

**Nuxeo Studio Community Cookbook**

- [Send Emails from Nuxeo Web UI](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/send-email-from-webui)
- [EML Previewer](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/eml-previewer)
