---
"ft:title": "Package Manifest"
"ft:originId": "nuxeo_nxdoc_2023_package-manifest_index"
---
<!-- source: nxdoc\2023\package-manifest\index.html -->

Let's look at a minimal example of package.xml file:

```
<package type="addon" name="nuxeo-package" version="1.0.0">
  <title>Nuxeo Package</title>
  <description>
    <p>Put here an HTML description of your Nuxeo Package.</p>
  </description>
  <target-platform>
     <name>lts</name>
     <version>[2021.1,2023)</version>
  </target-platform>
</package>
```

This is a minimal package manifest. It is defining a package nuxeo-package at version 1.0.0 and of type addon. The package can be installed on platforms from LTS 2021 (included) to LTS 2023 (excluded).

Also, the package title and description that should be used by the UI are specified by the `title` and `description` elements.

Let's look at the full version of the same package manifest:

```
<package type="addon" name="nuxeo-package" version="1.0.0">
  <title>Nuxeo Package</title>
  <description>
    <p>Put here an HTML description of your Nuxeo Package.</p>
  </description>
  <home-page>http://some.host.com/mypage</home-page>
  <vendor>Your Company</vendor>
  <require-terms-and-conditions-acceptance>false</require-terms-and-conditions-acceptance>
  <license>Apache License, Version 2.0</license>
  <license-url>http://www.apache.org/licenses/LICENSE-2.0</license-url>
  <target-platform>
     <name>lts</name>
     <version>[2021.1,2023)</version>
  </target-platform>
  <dependencies>
    <package>another-package:1.0.0:1.1.0</package>
  </dependencies>
  <optional-dependencies>
    <package>nuxeo-web-ui</package>
    <package>nuxeo-jsf-ui</package>
  </optional-dependencies>
  <conflicts>
    <package>a-conflicting-package:1.0.0:1.0.0</package>
  </conflicts>
  <provides>
    <package>an-embedded-package:1.0.0:1.0.0</package>
  </provides>
</package>
```

Here are the available fields (see the [PackageDefinition Javadoc](https://qa.nuxeo.org/jenkins/job/master/job/nuxeo-connect-master/site/nuxeo-connect-client/apidocs/org/nuxeo/connect/update/model/PackageDefinition.html) for a full description):

- `package type`: `studio`, `hotfix` or `addon`. The installation behavior may vary depending on the package type. For instance, the `mp-hotfix` command looks for `hotfix` packages and the `studio` packages have a special treatment in the Administration page and some specific packages dependency resolution rules.<br> See [org.nuxeo.connect.update.PackageType](https://qa.nuxeo.org/jenkins/job/master/job/nuxeo-connect-master/site/nuxeo-connect-client/apidocs/org/nuxeo/connect/update/PackageType.html).
- `package name`: Open field. The name is used to reference the package in `nuxeoctl`, in the Administration page and on [http://marketplace.nuxeo.com/](http://marketplace.nuxeo.com/), so it is recommended to use a lowercase dash-separated name.
- `package version`: Versions are in the form `major.minor.patch-classifier` with some "special" classifiers like "beta", "SNAPSHOT", etc.<br> See [org.nuxeo.connect.update.Version](https://qa.nuxeo.org/jenkins/job/master/job/nuxeo-connect-master/site/nuxeo-connect-client/apidocs/org/nuxeo/connect/update/Version.html).
- `title`: Open field.
- `description`: HTML field.
- `home-page`: The URL where more information can be found about this package.
- `vendor`: The vendor represent the entity providing and maintaining the package.
- `require-terms-and-conditions-acceptance`: True or False. Determines if the package install requires terms and conditions acceptance by the administrator.
- `license`: Open field: GPL, BSD, LGPL...
- `license-url`: If no URL is provided, then a `license.txt` file should be included in the package.
- `target-platform`: The name and version range of platforms on which this package can be installed.<br> See Target Platform section
- `platforms` (not recommended): The platform *name-version* patterns on which this package can be installed.<br> See Patterns (former way) section
- `dependencies`: The list of package dependencies.<br> See [org.nuxeo.connect.update.PackageDependency](https://qa.nuxeo.org/jenkins/job/master/job/nuxeo-connect-master/site/nuxeo-connect-client/apidocs/org/nuxeo/connect/update/PackageDependency.html).
- `optional-dependencies`: The list of package optional dependencies. Used for packages which use the conditional bundle installation.
- `conflicts`: The list of packages conflicting with the current package.
- `provides`: The list of packages useless if the current package is installed.

## Package Versions

Versions are in the form `major.minor.patch-classifier` with some "special" classifiers like "beta", "SNAPSHOT"... See [org.nuxeo.connect.update.Version](https://qa.nuxeo.org/jenkins/job/master/job/nuxeo-connect-master/site/nuxeo-connect-client/apidocs/org/nuxeo/connect/update/Version.html).

### Release vs SNAPSHOT

SNAPSHOT packages are overwritten without confirmation.

Release packages cannot be overwritten. They must be deleted before re-deploy (although not recommended).

### Versioning Policy

Versioning policy is free while it follows the pattern `major.minor.patch-classifier` described in [org.nuxeo.connect.update.Version](https://github.com/nuxeo/nuxeo-connect/blob/master/nuxeo-connect-client/src/main/java/org/nuxeo/connect/update/Version.java).

The Nuxeo policy is:

- major: increased on major changes (features, API...)
- minor: increased between Platform generations (7.x, 8.x...)
- patch: increased per release

For instance, Nuxeo would use:

- `1.0.0` for the first package release targeting Nuxeo `8.x`
- `1.0.1`, `1.0.2`... for the next packages targeting `8.x`
- `1.1.0` for the first package release targeting Nuxeo `9.x`
- `1.1.1`, `1.1.2`... for the next packages targeting `9.x`
- `1.2.0` for the first package release targeting Nuxeo `10.x`
- And in case of important code changes, respectively `2.0.0`, `2.1.0` and `2.2.0` for the next packages targeting `8.x`, `9.x` and `10.x`.

Maintenance branches are usually named `major.minor` or `major.minor_LTS`: for instance, `1.0`, `1.1` and `1.2` or `1.0_8.10`, `1.1_9.10` and `1.2_10.10`.

## Target Platform

The preferred way to define on which Nuxeo platform a package can be installed is the following:

```
  <target-platform>
    <name>[compatible distribution name]</name>
    <version>[range of compatible distribution versions]</version>
  </target-platform>
```

The compatible distribution name must refer to the `org.nuxeo.distribution.name` property of the Nuxeo platform.

The range of compatible distribution versions is defined using a *maven-like* version range syntax and refers to the `org.nuxeo.distribution.version` property of the Nuxeo platform.

### Constraints

Here are the constraints to be followed when defining the `<target-platform>` in your `package.xml`:

- Both `<name>` and `<version>` tags are **required** inside `<target-platform>`.
- The `<name>` is case sensitive and must be an **exact match** of the `org.nuxeo.distribution.name` property of the Nuxeo platform.
- The `<version>` syntax follows these rules:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Version Range</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr>
<td>1.0</td>
<td>x == 1.0</td>
</tr>
<tr>
<td>(,1.0]</td>
<td>x &lt;= 1.0</td>
</tr>
<tr>
<td>(,1.0)</td>
<td>x &lt; 1.0</td>
</tr>
<tr>
<td>[1.0]</td>
<td>x == 1.0</td>
</tr>
<tr>
<td>[1.0,)</td>
<td>x &gt;= 1.0</td>
</tr>
<tr>
<td>(1.0,)</td>
<td>x &gt; 1.0</td>
</tr>
<tr>
<td>(1.0,2.0)</td>
<td>1.0 &lt; x &lt; 2.0</td>
</tr>
<tr>
<td>[1.0,2.0]</td>
<td>1.0 &lt;= x &lt;= 2.0</td>
</tr>
</tbody>
</table>

- The `<version>` must refer to the `org.nuxeo.distribution.version` property of the Nuxeo platform.
- Only one range can be defined and **exclusion is not possible**. To achieve the same purpose, use the `<conflicts>` tag and/or do separate specific releases of your package.

### Patterns (Former Way)

Although it is not the recommended way, it is still possible to use the former `<platforms>` tag to declare pattern(s) matching the *[name]-[version]* couple of the targeted Nuxeo platforms:

```
  <platforms>
    <platform>server-11.10</platform>
    <platform>server-11.10-HF*</platform>
  </platforms>
```

!!! Note
    The new `<target-platform>` tag takes precedence on the former `<platforms>` tag if both are defined in the `package.xml`.


## Package Dependencies

Package dependencies, optional-dependencies, conflicts and provides are in the form `packageName[:[minVersion][:maxVersion]]`.<br> See [org.nuxeo.connect.update.PackageDependency](https://qa.nuxeo.org/jenkins/job/master/job/nuxeo-connect-master/site/nuxeo-connect-client/apidocs/org/nuxeo/connect/update/PackageDependency.html).

### Meta-Package

A package can be empty with only package dependencies in its manifest. Such a package is called a meta-package.

Meta-packages are a good solution to manage relations between packages and to ease deployment.

If a meta-package purpose is to define a unique configuration with a reproducible install, then you should configure its dependencies with equal min and max versions.

### Minimum and Maximum Versions

The dependency resolution system automatically manages the target platform constraint and looks for the solution providing the more recent packages. Thus, it is usually not necessary to specify a min or max version for the dependencies.

If you really need to specify a min version, then it is usually wrong to also define a max version unless you work on a meta-package.

### Hotfix Dependencies

It is not necessary to make a package depend on a hotfix to benefit from that hotfix.

The hotfix bundles are deployed indifferently from the order of install between a hotfix package and an addon package. In other words, bugs are being fixed by hotfix packages. It is normal that an installed package have some bugs if the relevant hotfix package is not installed. It's not the purpose of a package to embed its fixes.

A hotfix is not compliant with anything but a stock release distribution. It is not compliant with a SNAPSHOT distribution (built from the maintenance branch), nor with a hotfix distribution (built from a hotfix release).

Improvements will make the maintenance distribution (SNAPSHOT or release) "provide" the corresponding hotfix packages. It won't apply on public packages. It won't be backported.

If a package depends on a hotfix:

- It must not be PUBLIC since hotfixes are only available to registered users.
- It won't be installable on SNAPSHOT and hotfix distributions.
- It should be a release package since SNAPSHOT packages cannot be properly tested if they depend on a hotfix.

If you really want to make a package depending on a hotfix package:

- Think about only stating that dependency in the package description, else
- Check that the package is not PUBLIC
- Do it only for the release and remove the dependency for the next SNAPSHOT.

### Optional Dependencies

Some packages may use the conditional bundle install in their install.xml, see [scripting command instructions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_scripting-commands_index). When a package is being installed together with one of the packages referenced in his install.xml, those must be installed in the right order to avoid incomplete installation. Similarly, if a package is installed before one of the packages referenced in his install.xml, it must be reinstalled when one of the referenced packages is installed.

This is the purpose of the optional dependencies. An optional dependency will never be required, but will always be installed before its dependent package.

In the above example, if you try to install `nuxeo-package` along with `nuxeo-jsf-ui`, `nuxeo-jsf-ui` will be installed first. If you install `nuxeo-package` alone first, then you install `nuxeo-jsf-ui`, `nuxeo-package` will be reinstalled when you install `nuxeo-jsf-ui`.

In any case, you still can have `nuxeo-package` installed without having `nuxeo-jsf-ui` installed.
