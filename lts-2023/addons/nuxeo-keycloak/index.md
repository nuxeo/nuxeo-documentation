---
"ft:title": "Nuxeo Keycloak"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2023"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-keycloak_index"
---
<!-- source: nxdoc\2023\nuxeo-keycloak\index.html -->

The [Nuxeo Keycloak package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-keycloak) allows you to integrate [Keycloak](https://www.keycloak.org/), an Open Source Identity and Access Management solution.

It is certified that Nuxeo works with Keycloak up to version 26.2.5.

!!! Tip
    See the [Nuxeo Keycloak Package README.md](https://github.com/nuxeo/nuxeo-lts/blob/2023/packages/nuxeo-keycloak-package/README.md) for a complete list of required and optional configuration parameters directly contributable via `nuxeo.conf`.


## Nuxeo/Keycloak Automation and REST API Status Code Specifications

Here are the status codes to expect depending on the plugins' order in the `Automation` and `RestAPI` specific authentication chains.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Chain order</th>
<th>Keycloak basic auth enabled</th>
<th>Provided credentials</th>
<th>Response status code</th>
</tr>
</thead>
<tbody>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>false</td>
<td>none</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>false</td>
<td>KO (nuxeo basic)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>false</td>
<td>OK (nuxeo basic)</td>
<td>200 - OK</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>false</td>
<td>KO (Keycloak bearer)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>false</td>
<td>OK (Keycloak bearer)</td>
<td>200 - OK</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>true</td>
<td>none</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>true</td>
<td>KO (nuxeo basic)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>true</td>
<td>OK (nuxeo basic)</td>
<td>200 - OK</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>true</td>
<td>KO (Keycloak basic)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>true</td>
<td>OK (Keycloak basic)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>true</td>
<td>KO (Keycloak bearer)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>AUTOMATION_BASIC_AUTH KEYCLOAK_AUTH</td>
<td>true</td>
<td>OK (Keycloak bearer)</td>
<td>200 - OK</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>false</td>
<td>none</td>
<td>302 - Redirect</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>false</td>
<td>KO (nuxeo basic)</td>
<td>302 - Redirect</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>false</td>
<td>OK (nuxeo basic)</td>
<td>200 - OK</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>false</td>
<td>KO (Keycloak bearer)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>false</td>
<td>OK (Keycloak bearer)</td>
<td>200 - ok</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>true</td>
<td>none</td>
<td>302 - Redirect</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>true</td>
<td>KO (nuxeo basic)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>true</td>
<td>OK (nuxeo basic)</td>
<td>200 - OK</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>true</td>
<td>KO (Keycloak basic)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>true</td>
<td>OK (Keycloak basic)</td>
<td>200 - OK</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>true</td>
<td>KO (Keycloak bearer)</td>
<td>401 - Unauthorized</td>
</tr>
<tr>
<td>KEYCLOAK_AUTH AUTOMATION_BASIC_AUTH</td>
<td>true</td>
<td>OK (Keycloak bearer)</td>
<td>200 - OK</td>
</tr>
</tbody>
</table>

## Sample Contribution to Change the Authentication Plugins' Order, Overriding the Keycloak Package’s Contribution

Here is a sample contribution allowing to put Keycloak first in the `Automation` and `RestAPI` specific chains. This would allow you to get the same response status codes as in the second half of the above table.

```
<component name="org.nuxeo.ecm.platform.login.keycloak.descriptor.override">
    <require>org.nuxeo.ecm.platform.login.keycloak.descriptor</require>

    <extension
      target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService"
      point="specificChains">
        <specificAuthenticationChain name="RestAPI">
            <urlPatterns>
                <url>(.*)/api/v.*</url>
            </urlPatterns>
            <replacementChain>
                <plugin>KEYCLOAK_AUTH</plugin>
                <plugin>AUTOMATION_BASIC_AUTH</plugin>
            </replacementChain>
        </specificAuthenticationChain>
    </extension>

    <extension
      target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService"
      point="specificChains">
        <specificAuthenticationChain name="Automation">
            <urlPatterns>
                <url>(.*)/automation.*</url>
            </urlPatterns>
            <replacementChain>
                <plugin>KEYCLOAK_AUTH</plugin>
                <plugin>AUTOMATION_BASIC_AUTH</plugin>
            </replacementChain>
        </specificAuthenticationChain>
    </extension>

</component>
```
