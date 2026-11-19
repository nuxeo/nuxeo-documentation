---
"ft:title": "Upgrade to 5.4 and JBoss 5"
"ft:originId": "nuxeo_nxdoc_1010_upgrade-to-54-and-jboss-5_index"
---
<!-- source: nxdoc\1010\upgrade-to-54-and-jboss-5\index.html -->

During the migration from JBoss 4.2 to 5.1 we had to do some small changes in Nuxeo bundles.

You will have to do the same for your custom bundles.

Nevertheless, the needed changes are very small and it should only take a few minutes (it should be really quick when you don't have 200 bundles and you know what to do).

## Impact on sources and resources

### Web resources

Bundles contribution resources to the WAR used to have these resources stored in: `src/main/resources/nuxeo.war`.

This does break JBoss 5 deployment, because it tries to deploy the `nuxeo.war` as a nested WAR, but it fails (because the WAR is not complete and because there are several bundles containing the same `nuxeo.war`).

Rather than changing JBoss deployer config we chose to change our packaging to avoid the problem.

The solution is simple: `nuxeo.war` tree should not be at root of the JAR.

Sample directory structure:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before (Jboss 4.2)</th>
<th>After (Jboss 5.1)</th>
</tr>
</thead>
<tbody>
<tr>
<td>. `-- src `-- main |-- java `-- resources |-- META-INF |-- nuxeo.war | `-- my_page.xhtml `-- OSGI-INF</td>
<td>. `-- src `-- main |-- java `-- resources |-- META-INF |-- OSGI-INF `-- web `-- nuxeo.war `-- my_page.xhtml</td>
</tr>
</tbody>
</table>

This implies a small change in the deployment-fragment:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before (Jboss 4.2)</th>
<th>After (Jboss 5.1)</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>&lt;install&gt;
    &lt;unzip from=&quot;${bundle.fileName}&quot; to=&quot;/&quot; &gt;
    &lt;include&gt;nuxeo.war/**&lt;/include&gt;
    &lt;/unzip&gt;
    &lt;/install&gt;</code></td>
<td><code>&lt;install&gt;
 &lt;unzip from=&quot;${bundle.fileName}&quot; to=&quot;/&quot; prefix=&quot;web&quot;&gt;
 &lt;include&gt;web/nuxeo.war/**&lt;/include&gt;
 &lt;/unzip&gt;
 &lt;/install&gt;</code></td>
</tr>
</tbody>
</table>

If this is not done, or if there is still a "nuxeo.war" directory present in your jar, you will get an exception like:

```
DEPLOYMENTS IN ERROR:
  Deployment "vfsfile:/opt/jboss/server/default/deploy/nuxeo.ear/" is in error due to the following reason(s):
java.lang.IllegalStateException: jboss.web.deployment:war=/nuxeo is already installed.
```

### Module declaration

From within the deployment fragment you can declare contributions to the application.xml. Be sure that if you declare your module as a EJB module it does really contains EJB3.

```
<extension target="application#MODULE">
 <module>
 <ejb>${bundle.fileName}</ejb>
 </module>
 </extension>
```

Otherwise, you should remove the contribution to `application.xml` (the Java declaration is not needed and will in fact be ignored by the pre-deployer).

Typical deprecated contribution:

```
<extension target="application#MODULE">
 <module>
 <java>${bundle.fileName}</java>
 </module>
 </extension>
```

### Web services binding

The previous versions of Nuxeo were using SUN-JAX-WS (Metro) to handle WebService deployment. In order to avoid having to modify default JBoss 5.1/EAP 5.0.1 config, we now support to deploy on JBoss native stack (JBoss WS).

This involves doing some small changes in the way the WebService are implemented and deployed.

#### No more EJB3

Because of some limitation of the JBossWS EJB3 deployer we can not deploy WebServices on top of EJB3 if we want to keep endpoint URLs consistent. So this simply means you should remove the @Stateless annotation in the Beans providing WebService.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before (Jboss 4.2)</th>
<th>After (Jboss 5)</th>
</tr>
</thead>
<tbody>
<tr>
<td>@Local(WSAuditLocal.class) @Stateless @Remote(WSAudit.class) @WebService(name = &quot;WSAuditInterface&quot;, serviceName = &quot;WSAuditService&quot;) @SOAPBinding(style = Style.DOCUMENT) public class WSAuditBean extends AbstractNuxeoWebService implements</td>
<td>@Local(WSAuditLocal.class) @Remote(WSAudit.class) @WebService(name = &quot;WSAuditInterface&quot;, serviceName = &quot;WSAuditService&quot;) @SOAPBinding(style = Style.DOCUMENT) public class WSAuditBean extends AbstractNuxeoWebService implements</td>
</tr>
</tbody>
</table>

#### SUN-JAX-WS vs JBossWS binding

Both WS framework need to have a declaration for endpoints, but they (of course) don't use the same way to do it. Basically, SUN-JAX-WS uses a dedicated `sun-jax-ws.xml` file and JBossWS uses the `web.xml`.

The Nuxeo template system are configured so that you can declare both bindings in your bundle and Nuxeo will deploy the right one depending on the target deployment host.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>JBossWS binding</th>
<th>SUN-JAX-WS binding</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>&lt;!- JBossWS Native EndPoint Declaration -&gt;</code> <code>&lt;extension target=&quot;web#JBOSSWS&quot;&gt;</code> <code>&lt;servlet&gt;</code> <code>&lt;description&gt;NuxeoAudit WS EndPoint&lt;/description&gt;</code> <code>&lt;display-name&gt;NuxeoAudit EndPoint&lt;/display-name&gt;</code> <code>&lt;servlet-name&gt;NuxeoAuditEndPoint&lt;/servlet-name&gt;</code> <code>&lt;servlet-class&gt;org.nuxeo.ecm.platform.audit.ws.WSAuditBean&lt;/servlet-class&gt;</code> <code>&lt;/servlet&gt;</code> <code>&lt;servlet-mapping&gt;</code> <code>&lt;servlet-name&gt;NuxeoAuditEndPoint&lt;/servlet-name&gt;</code> <code>&lt;url-pattern&gt;/webservices/nuxeoaudit&lt;/url-pattern&gt;</code> <code>&lt;/servlet-mapping&gt;</code> <code>&lt;/extension&gt;</code> NB: Yes, you declare you Bean as a servlet even if it does not implement the needed interface!</td>
<td><code>&lt;!SUN JAXWS / Metro EndPoint Declaration&gt;</code> <code>&lt;extension target=&quot;jaxws#ENDPOINT&quot;&gt;</code> <code>&lt;endpoint name=&quot;nuxeoaudit&quot;</code> <code>implementation=&quot;org.nuxeo.ecm.platform.audit.ws.WSAuditBean&quot;</code> <code>url-pattern=&quot;/webservices/nuxeoaudit&quot; /&gt;</code> <code>&lt;/extension&gt;</code></td>
</tr>
</tbody>
</table>

### Requirements declaration

In JBoss deployed, as it was already the case for tomcat deployment, the Require-Bundle is no longer used by the deployed and should be reserved for OSGi deployment.

The Nuxeo-Require should not longer be used either. `Nuxeo-RequiredBy` will be deprecated but should still be use to override XHTML pages.

In the JBoss 5 deployment (as it was the case in Tomcat), all the Nuxeo bundles are put in the classloader from the start, so there is no risk of ClassNotFound during the loading.

The only dependencies you have to worry about are Runtime dependencies (server availability, contribution override ...): all this should be managed by using the `<require>` tag in the XML contribution.

NB: the `Require-Bundle` is still used when Nuxeo is deployed on an OSGi container, because in this case the class loading issues remains.

### Other checks you may want to do

#### ejb-jar.xml files

Unless you know what you are doing, you should remove any `ejb-jar.xml` file from the META-INF folder.

#### Servlets and filters initialization

Servlets and Filters should not assume that when activated (call to init method by the servlet container) Nuxeo Runtime is ready. It won't be always the case.

So if you need to do some Nuxeo Runtime calls at init time, you should rely on the Framework initialization event, rather on the servlet container init.

#### EJB3 declaration

JBoss 5 is more strict on the JEE spec, so your EJB3 can not use the same Java interface for @Local and @Remote

#### Web.xml ordering

JBoss 5 validate the `web.xml` against the DTD and checks order on the tags.

The Nuxeo template is OK and respect the standard, so if you contribute your filters in the rights section and the servlets in the right sections there should be no problem.

But be aware that if you took some shortcuts and contributed several kind of objects (Filters, Servlets, Context-params) in side the same slot, it may have worked OK with JBoss 4 but it won't with JBoss 5.

#### CoreSession usage

In JBoss environment, CoreSession is delivred via DocumentManagerBean that is a Stateful Session Bean.

JEE spec does not allow concurrent calls on a SFSB : this applies to both JBoss 4 and JBoss 5.

But in the case of JBoss 5 the check is more strict and also prohibits reentrant calls from the same thread.

The typical use case if you create a DocumenModel and you have a Listener that will run and use the core session to do some work.

In JBoss 4 it runs without problem but in JBoss 5 this is detected as a concurrent call.

DocumentManagerBean and DocumentModel implementations have been modified to avoid that, but there are still cases where you may have the problem.

Typical unsafe code is taking the CoreSession via:

```
CoreInstance.getInstance().getSession(doc.getSessionId()).
```

This can be replaced by

```
doc.getCoreSession()
```

that contains the needed logic to detect the reentrant call and return the correct Session (Local or EJB) depending on the context.

So if you have errors like this one:

```
no concurrent calls on stateful bean 'jboss.j2ee:service=EJB3,name=DocumentManagerBean' (EJB3 4.3.13)
```

first check that you don't access the CoreSession from inside a Listener using the DocumentModel sessionId.

### Dependencies

Hibernate dependencies in Nuxeo's root `pom.xml` has changed. The core artifact for Hibernate is named `hibernate-core` now instead of `hibernate`. If you were using this dependency, you need to change from:

```
<dependency>
  <groupId>org.hibernate</groupId>
  <artifactId>hibernate</artifactId>
</dependency>
```

to:

```
<dependency>
  <groupId>org.hibernate</groupId>
  <artifactId>hibernate-core</artifactId>
</dependency>
```

## Impact on the Packaging

### Templates

Following structure changes in `nuxeo.ear`, templates structure has changed a little.

If you override a template, check the directories. For instance, here are the `default` template changes:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before (Jboss 4.2)</th>
<th>After (Jboss 5.1)</th>
</tr>
</thead>
<tbody>
<tr>
<td>. |-- config | |-- default-repository-config.xml | `-- sql.properties |-- datasources | |-- default-repository-ds.xml | `-- unified-nuxeo-ds.xml `-- nuxeo.defaults</td>
<td>. |-- nuxeo-ds.xml |-- nuxeo.defaults `-- nuxeo.ear |-- META-INF | `-- default-repository-ds.xml `-- config |-- default-repository-config.xml `-- sql.properties</td>
</tr>
</tbody>
</table>

As defined in `nuxeo.defaults` ("`default.target=server/default/deploy`"), the target directory of this template is now `server/default/deploy` instead of `server/default/deploy/nuxeo.ear`.

If you defined your own template, you only have to follow the `nuxeo.ear` structure:

- `default-repository-ds.xml` has moved from `nuxeo.ear/datasources/` to `nuxeo.ear/META-INF/`
- `unified-nuxeo-ds.xml` has moved to `nuxeo-ds.xml` and its content now includes mbeans declarations
- `nuxeo.ear/system/` has been renamed to `nuxeo.ear/bundles/`

### Assemblies

Deprecated compliance artifacts with old resources were removed.

`nuxeo-platform-ear` and `nuxeo-distribution-dm` now only contain:

```
nuxeo.ear/
|-- bundles
`-- lib
```

All resources files are generated from templates directories.

Also, the default EAR archives contain in `lib/` all third-party libraries from the dependency tree (only duplicates are removed). The filtering of provided libraries is done when building the server distribution (JBoss, Tomcat, ...).
