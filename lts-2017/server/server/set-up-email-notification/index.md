---
"ft:title": "Set Up Email Notification"
"ft:originId": "nuxeo_nxdoc_910_set-up-email-notification_index"
---
<!-- source: nxdoc\910\set-up-email-notification\index.html -->

The default Nuxeo Platform email configuration is filled in with neutral values that you need to edit to make the platform work with your mail server. Unless you do that, alerts emails won't be sent to users.

**To enable notifications:**

1. In the **Admin** tab, click on the **Setup** tab of System Information section.
2. Edit and fill in the values of the Email information section (see below for expected parameters).

    !!! Tip
        To enable alerts, filling in the SMTP parameters should be sufficient for most mail server configurations.


3. Click the button **Save**. As indicated on top of the page, you need to restart your server so the new configuration is taken into account.

!!! Tip
    Properties and values can also be entered directly in your `nuxeo.conf` file. Please refer to the table below for the keys to add or fill in.


**Email information configuration**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field / Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Email notifications subject prefix<br> <code>nuxeo.notification.eMailSubjectPrefix</code></td>
<td>Text displayed in the &quot;Object&quot; before the object of the alerts email to help users identify that the emails are coming from the application. Default value is &quot;[Nuxeo]&quot;. You can change is to whatever value you like.</td>
</tr>
<tr>
<td>Mail store protocol<br> <code>mail.store.protocol</code></td>
<td>Name of the protocol used to store emails on the server. Default value is &quot;pop3&quot;. You may need to change it to &quot;IMAP&quot;.</td>
</tr>
<tr>
<td>Mail transport protocol<br> <code>mail.transport.protocol</code></td>
<td>Name of the protocol used to send emails. Default value is &quot;smtp&quot;. This should work in most cases.</td>
</tr>
<tr>
<td>Host Name for Store<br> <code>mail.store.host</code></td>
<td>Name of the mail server host used to receive and store emails. Default value is &quot;localhost&quot;. You need to change it.</td>
</tr>
<tr>
<td>Port Number for Store<br> <code>mail.store.port</code></td>
<td>Mail server port to receive and store emails. Default value is 110.</td>
</tr>
<tr>
<td>Username for Store<br> <code>mail.store.user</code></td>
<td>Type the username that will be used if you set the authentication for SMTP parameter to &quot;true&quot;.</td>
</tr>
<tr>
<td>Password for Store<br> <code>mail.store.password</code></td>
<td>Type the password that will be used if you set the authentication for SMTP parameter to &quot;true&quot;.</td>
</tr>
<tr>
<td>Debug mode<br> <code>mail.debug</code></td>
<td>Default value is set to &quot;false&quot;. Change it to &quot;true&quot; if you want to have the details of what the server is doing in the logs.</td>
</tr>
<tr>
<td>Host Name for Transport<br> <code>mail.transport.host</code></td>
<td>Mail server host name for outgoing mails. Default value is &quot;localhost&quot;. You need to change it so emails can be sent from the server.</td>
</tr>
<tr>
<td>Port Number for Transport<br> <code>mail.transport.port</code></td>
<td>Mail server port for outgoing emails. Default value is 25.</td>
</tr>
<tr>
<td>Use Authentication for Transport<br> <code>mail.transport.auth</code></td>
<td>Indicate if authentication is needed for the mail server to send emails.</td>
</tr>
<tr>
<td>Sender Address Mail<br> <code>mail.from</code></td>
<td>Email address that will displayed as the sender&#x27;s address.</td>
</tr>
<tr>
<td>Transport Connection using TLS<br> <code>mail.transport.usetls</code></td>
<td>Indicate if TLS is needed for the mail server. Default value is &quot;false&quot;. You should change it to &quot;true&quot; if your SMTP requires TLS</td>
</tr>
</tbody>
</table>

!!! Tip
    If you have complex mail server configurations, you may want to check the [Javamail API FAQ](http://www.oracle.com/technetwork/java/faq-135477.html) for more information.


**Related Documentation**

- [How to Customize Email Templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-customize-email-templates_index)
- [Collaborative Features](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_910_collaborative-features_index)
