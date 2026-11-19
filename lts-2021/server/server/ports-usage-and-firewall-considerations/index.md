---
"ft:title": "Ports Usage and Firewall Considerations"
"ft:originId": "nuxeo_nxdoc_2021_ports-usage-and-firewall-considerations_index"
---
<!-- source: nxdoc\2021\ports-usage-and-firewall-considerations\index.html -->

## Changing the Default HTTP Port (8080)

Nuxeo applications run on the 8080 port by default. As it may be used by another application, you may need to change it. Add the parameters below if they are not already defined in the [nuxeo.conf file](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_configuration-parameters-index-nuxeoconf_index):

- `nuxeo.server.http.port=8180`
- `nuxeo.server.ajp.port=8109`
- `nuxeo.server.tomcat_admin.port=8105`

## Firewall Considerations

Firewalls don't like inactive connections that stay open. Most of them will drop the connection silently, which will generate errors on connections pools like database, AJP or LDAP. Here is some advice to prevent this.

### Firewall Between Apache and the Nuxeo Platform in AJP Mode

If you are using mod_proxy_ajp, you can activate a TCP keep alive to prevent persistent connections from being dropped. This requires the usage of mod_proxy options `keepalive=on` and `flushpackets=on`. You also need to configure the TCP keep alive delay using sysctl (`net.ipv4.TCP_keepalive_time`).

Refer to [mod_proxy](http://httpd.apache.org/docs/2.2/mod/mod_proxy.html) documentation for more information.

### Firewall Between the Nuxeo Platform and the Database

Database pool can try to reconnect on invalid connection ([NXP-7528](https://jira.nuxeo.com/browse/NXP-7528)) but it is better to enable the keep alive on your database. For instance using PostgreSQL, this can be achieved with the following options:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Option</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>tcp_keepalives_count</td>
<td>5</td>
<td>Maximum number of TCP keepalive retransmits.</td>
</tr>
<tr>
<td>tcp_keepalives_idle</td>
<td>60</td>
<td>Time between issuing TCP keepalives.</td>
</tr>
<tr>
<td>tcp_keepalives_interval</td>
<td>60</td>
<td>Time between TCP keepalive retransmits.</td>
</tr>
</tbody>
</table>

### Firewall Between the Nuxeo Platform and LDAP

Here, there are [no keep alive alternative](http://docs.oracle.com/javase/jndi/tutorial/ldap/connect/config.html). You can simply disable the LDAP connection pool in the directory configuration.

**Related Documentation**

- [HTTP and HTTPS Reverse-Proxy Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_http-and-https-reverse-proxy-configuration_index)
- [Database](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_database-configuration_index)
- [Using a LDAP Directory](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_using-a-ldap-directory_index)
