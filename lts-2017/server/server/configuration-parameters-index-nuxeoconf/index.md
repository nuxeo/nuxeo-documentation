---
"ft:title": "Configuration Parameters Index (nuxeo.conf)"
"ft:originId": "nuxeo_nxdoc_910_configuration-parameters-index-nuxeoconf_index"
---
<!-- source: nxdoc\910\configuration-parameters-index-nuxeoconf\index.html -->

The Nuxeo Platform reads configuration properties that you can set either:

- In a nuxeo.conf file
- By contributing to the [Configuration Service](http://explorer.nuxeo.com/nuxeo/site/distribution/9.10/viewExtensionPoint/org.nuxeo.runtime.ConfigurationService--configuration#contribute)
- From the Setup tab in the Admin Center (if Nuxeo JSF UI is installed)

## nuxeo.conf File

Nuxeo Platform reads configuration properties in nuxeo.conf file. Those parameters can be either environment parameters used by Nuxeo runtime or template parameters used for values replacement in configuration files. By default, the `nuxeo.conf` file is located in `$NUXEO_HOME/bin`. If you installed your application using the Windows installer, the configuration is located in `%APPDATA%\Nuxeo\conf` (check the page [Where Are the Log and Configuration Files in Windows?](https://answers.nuxeo.com/general/q/8cf97d8734af40beb5b219c58e9311e4/Logs-and-Configuration-files-in-Windows) for more information).

If you plan to use the application in production, you should [move the configuration file outside the Nuxeo home directory](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_setup-best-practices_index), to make upgrades easier and more secured: your data and configuration won't risk to be overridden or lost.

!!! Caution
    **For Windows users:** Do not use Office writers, nor Notepad. Wordpad is fine, Notepad++ and SciTE are good text editors, there are lots of [other text editors](https://en.wikipedia.org/wiki/List_of_text_editors).


Existing configuration parameters are listed in the index section below.

## Admin Center / Setup Tab

!!! Note
    This requires to have the JSF UI addon installed on your server.


Administrators can also change the `nuxeo.conf` configuration parameters from the Admin center.

**To edit the configuration of the application using the Admin Center:**

1. Log in with an administrator account. Default administrator credentials are:

    - login: `Administrator`
    - password: `Administrator`

2. Click on the **Admin** tab in the page header.
3. Click on the **Setup** tab, edit the configuration you want to change and click on **Save**.

    <img src="../images/AdminCenter_SetupTab.png" alt="image" width="650">

4. If indicated as needed on top of the page, restart the server.

!!! Tip
    You can also take a look at the following pages for recommendations and examples:

    - [Setup Best Practices](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_setup-best-practices_index)


## Configuration Parameters Index

The table below lists the properties that you can set in nuxeo.conf. Properties that can be contributed to the Configuration service are available [from the Nuxeo Platform Explorer](http://explorer.nuxeo.com/nuxeo/site/distribution/9.10/viewExtensionPoint/org.nuxeo.runtime.ConfigurationService--configuration#contribute).

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter</th>
<th>Description</th>
<th>Default value (&quot;|&quot; separates possible values)</th>
<th>Since</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>JAVA_HOME</code></td>
<td>Path to Java home directory.</td>
<td>None.<br> If undefined nuxeoctl script will try to discover it.</td>
<td></td>
</tr>
<tr>
<td><code>JAVA_OPTS</code></td>
<td>Optional values passed to the JVM.<br> Nuxeo requires at least 1024 Mo in JVM heap size and 256Mo as maximum permanent size (512 recommended).<br> Decreasing garbage collector frequency avoid having too much CPU usage (Sun Java specific options, recommended by JBoss).</td>
<td><code>-Xms512m -Xmx1024m -XX:MaxPermSize=512m</code> <code>-Dsun.rmi.dgc.client.gcInterval=3600000 -Dsun.rmi.dgc.server.gcInterval=3600000</code> <code>-Dfile.encoding=UTF-8</code></td>
<td></td>
</tr>
<tr>
<td><code>launcher.start.max.wait</code></td>
<td>In seconds. Maximum time to wait for effective Nuxeo server start before giving up (applies on commands &quot;start&quot; and &quot;restart&quot;).</td>
<td>300</td>
<td></td>
</tr>
<tr>
<td><code>launcher.stop.max.wait</code></td>
<td>In seconds. Maximum time to wait for effective Nuxeo server stop cleanly before using forced stop.</td>
<td>60</td>
<td></td>
</tr>
<tr>
<td><code>launcher.override.java.tmpdir</code></td>
<td>Possible values: <code>true</code> or <code>false</code> .<br> If true, will set <code>java.io.tmpdir = ${nuxeo.tmp.dir}</code>.</td>
<td>true</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.log.dir</code></td>
<td>Log directory (absolute or relative to <code>NUXEO_HOME</code>).<br> Linux recommended path: <code>/var/log/nuxeo/...</code></td>
<td>log</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.pid.dir</code></td>
<td>Directory where to store Nuxeo PID file.</td>
<td>bin</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.data.dir</code></td>
<td>Data directory (absolute or relative to NUXEO_HOME). It involves all data not being stored in database.<br> Linux recommended path: <code>/var/lib/nuxeo/...</code></td>
<td>data</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.tmp.dir</code></td>
<td>Location of the temporary files.</td>
<td><code>server/default/tmp</code> (JBoss)<br> <code>tmp</code> (Tomcat)<br> <code>tmp</code> (Jetty)</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.mp.dir</code></td>
<td>Since Nuxeo 5.9.4. Nuxeo Packages directory.</td>
<td><code>packages</code></td>
<td>Since Nuxeo 5.9.4</td>
</tr>
<tr>
<td><code>nuxeo.force.generation</code></td>
<td>If &quot;<code>true</code>&quot;, will force generation of configuration files; otherwise they are only generated when not existing.<br> If &quot;<code>once</code>&quot;, will force one time and switch to false after successful generation.<br> If &quot;<code>false</code>&quot;, configuration changes are ignored.</td>
<td><code>true</code> | <code>once</code></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.templates</code></td>
<td>Comma separated list of templates to include.<br> Templates paths are absolute or relative to <code>$NUXEO_HOME/templates/</code>.<br> Available templates: postgresql, mysql, mssql, oracle, custom, ...</td>
<td>default</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.bind.address</code></td>
<td>Server binding address. &quot;0.0.0.0&quot; means &quot;all available network interfaces&quot;.<br> WARNING: When changing <code>nuxeo.bind.address</code>, you must accordingly change <code>nuxeo.loopback.url</code>.</td>
<td>0.0.0.0</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.server.http.port</code></td>
<td>Server HTTP listen port.</td>
<td>8080</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.server.ajp.port</code></td>
<td>Server AJP listen port.<br> This is not available on Jetty.</td>
<td>8009</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.server.jvmRoute</code></td>
<td>Server AJP route for load-balancing</td>
<td>nuxeo</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.server.tomcat_admin.host</code></td>
<td>Since Nuxeo 7.3. Tomcat server&#x27;s &quot;admin&quot; host.<br> This is the address on which the server waits for a shutdown command.</td>
<td>localhost</td>
<td>Since Nuxeo 7.3</td>
</tr>
<tr>
<td><code>nuxeo.server.tomcat-admin.port</code></td>
<td>Deprecated since Nuxeo 5.6 and replaced by <code>nuxeo.server.tomcat_admin.port</code>. Tomcat server&#x27;s &quot;admin&quot; port.<br> This is only useful if you have another Tomcat server running and want to avoid port conflicts.</td>
<td>8005</td>
<td>Deprecated since Nuxeo 5.6</td>
</tr>
<tr>
<td><code>nuxeo.server.tomcat_admin.port</code></td>
<td>Since Nuxeo 5.6. Tomcat server&#x27;s &quot;admin&quot; port.<br> Replaces <code>nuxeo.server.tomcat-admin.port</code>. This is only useful if you have another Tomcat server running and want to avoid port conflicts.</td>
<td>8005</td>
<td>Since Nuxeo 5.6</td>
</tr>
<tr>
<td><code>nuxeo.server.tomcat_error.show_report</code></td>
<td>Tomcat report displayed or not on Tomcat error page.</td>
<td>false</td>
<td>Since Nuxeo 9.3</td>
</tr>
<tr>
<td><code>nuxeo.server.tomcat_error.show_server_info</code></td>
<td>Tomcat version info (as Tomcat server version) displayed or not on Tomcat error page.</td>
<td>false</td>
<td>Since Nuxeo 9.3</td>
</tr>
<tr>
<td><code>nuxeo.server.https.port</code></td>
<td>Server HTTPS listen port.<br> This is only useful if you have modified the application server to use HTTPS.</td>
<td>8443</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.server.emptySessionPath</code></td>
<td>(Tomcat only) Since Nuxeo 5.5, until 5.7.1. If set to true, all paths for session cookies will be set to <code>/</code>.<br> May be useful to enable authentication on proxyfied WebEngine applications (see <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_http-and-https-reverse-proxy-configuration_index">HTTP and HTTPS Reverse-Proxy Configuration</a>).<br> Removed since Nuxeo 5.7.2 (see <a href="http://tomcat.apache.org/migration-7.html#Session_cookie_configuration">http://tomcat.apache.org/migration-7.html#Session_cookie_configuration</a>).</td>
<td>false</td>
<td>Since Nuxeo 5.5, until Nuxeo 5.7.1</td>
</tr>
<tr>
<td><code>nuxeo.server.signature</code></td>
<td>(Tomcat only) Since Nuxeo 6.0. If set, this will replace the default value of the &quot;Server:&quot; HTTP response header.</td>
<td>None</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.instance.name</code></td>
<td>Server name.</td>
<td>Nuxeo 5.9.3-SNAPSHOT</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.instance.description</code></td>
<td>Server description.</td>
<td>Nuxeo</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.product.name</code></td>
<td>Product name, displayed in the page title on your browser.</td>
<td>Nuxeo Platform</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.product.version</code></td>
<td></td>
<td>5.9.3-SNAPSHOT</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.dev</code></td>
<td>Since Nuxeo 5.6, this property uses the &quot;dev&quot; mode when running the Nuxeo application. This parameter should not be set to <code>true</code> on a production server, as it disables some caches, and enables hot redeploy of some JARs (Studio JARs for instance). For more information about the dev mode, see <a href="https://docs.hyland.com/access?ft:originId=nuxeo_corg_supporting-hot-reload_index">How to do incremental deployment (hot reload) in the JSF-Seam layer</a>. Before 5.6, setting this property to true stopped the runtime when an error occured at deployment. This behaviour has been removed from the dev mode and is now controlled by the property <code>org.nuxeo.runtime.strict</code>.</td>
<td>false</td>
<td>Since Nuxeo 5.6</td>
</tr>
<tr>
<td><code>org.nuxeo.prod</code></td>
<td>Since Nuxeo 5.8, setting this property to &quot;true&quot; will display a quite visible warning message in the Admin tab, stating that this is a production instance. This is useful for administrators who are sometimes confusing their Nuxeo production server with their test server (not to rat anyone out).</td>
<td>Since Nuxeo 5.8</td>
<td>false</td>
</tr>
<tr>
<td><code>org.nuxeo.rest.stack.enable</code></td>
<td>Since Nuxeo 6.0, you can enable this mode if you&#x27;d like to display exception stacktraces in JSON response when error occurs after REST calls. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_error-handling_index">Web Exceptions documentation</a> to get modes description and examples.</td>
<td>false</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>org.nuxeo.automation.trace</code></td>
<td>Enable this mode if you&#x27;d like to display automation traces during runtime:<br> - You&#x27;ll benefit from exhaustive logs to debug all automation chain and/or operation execution.<br> - The automation trace mode is disabled by default (not suitable for production).<br> - It can be activated through JMX via <code>org.nuxeo:TracerFactory</code> MBean during runtime.</td>
<td>false</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.automation.trace.printable</code></td>
<td>By default, all automation executions are &#x27;printable&#x27; (appear in logs) when automation trace mode is on.<br> - You can filter chain and/or operation execution trace printing by setting this property to chain name and/or operation separated by comma.<br> - Comment this property to get all automation chains/operations back in printing (by default set to <em>(star))</em></td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>templateName.target</code></td>
<td>Directory where <em>templateName</em> files will be deployed.</td>
<td><code>server/default/deploy/nuxeo.ear</code></td>
<td></td>
</tr>
<tr>
<td><code>mailservice.user</code></td>
<td>(JBoss only) User for e-mail authentication.</td>
<td>nobody</td>
<td></td>
</tr>
<tr>
<td><code>mailservice.password</code></td>
<td>(JBoss only) Password for e-mail authentication.</td>
<td>password</td>
<td></td>
</tr>
<tr>
<td><code>mail.store.protocol</code><br> <code>mail.transport.protocol</code></td>
<td>Server protocol parameters for e-mailing.</td>
<td>pop3<br> smtp</td>
<td></td>
</tr>
<tr>
<td><code>mail.user</code></td>
<td>User who will receive e-mail (unused in Nuxeo).</td>
<td>nobody</td>
<td></td>
</tr>
<tr>
<td><code>mail.store.host</code></td>
<td>e-Mail server.</td>
<td>localhost</td>
<td></td>
</tr>
<tr>
<td><code>mail.store.user</code></td>
<td></td>
<td>anonymous</td>
<td></td>
</tr>
<tr>
<td><code>mail.store.password</code></td>
<td></td>
<td>password</td>
<td></td>
</tr>
<tr>
<td><code>mail.debug</code></td>
<td>Enable debugging output from the JavaMail classes.</td>
<td>false</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.notification.eMailSubjectPrefix</code></td>
<td>Subject prefix in Nuxeo notification e-mails.</td>
<td>[Nuxeo]</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.notification.eMailSigner</code></td>
<td>Signer of the sent e-mail.</td>
<td>The Nuxeo team</td>
<td></td>
</tr>
<tr>
<td><code>mail.transport.host</code></td>
<td>SMTP gateway server.</td>
<td>localhost</td>
<td></td>
</tr>
<tr>
<td><code>mail.transport.port</code></td>
<td>e-Mail server port.</td>
<td>25 (without authentication)<br> 587 (with authentication)<br> 465 (SSL)</td>
<td></td>
</tr>
<tr>
<td><code>mail.transport.usetls</code></td>
<td>Use TLS for the SMTP connection.</td>
<td>false</td>
<td></td>
</tr>
<tr>
<td><code>mail.transport.auth</code></td>
<td></td>
<td>true</td>
<td></td>
</tr>
<tr>
<td><code>mail.transport.user</code></td>
<td></td>
<td>anonymous</td>
<td></td>
</tr>
<tr>
<td><code>mail.transport.password</code></td>
<td></td>
<td>password</td>
<td></td>
</tr>
<tr>
<td><code>mail.from</code></td>
<td>The e-mail address will be sent from.</td>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_cdn-cgi_l_email-protection_index">[email protected]</a></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.name</code></td>
<td>Database name.</td>
<td>nuxeo | NUXEO</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.user</code></td>
<td>Database username.</td>
<td>sa | nuxeo</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.password</code></td>
<td>Database password.</td>
<td>(empty value) | password</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.host</code></td>
<td>Database host URL.</td>
<td>localhost</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.port</code></td>
<td>Database host port.</td>
<td>3700 (DB2)<br> 5432 (PostgreSQL)<br> 3306 (MySQL)<br> 1521 (Oracle)<br> 1433 (MSSQL)</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.jdbc.url</code></td>
<td>Database JDBC connection URL for Nuxeo datasources, for instance <code>jdbc:postgresql://${nuxeo.db.host}:${nuxeo.db.port}/${nuxeo.db.name</code>}.</td>
<td>(database-dependent)</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.validationQuery</code></td>
<td>Database validation query, a <code>SELECT</code> statement used to check connections before using them, usually <code>SELECT 1</code>. Using this has a noticeable speed impact but makes connections resilient to network or sever problems.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.min-pool-size</code></td>
<td>Database minimum pool size for Nuxeo datasources.</td>
<td>5</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.max-pool-size</code></td>
<td>Database maximum pool size for Nuxeo datasources.</td>
<td>20 (JBoss)<br> 100 (Tomcat)</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.idle-timeout-minutes</code></td>
<td>Since Nuxeo 6.0. Database timeout after which connections not in use are removed from the pool.</td>
<td>5</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>nuxeo.db.xaMode</code></td>
<td>Enable XA mode (required if multiple datasources configured)</td>
<td>false</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.vcs.min-pool-size</code></td>
<td>Database minimum pool size for Nuxeo repository (VCS).</td>
<td>0</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.vcs.max-pool-size</code></td>
<td>Database maximum pool size for Nuxeo repository (VCS).</td>
<td>20</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.vcs.blocking-timeout-millis</code></td>
<td>Since Nuxeo 5.8. Database maximum wait time to get a connection from the pool when all connections are in use, for Nuxeo repository (VCS).</td>
<td>100</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.vcs.idle-timeout-minutes</code></td>
<td>Since Nuxeo 5.8. Database timeout after which connections not in use are removed from the pool, for Nuxeo repository (VCS).</td>
<td>10</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.vcs.fulltext.disabled</code></td>
<td>Since Nuxeo 5.8. Whether full text indexing and querying should be completely disabled in the repository. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_vcs_index">VCS</a> for details.</td>
<td>false</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.vcs.fulltext.search.disabled</code></td>
<td>Since Nuxeo 6.0. Full text querying from VCS (database backend) is disabled, full text extraction is done. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_vcs_index">VCS</a> for details.</td>
<td>false</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>nuxeo.vcs.fulltext.analyzer.language</code></td>
<td>Since Nuxeo 7.3. Full text analyzer language. Only applies to <code>postgresql</code> and <code>mssql</code> database types (see <code>nuxeo.db.type</code>).</td>
<td>english</td>
<td>Since Nuxeo 7.3</td>
</tr>
<tr>
<td><code>nuxeo.vcs.noddl</code></td>
<td>Since Nuxeo 5.8. Where DDL generation should be disabled in the repository. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_vcs_index">VCS</a> for details.</td>
<td>false</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.vcs.ddlmode</code></td>
<td>Since Nuxeo 7.10-HF01and Nuxeo 8.1. What kind of DDL generation is done. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_vcs_index">VCS</a> for details.</td>
<td>execute</td>
<td>Since Nuxeo 7.10-HF01 and Nuxeo 8.1</td>
</tr>
<tr>
<td><code>nuxeo.vcs.idtype</code></td>
<td>Since Nuxeo 5.8. The type of <code>id</code> column. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_vcs_index">VCS</a> for details.</td>
<td>varchar</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.vcs.copy.findFreeName.disabled</code></td>
<td>Since Nuxeo 7.3. Set to true to disable free-name detection and let the database raise a constraint error in case of collisions <strong>if the constraints have been added by hand</strong>.</td>
<td>false</td>
<td>Since Nuxeo 7.3</td>
</tr>
<tr>
<td><code>nuxeo.url</code></td>
<td>Application URL (without final slash), should be the public URL of your server (i.e.: <a href="http://www.yourdomain.com/">http://www.yourdomain.com/</a>....)<br> It is also used for emails sent out and to detect images in HTML documents when converting to PDF.</td>
<td><a href="http://localhost:8080/nuxeo">http://localhost:8080/nuxeo</a></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.loopback.url</code></td>
<td>Nuxeo URL, for connections from Nuxeo to itself (theme banks default). The port should be the same as <code>nuxeo.server.http.port.</code><br> If not explicitly configured, the loop back URL is generated from <code>nuxeo.bind.address</code>, <code>nuxeo.server.http.port</code> and <code>org.nuxeo.ecm.contextPath</code> values.</td>
<td><a href="http://localhost:8080/nuxeo">http://localhost:8080/nuxeo</a></td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.contextPath</code></td>
<td>Application context path.<br> Note: Changing this parameter is not enough. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_setup-best-practices_index">How to Change Context Path</a></td>
<td>/nuxeo</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.platform.transform.ooo.host.name</code></td>
<td>DEPRECATED.</td>
<td>127.0.0.1</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.platform.transform.ooo.host.port</code></td>
<td>DEPRECATED.</td>
<td>8100</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.platform.transform.ooo.version</code></td>
<td>DEPRECATED.</td>
<td>2.2.1</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.platform.transform.ooo.enableDaemon</code></td>
<td>DEPRECATED.</td>
<td>true</td>
<td></td>
</tr>
<tr>
<td><code>jod.connection.protocol</code></td>
<td>OpenOffice Connection protocol, either PIPE or SOCKET.</td>
<td>SOCKET</td>
<td></td>
</tr>
<tr>
<td><code>jod.max.tasks.per.process</code></td>
<td>Maximum task per Office instance before restarting it.</td>
<td>200</td>
<td></td>
</tr>
<tr>
<td><code>jod.task.execution.timeout</code></td>
<td>Will stop the task if it s not completed after timeout.</td>
<td>120000</td>
<td></td>
</tr>
<tr>
<td><code>jod.task.queue.timeout</code></td>
<td>Will stop looking for the next task in the queue after timeout.</td>
<td>30000</td>
<td></td>
</tr>
<tr>
<td><code>jod.office.home</code></td>
<td>Home directory of OpenOffice or LibreOffice.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>jod.office.ports</code></td>
<td>When running in SOCKET mode, comma-separated list of ports used for the office connection.</td>
<td>2003</td>
<td></td>
</tr>
<tr>
<td><code>jod.office.pipes</code></td>
<td>When running in PIPE mode, comma-separated list of pipe names used for the office connection.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>jod.jpipe.lib.path</code></td>
<td>Path to Jpipe library. Only used when connecting to OO through PIPE.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>jod.template.profile.dir</code></td>
<td>Path to custom OO template directory.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>repository.clustering.enabled</code></td>
<td>Activate clustering mode.</td>
<td>false</td>
<td></td>
</tr>
<tr>
<td><code>repository.clustering.id</code></td>
<td>Since Nuxeo 7.3. The cluster node id for this Nuxeo instance. The id must be an integer for all databases, unless you are using Oracle which accepts a string (See <a href="https://jira.nuxeo.com/browse/NXP-17180">NXP-17180</a>).</td>
<td></td>
<td>Since Nuxeo 7.3</td>
</tr>
<tr>
<td><code>repository.clustering.delay</code></td>
<td>When clustering is activated, defines the delay during which invalidations don&#x27;t need to be processed (expressed in milliseconds).</td>
<td>1000</td>
<td></td>
</tr>
<tr>
<td><code>repository.clustering.invalidation</code></td>
<td>Allows the configuration of VCS cluster invalidations. The value <code>default</code> uses VCS. Since Nuxeo 8.1 you can use <code>redis</code> to specify Redis-based invalidations.</td>
<td>default</td>
<td></td>
</tr>
<tr>
<td><code>repository.binary.store</code></td>
<td>Defines the folder where binaries are stored. Useful when using clustering or to change the location of binaries to another location.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.core.binarymanager</code></td>
<td>Custom class for the Binary Manager, to replace the default file-base storage.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.core.binarymanager_key</code></td>
<td>Since Nuxeo 6.0. Key configuration for the binary manager, if applicable.</td>
<td></td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>nuxeo.templates.parsing.extensions</code></td>
<td>Deprecated since Nuxeo 5.6. Files extensions being parsed for parameters replacement when copying templates.</td>
<td>xml,properties</td>
<td>Deprecated since Nuxeo 5.6</td>
</tr>
<tr>
<td><code>nuxeo.plaintext_parsing_extensions</code></td>
<td>Since Nuxeo 5.6. Files extensions being parsed for parameters replacement when copying templates.</td>
<td>xml,properties</td>
<td>Since Nuxeo 5.6</td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.jboss.configuration</code></td>
<td>JBoss configuration to use (<code>default</code>, <code>minimal</code>, <code>all</code>, ...)<br> Pay attention to the fact that this won&#x27;t apply to templates defining their own <code>_template_.target</code> value (for instance, &quot;default&quot; template sets <code>default.target=server/default/deploy</code> without being aware of <code>org.nuxeo.ecm.jboss.configuration</code> value).</td>
<td>default</td>
<td></td>
</tr>
<tr>
<td><code>zip.entry.encoding</code></td>
<td>Choose how to encode filename when exporting documents to zip in the worklist.<br> Since Nuxeo 7.1, the ZIP entries names are encoded in UTF8 by default. If you want to get the old behavior back (having entry name encoded in ascii), use <code>zip.entry.encoding=ascii</code>.</td>
<td></td>
<td>Modified since Nuxeo 7.1</td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.platform.liveedit.autoversioning</code></td>
<td></td>
<td>none,minor,major</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.wizard.done</code></td>
<td>If set to false, will start a setup wizard before starting Nuxeo.</td>
<td>true or false depending on the package</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.http.proxy.host</code></td>
<td>HTTP proxy host.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.http.proxy.port</code></td>
<td>HTTP proxy port.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.http.proxy.login</code></td>
<td>HTTP proxy login.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.http.proxy.password</code></td>
<td>HTTP proxy password.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.http.proxy.ntlm.host</code></td>
<td>NT Lan Manager (NTLM) Proxy. Host name of the Windows machine running the Nuxeo server.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.http.proxy.ntlm.domain</code></td>
<td>NT Lan Manager (NTLM) Proxy. Domain name to authenticate against.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.http.proxy.pac.url</code></td>
<td>Since Nuxeo 5.9.3. Proxy auto-config (PAC) file URL.</td>
<td></td>
<td>Since Nuxeo 5.9.3</td>
</tr>
<tr>
<td><code>facelets.REFRESH_PERIOD</code></td>
<td>Indicates to the compiler the number of seconds to wait between subsequent checks for changes in modified JSF facelets in a running application. Useful for facelet debugging.<br> To disable this compiler check use a value of -1 which is a recommended value for production deployments as compiler checks have an impact on application performance.<br> Since Nuxeo 5.6, the parameter <code>undefined</code> should be used instead as it forces this parameter to value &quot;2&quot;.</td>
<td>-1</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.db.transactiontimeout</code></td>
<td>Database transaction timeout in seconds (available for Tomcat server only)</td>
<td>300</td>
<td></td>
</tr>
<tr>
<td><code>server.status.key</code></td>
<td>Secure key for connecting to server status monitoring servlet. It is randomly generated if not set.<br> It is also used by default for sensitive configuration data encryption, see <code>server.crypt.secretkey</code>.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>session.timeout</code></td>
<td>Session timeout (see <a href="https://www.google.com/search?q=web.xml+session-timeout">web.xml session-timeout</a>).</td>
<td>60</td>
<td></td>
</tr>
<tr>
<td><code>session.config.tracking.mode.cookie</code></td>
<td>Session tracking mode.<br> If <code>true</code>, prevents Tomcat from appending the <code>jsessionid</code> parameter to the URLs, for example a file download URL. Yet, cookies need to be enabled in the browser.<br> Otherwise, the <code>jsessionid</code> parameter might be appended to some URLs, for instance when sharing a document permalink to an anonymous user or when clearing the browser&#x27;s cookies. Yet, cookies don&#x27;t need to be enabled in the browser.</td>
<td><code>false</code></td>
<td>Since Nuxeo 9.10-HF12</td>
</tr>
<tr>
<td><code>nuxeo.updatecenter.disabled</code></td>
<td>Disables the Update Center feature.</td>
<td>false (unset)</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.big.file.size.limit</code></td>
<td>Redirects onto the big file download URL if size exceeds limit.</td>
<td>5Mi (unset)</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.ecm.platform.ui.web.auth</code><br> <code>.NuxeoAuthenticationFilter.isLoginNotSynchronized</code></td>
<td>Disables login synchronization.</td>
<td>false (unset)</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.wizard.packages.url</code></td>
<td>Defines the base URL used by the Setup Wizard to get the packages.xml file describing the available software packages options.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.wizard.skippedpages</code></td>
<td>Comma separated list of pages that should be skipped inside the wizard.</td>
<td>null</td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.jsf. numberOfConversationsInSession</code></td>
<td>Since Nuxeo 5.7.2, Parameter to control the number of conversation states that are saved in session. Each conversation holds a number of view states that is defined by <code>nuxeo.jsf.numberOfViewsInSession</code></td>
<td>4</td>
<td>Since Nuxeo 5.7.2</td>
</tr>
<tr>
<td><code>nuxeo.jsf.numberOfViewsInSession</code></td>
<td>Since Nuxeo 5.7.2 (5.6-HF20) Parameter to control the JSF init parameter <code>com.sun.faces.numberOfViewsInSession</code></td>
<td>4</td>
<td>Since Nuxeo 5.7.2</td>
</tr>
<tr>
<td><code>nuxeo.jsf.numberOfLogicalViews</code></td>
<td>Since Nuxeo 5.7.2 (5.6-HF20) Parameter to control the JSF init parameter <code>com.sun.faces.numberOfLogicalViews</code></td>
<td>4</td>
<td>Since Nuxeo 5.7.2</td>
</tr>
<tr>
<td><code>nuxeo.jsf.tmp.dir</code></td>
<td>Since Nuxeo 6.0. Faces Servlet multi-part config: an absolute path to a directory on the file system. The location attribute does <strong>not</strong> support a path relative to the application context. This location is used to store files temporarily while the parts are processed or when the size of the file exceeds the specified <code>fileSizeThreshold</code> setting. The default location is &quot;&quot;.</td>
<td><code>nuxeo.tmp.dir</code> (unset)</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>nuxeo.jsf.maxFileSize</code></td>
<td>Since Nuxeo 6.0. Faces Servlet multi-part config: the maximum size allowed for uploaded files, in bytes. The default size is unlimited.</td>
<td>-1 (unlimited) (unset)</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>nuxeo.jsf.maxRequestSize</code></td>
<td>Since Nuxeo 6.0. Faces Servlet multi-part config: the maximum size allowed for a <code>multipart/form-data</code> request, in bytes. The default size is unlimited.</td>
<td>-1 (unlimited) (unset)</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>nuxeo.jsf.fileSizeThreshold</code></td>
<td>Since Nuxeo 6.0. Faces Servlet multi-part config: The file size in bytes after which the file will be temporarily stored on disk. The default size is 0 bytes.</td>
<td>0 (unset)</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>nuxeo.vcs.use-nulls-last-on-desc</code></td>
<td>Since Nuxeo 5.8. Ask the database to use &quot;NULLS LAST&quot; when sorting DESC. True by default to get the same result order between different databases.<br> Also turning this option to false enable PostgreSQL and Oracle to use an index on the sorted column which can be huge performance improvement.</td>
<td>true (unset)</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>org.nuxeo.connect.connector.cache.duration</code></td>
<td>Since Nuxeo 5.6. Nuxeo Packages list cache (in minutes).</td>
<td>60min (5min for Studio packages)</td>
<td>Since Nuxeo 5.6</td>
</tr>
<tr>
<td><code>org.nuxeo.connect.server.reachable</code></td>
<td>Since Nuxeo 5.7. Launcher online/offline mode for connections to Nuxeo Connect.</td>
<td>true</td>
<td>Since Nuxeo 5.7</td>
</tr>
<tr>
<td><code>org.nuxeo.connect.url</code></td>
<td>Nuxeo Connect URL.</td>
<td><a href="https://connect.nuxeo.com/nuxeo/site/">https://connect.nuxeo.com/nuxeo/site/</a></td>
<td></td>
</tr>
<tr>
<td><code>nuxeo.automation.properties.multiline.escape</code></td>
<td>Enable/Disable multi-line strings escaped with a trailing \ when using <code>Document.Update</code> or <code>Workflow.SetWorkflowVariables</code> Automation operations.</td>
<td>false</td>
<td></td>
</tr>
<tr>
<td><code>org.nuxeo.cmis.joins</code></td>
<td>Since Nuxeo 6.0. When true, CMISQL JOINs are allowed if VCS is used.</td>
<td>false</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>org.nuxeo.cmis.proxies</code></td>
<td>If false, proxies are not visible through CMIS. Cannot be <code>true</code> if <code>org.nuxeo.cmis.joins</code> is <code>true</code>.</td>
<td>true</td>
<td>Since Nuxeo 7.10-HF08 and Nuxeo 8.3</td>
</tr>
<tr>
<td><code>org.nuxeo.cmis.enableComplexProperties</code></td>
<td>Since Nuxeo 7.1. When true, complex properties are exposed as JSON-encoded strings.</td>
<td>false</td>
<td>Since Nuxeo 7.1</td>
</tr>
<tr>
<td><code>nuxeo.security.allowNegativeACL</code></td>
<td>Since Nuxeo 6.0. When true, enables adding negative ACL (deny permissions) in the UI, otherwise only grant permissions are available.</td>
<td>false</td>
<td>Since Nuxeo 6.0</td>
</tr>
<tr>
<td><code>audit.elasticsearch.enabled</code></td>
<td>Since Nuxeo 7.3. See Disabling Elasticsearch for Audit Logs.<br> Defaults to false on server upgrade, true on new install.</td>
<td>false | true</td>
<td>Since Nuxeo 7.3</td>
</tr>
<tr>
<td><code>audit.elasticsearch.indexName</code></td>
<td>Name of the Elasticsearch index for audit logs.</td>
<td><code>${elasticsearch.indexName}</code>-audit</td>
<td>Since Nuxeo 7.10</td>
</tr>
<tr>
<td><code>seqgen.elasticsearch.indexName</code></td>
<td>Name of the Elasticsearch index for the uid sequencer.</td>
<td><code>${elasticsearch.indexName}</code>-uidgen</td>
<td>Since Nuxeo 7.10</td>
</tr>
<tr>
<td><code>audit.elasticsearch.migration</code></td>
<td>Since Nuxeo 7.3. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_admindoc_710_elasticsearch-setup_index">Triggering SQL to Elasticsearch Audit Logs Migration</a></td>
<td>false</td>
<td>Since Nuxeo 7.3</td>
</tr>
<tr>
<td><code>audit.elasticsearch.migration.batchSize</code></td>
<td>Since Nuxeo 7.3. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_admindoc_710_elasticsearch-setup_index">Triggering SQL to Elasticsearch Audit Logs Migration</a></td>
<td>1000</td>
<td>Since Nuxeo 7.3</td>
</tr>
<tr>
<td><code>elasticsearch.httpReadOnly.baseUrl</code></td>
<td>Required when using a standalone Elasticsearch instance. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_elasticsearch-passthrough_index">Elasticsearch Passthrough</a></td>
<td><a href="http://localhost:9200/">http://localhost:9200/</a></td>
<td>Since Nuxeo 7.10</td>
</tr>
<tr>
<td><code>org.nuxeo.cmis.elasticsearch</code></td>
<td>Since Nuxeo 7.2. To send the CMISQL queries to Elasticsearch, set to true.</td>
<td>false</td>
<td>Since Nuxeo 7.2</td>
</tr>
<tr>
<td><code>nuxeo.redis.enabled</code></td>
<td>Set to true to activate Redis.</td>
<td>false</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.redis.host</code></td>
<td></td>
<td>redishost</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.redis.port</code></td>
<td></td>
<td>6379</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.redis.password</code></td>
<td></td>
<td></td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.redis.database</code></td>
<td></td>
<td>0</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.redis.timeout</code></td>
<td></td>
<td>2000</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.redis.maxTotal</code></td>
<td>The maximum size of the Redis connections pool.</td>
<td>16</td>
<td>Since Nuxeo 8.2</td>
</tr>
<tr>
<td><code>nuxeo.redis.maxIdle</code></td>
<td>The maximum number of Redis idle connections in the pool.</td>
<td>8</td>
<td>Since Nuxeo 8.2</td>
</tr>
<tr>
<td><code>nuxeo.redis.prefix</code></td>
<td>This allows you to use a single Redis server between several Nuxeo cluster installations by having a different prefix for each cluster. See the page <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_redis-configuration_index">Redis Configuration</a> for more details.</td>
<td>nuxeo:</td>
<td>Since Nuxeo 5.8</td>
</tr>
<tr>
<td><code>nuxeo.routing.enforceGlobalVariablesAssignmentCheck</code></td>
<td>Enforce workflow global variable assignment check. See <a href="https://jira.nuxeo.com/browse/NXP-26630">NXP-26630</a> for more details.</td>
<td>false</td>
<td>Only for Nuxeo 8.10 (since HF43) and 9.10 (since HF38)</td>
</tr>
<tr>
<td><code>server.crypt.secretkey</code></td>
<td>Custom secret key used for sensitive configuration data encryption. It takes either a raw value or an URL (e.g. file:///path/to/secretkey or <a href="http://some.online.file.com">http://some.online.file.com</a>).</td>
<td><code>${server.status.key}</code></td>
<td>Since Nuxeo 7.4</td>
</tr>
<tr>
<td><code>server.crypt.keystore.path</code></td>
<td>Path to the keystore to use for sensitive configuration data encryption.</td>
<td><code>${javax.net.ssl.keyStore}</code></td>
<td>Since Nuxeo 7.4</td>
</tr>
<tr>
<td><code>server.crypt.keystore.pass</code></td>
<td>The password used to protect the integrity of the keystore contents.</td>
<td><code>${javax.net.ssl.keyStorePassword:=&quot;changeit&quot;}</code></td>
<td>Since Nuxeo 7.4</td>
</tr>
<tr>
<td><code>server.crypt.keyalias</code></td>
<td>The alias prefix where to retrieve the secret key from the keystore. It is automatically suffixed with the algorithm (&quot;AES&quot; or &quot;DES&quot;).</td>
<td></td>
<td>Since Nuxeo 7.4</td>
</tr>
<tr>
<td><code>nuxeo.virtual.host</code></td>
<td>This parameter can be used to replace the nuxeo-virtual-host request header (usually when using HTTPS) when it is not possible to set it at the reverse-proxy level.<br> The use of the header is still preferred as the parameter forces your Nuxeo instance to be accessible from one URL only.<br> Example: <a href="https://my.nuxeo.com/">https://my.nuxeo.com/</a></td>
<td></td>
<td>Since Nuxeo 7.4</td>
</tr>
<tr>
<td><code>elasticsearch.enabled</code></td>
<td>Switch to enable/disable Elasticsearch usage</td>
<td><code>true</code></td>
<td>Since 6.0</td>
</tr>
<tr>
<td><code>elasticsearch.client</code></td>
<td>Choose between TransportClient and RestClient protocols</td>
<td><code>TransportClient</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>elasticsearch.indexName</code></td>
<td>Name of the Elasticsearch index for the default document repository</td>
<td><code>nuxeo</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.addressList</code></td>
<td>For TransportClient protocol a comma separated list of Elasticsearch node <code>host:port</code>. For RestClient protocol a comma separated list of URL. If empty an in JVM embedded Elasticsearch node is used, the embedded node is only for testing and it is not supported for production.</td>
<td></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.clusterName</code></td>
<td>Name of the Elasticsearch cluster to join when using a TranportClient protocol</td>
<td><code>nuxeoCluster</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.indexNumberOfReplicas</code></td>
<td>Number of replicas (not for local node)</td>
<td><code>1</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.indexNumberOfShards</code></td>
<td>Number of shards (not for local node)</td>
<td><code>5</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.nodeName</code></td>
<td>Name of the local node</td>
<td><code>nuxeoNode</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.httpEnabled</code></td>
<td>Does the local node accept HTTP request on port 9200</td>
<td><code>false</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.override.pageproviders</code></td>
<td>Comma separated list of CorePageProvider names to supersede by Elasticsearch</td>
<td><code>default_search,DEFAULT_DOCUMENT_SUGGESTION</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.reindex.bucketReadSize</code></td>
<td>Reindexing option, number of documents to process per worker</td>
<td><code>500</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.reindex.bucketWriteSize</code></td>
<td>Reindexing option, number of documents to submit to Elasticsearch per bulk command</td>
<td><code>100</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.indexing.maxThreads</code></td>
<td>Maximum size of the indexing thread pool</td>
<td><code>4</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.indexing.clearCompletedAfterSeconds</code></td>
<td>Time to keep the completed indexing worker states</td>
<td><code>90</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.adminCenter.displayClusterInfo</code></td>
<td>Display Elasticsearch cluster and nodes information in the admin center @since 6.0-HF06, always true for embedded mode</td>
<td><code>false</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.reindex.onStartup</code></td>
<td>Reindex the repository content on startup if the index is empty</td>
<td><code>false</code></td>
<td></td>
</tr>
<tr>
<td><code>elasticsearch.restClient.connectionTimeoutMs</code></td>
<td>A timeout in milliseconds until a connection is established</td>
<td><code>30000</code></td>
<td>Since 9.10</td>
</tr>
<tr>
<td><code>elasticsearch.restClient.socketTimeoutMs</code></td>
<td>A maximum period, in milliseconds, of inactivity between two consecutive data packets</td>
<td><code>20000</code></td>
<td>Since 9.10</td>
</tr>
<tr>
<td><code>elasticsearch.restClient.username</code></td>
<td>A username for client basic authentication</td>
<td></td>
<td>Since 9.10-HF01</td>
</tr>
<tr>
<td><code>elasticsearch.restClient.password</code></td>
<td>A password for client basic authentication</td>
<td></td>
<td>Since 9.10-HF01</td>
</tr>
<tr>
<td><code>elasticsearch.restClient.keystorePath</code></td>
<td>A path to a valid keystore</td>
<td></td>
<td>Since 9.10-HF01</td>
</tr>
<tr>
<td><code>elasticsearch.restClient.keystorePassword</code></td>
<td>The keystore password</td>
<td></td>
<td>Since 9.10-HF01</td>
</tr>
<tr>
<td><code>nuxeo.directory.type</code></td>
<td>Type of directory, used for LDAP or multi-directory configuration. Possible values are <code>default</code>, <code>ldap</code>, <code>multi</code>.</td>
<td><code>default</code></td>
<td>Since 6.0</td>
</tr>
<tr>
<td><code>nuxeo.user.anonymous.enable</code></td>
<td>When LDAP is enabled and this parameter is set to <code>true</code>, allows anonymous login with <code>Guest</code> user</td>
<td><code>false</code></td>
<td>Since 6.0</td>
</tr>
<tr>
<td><code>nuxeo.user.emergency.enable</code></td>
<td>When LDAP is enabled and this parameter is set to <code>true</code>, declares an emergency user to connect to Nuxeo in case of LDAP issues</td>
<td><code>false</code></td>
<td>Since 6.0</td>
</tr>
<tr>
<td><code>nuxeo.user.emergency.username</code></td>
<td>The username of emergency user when <code>nuxeo.user.emergency.enable</code> is set to <code>true</code></td>
<td><code>MyAdministrator</code></td>
<td>Since 6.0</td>
</tr>
<tr>
<td><code>nuxeo.user.emergency.password</code></td>
<td>The password of emergency user when <code>nuxeo.user.emergency.enable</code> is set to <code>true</code></td>
<td><code>secret</code></td>
<td>Since 6.0</td>
</tr>
<tr>
<td><code>nuxeo.user.emergency.firstname</code></td>
<td>The firstname of emergency user when <code>nuxeo.user.emergency.enable</code> is set to <code>true</code></td>
<td></td>
<td>Since 6.0</td>
</tr>
<tr>
<td><code>nuxeo.user.emergency.lastname</code></td>
<td>The lastname of emergency user when <code>nuxeo.user.emergency.enable</code> is set to <code>true</code></td>
<td></td>
<td>Since 6.0</td>
</tr>
<tr>
<td><code>nuxeo.picture.migration.enabled</code></td>
<td>When set to <code>false</code> allows to disable the picture migration that is run on startup and that can be slow on big volume.</td>
<td><code>true</code></td>
<td>Since 8.10</td>
</tr>
<tr>
<td><code>nuxeo.dbs.cache.enabled</code></td>
<td>Whether or not the cache is enabled</td>
<td><code>true</code></td>
<td>Since 8.10-HF01</td>
</tr>
<tr>
<td><code>nuxeo.dbs.cache.concurrencyLevel</code></td>
<td>Guava cache parameter: Guides the allowed concurrency among update operations. Used as a hint for internal sizing. The table is internally partitioned to try to permit the indicated number of concurrent updates without contention. Because assignment of entries to these partitions is not necessarily uniform, the actual concurrency observed may vary. Ideally, you should choose a value to accommodate as many threads as will ever concurrently modify the table. Using a significantly higher value than you need can waste space and time, and a significantly lower value can lead to thread contention. But overestimates and underestimates within an order of magnitude do not usually have much noticeable impact. A value of one permits only one thread to modify the cache at a time, but since read operations and cache loading computations can proceed concurrently, this still yields higher concurrency than full synchronization.</td>
<td><code>10</code></td>
<td>Since 8.10-HF01</td>
</tr>
<tr>
<td><code>nuxeo.dbs.cache.maxSize</code></td>
<td>The maximum size of DBS cache</td>
<td><code>1000</code></td>
<td>Since 8.10-HF01</td>
</tr>
<tr>
<td><code>nuxeo.dbs.cache.ttl</code></td>
<td>The expire after write value in minutes</td>
<td><code>10</code></td>
<td>Since 8.10-HF01</td>
</tr>
<tr>
<td><code>kafka.enabled</code></td>
<td>Switch the default Stream configuration to Apache Kafka</td>
<td><code>false</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.zkServers</code></td>
<td>host:port comma separated list of Kafka Zookeepers</td>
<td><code>localhost:2181</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.bootstrap.servers</code></td>
<td>host:port comma separated list of Kafka Brokers</td>
<td><code>localhost:9092</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.topicPrefix</code></td>
<td>The prefix applied to any Kafka Topic</td>
<td><code>nuxeo-</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.request.timeout.ms</code></td>
<td>Maximum time to wait for a response</td>
<td><code>65000</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.max.poll.interval.ms</code></td>
<td>Maximum delay between poll invocation</td>
<td><code>60000</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.max.poll.records</code></td>
<td>Maximum number of records to read per poll</td>
<td><code>2</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.session.timeout.ms</code></td>
<td>Timeout used to detect worker failures</td>
<td><code>50000</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.heartbeat.interval.ms</code></td>
<td>Heartbeat interval</td>
<td><code>2000</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>kafka.sasl.enabled</code></td>
<td>Enable SASL authentication to communicate with Kafka brokers</td>
<td><code>false</code></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.security.protocol</code></td>
<td>When using SASL authentication, choose the protocol to communicate with brokers, valid values are: PLAINTEXT, SSL, SASL_PLAINTEXT, SASL_SSL</td>
<td><code>SASL_PLAINTEXT</code></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.sasl.mechanism</code></td>
<td>SASL mechanism used for client connections</td>
<td><code>SCRAM-SHA-256</code></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.sasl.jaas.config</code></td>
<td>JAAS login context parameters for SASL connections in the format used by JAAS configuration files. See <a href="https://kafka.apache.org/documentation/#security_sasl_scram_clientconfig">Kafka documentation for more information</a>.</td>
<td></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.ssl</code></td>
<td>Use SSL to communicate with Kafka Broker</td>
<td><code>false</code></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.truststore.path</code></td>
<td>The location of the trust store file, empty path means no truststore</td>
<td></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.truststore.type</code></td>
<td>The file format of the trust store file</td>
<td><code>JKS</code></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.truststore.password</code></td>
<td>The password for the trust store file. If a password is not set access to the truststore is still available, but integrity checking is disabled</td>
<td></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.keystore.path</code></td>
<td>The location of the key store file used by the client for two-way authentication, empty value means no keystore</td>
<td></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.keystore.type</code></td>
<td>The file format of the key store file</td>
<td><code>JKS</code></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>kafka.keystore.password</code></td>
<td>The store password for the key store file</td>
<td></td>
<td>Since 10.3/9.10-HF22</td>
</tr>
<tr>
<td><code>nuxeo.stream.chronicle.dir</code></td>
<td>The directory where Chronicle Queue files are stored.</td>
<td><code>${nuxeo.data.dir}/data/stream</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>nuxeo.stream.chronicle.retention.duration</code></td>
<td>Default retention for Chronicle Queue Log, default to 4 days.</td>
<td><code>4d</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>nuxeo.stream.audit.enabled</code></td>
<td>Enable the Nuxeo Stream Audit Writer implementation</td>
<td><code>true</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>nuxeo.stream.audit.log.config</code></td>
<td>The Log configuration to use for the Stream Audit Writer</td>
<td><code>audit</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>nuxeo.stream.audit.batch.size</code></td>
<td>The entries batch size to submit the the audit backend</td>
<td><code>25</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>nuxeo.stream.audit.batch.threshold.ms</code></td>
<td>Do not wait more than this threshold if the batch is not full</td>
<td><code>500</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>nuxeo.stream.work.enabled</code></td>
<td>Supersed the default WorkManager with the Sream WorkManager</td>
<td><code>false</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>nuxeo.stream.work.log.config</code></td>
<td>The Log configuration to use for the Stream WorkManager</td>
<td><code>work</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>nuxeo.stream.work.over.provisioning.factor</code></td>
<td>The factor to use on the Work Thread pool size to get the number of Log partition.</td>
<td><code>3</code></td>
<td>Since 9.3</td>
</tr>
<tr>
<td><code>org.nuxeo.runtime.reload_strategy</code></td>
<td>The strategy to use when hot reloading Nuxeo Server.<br> There&#x27;re two possible values, changing slightly the before/after reload logic: <ul><li><code>standby</code>: components are stopped, new/former components are deployed/undeployed, components are started</li> <li><code>restart</code>: components are stopped, then de-activated, new/former components are deployed/undeployed, components are activated, then started</li></ul></td>
<td><code>standby</code></td>
<td>Since 9.2</td>
</tr>
</tbody>
</table>

**Related content**

- [Setup Best Practices](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_setup-best-practices_index)
- [Nuxeo Clustering Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-clustering-configuration_index)
