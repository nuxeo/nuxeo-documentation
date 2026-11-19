---
"ft:title": "Packaging examples"
"ft:originId": "nuxeo_nxdoc_2021_packaging-examples_index"
---
<!-- source: nxdoc\2021\packaging-examples\index.html -->

Automating the packaging process allows to setup continuous integration on the Nuxeo Package build, its install and the features it provides.

There are multiple ways to build a Nuxeo Package. Focusing on those using the [Ant Assembly Maven Plugin](https://github.com/nuxeo/ant-assembly-maven-plugin), you can find below the three different methods depending on the constraints and objectives, from the better to the quicker method:

- NXR Method
- No-NXR Method
- Explicit Method

See [Nuxeo Marketplace Sample](https://github.com/nuxeo/nuxeo-sample-project) for downloading a project with sample architectures, implementing the three below build methods plus the required modules for testing those Nuxeo Packages with Selenium, WebDriver and Gatling.

Applied to the sample project, here are the results from those three methods. Look at the differences in the content, size and build time. The network bandwidth is not evaluated but it also varies respectively from the most to the less, proportionally to the build time.

## NXR Method - Recommended

The **recommended** method is to build an NXR corresponding to the wanted result after the package install. Then we operate a comparison between that product and a reference one (usually the Nuxeo CAP), and we finally generate the Nuxeo Package which will perform the wanted install.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>PROS</th>
<th>CONS</th>
</tr>
</thead>
<tbody>
<tr>
<td><ul><li>Always up-to-date in regards to the dependencies and requirements (other bundles and third-party libraries).</li> <li>Maven is aware of the project dependencies and can <strong>properly order the build</strong> in a multi-module project.</li> <li><strong>No maintenance</strong>: changes on transitive dependencies won&#x27;t break the assembly, code is generic.</li> <li>Perfect size: the package contains the exact <strong>necessary and sufficient</strong> content.</li> <li><strong>Factorization</strong>: the NXR can be attached to the reactor for being reused in another assembly.</li></ul></td>
<td><ul><li>The drawback is it takes some build time and has a dependency on a whole Nuxeo distribution.</li> <li><strong>Maximum build time</strong>: the build performs more actions than the other methods and will consume more bandwidth.</li> <li>Writing requires Maven knowledge on concepts such as the GAV, the dependency graph, the dependency management, the artifact resolution.</li></ul></td>
</tr>
</tbody>
</table>

4 directories, 6 files, 128KB. Build time: 11s.

```
    recommended/
    |-- install
    |   |-- artifacts-sample.properties
    |   |-- bundles
    |   |   `-- The sample project bundle.
    |   |-- templates
    |   |   `-- sample
    |   `-- test-artifacts-sample.properties
    |-- install.xml
    `-- package.xml
```

The `lib` directory is empty because all required third-parties are already included in the basic Nuxeo distribution. The `bundles` directory only contains the sample project bundle because all its dependencies are also already included in the basic distribution.

## No-NXR Method

That method is using the same principle for building the Nuxeo Package as for building an NXR, with no final optimization. It is an **acceptable compromise** between speed and quality.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>PROS</th>
<th>CONS</th>
</tr>
</thead>
<tbody>
<tr>
<td><ul><li>It is as much reliable regarding at the dependencies as the above recommended method.</li> <li>Maven is aware of the project dependencies and can <strong>properly order the build</strong> in a multi-module project.</li> <li><strong>No maintenance</strong>: changes on transitive dependencies won&#x27;t break the assembly, code is generic.</li> <li><strong>Moderate build time</strong>: faster than the recommended method.</li></ul></td>
<td><ul><li>The drawback is since the solution is empiric, it will likely embed useless files and generate a bigger archive.</li> <li>Biggest size: the package contains the <strong>necessary but also useless</strong> content.</li> <li>Writing requires Maven knowledge on concepts such as the GAV, the dependency graph, the dependency management, the artifact resolution.</li></ul></td>
</tr>
</tbody>
</table>

5 directories, 150 files, 33MB. Build time: 6s.

```
    nonxr/
    |-- install
    |   |-- artifacts-sample.properties
    |   |-- bundles
    |   |   `-- 46 bundles.
    |   |-- lib
    |   |   `-- 99 third-party libraries.
    |   |-- templates
    |   |   `-- sample
    |   `-- test-artifacts-sample.properties
    |-- install.xml
    `-- package.xml
```

Here, we are embedding a lot of bundles and libraries which are useless because already included in the basic Nuxeo distribution but that cannot be detected by the build process.

## Explicit Method

That latest method is explicitly listing everything that must be packaged. It is **not recommended** except for specific cases, quick solution or proof of concept.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>PROS</th>
<th>CONS</th>
</tr>
</thead>
<tbody>
<tr>
<td><ul><li>Easy method: very few code is required, you simply list what you want. It requires absolutely no Maven concept knowledge.</li> <li><strong>Minimum build time</strong>: the build is really fast.</li></ul></td>
<td><ul><li><strong>Maintenance required</strong>: you have to manually update the package assembly every time the dependencies change.</li> <li>You also risk not to see that an indirect dependency has changed and requires some changes on the third-party libraries.</li> <li>Managed size: the package contains exactly what you expect, with <strong>no guarantee of results</strong>.</li></ul></td>
</tr>
</tbody>
</table>

5 directories, 8 files, 1.6MB. Build time: 3s.

```
    explicit/
    |-- install
    |   |-- bundles
    |   |   `-- The sample project bundle, explicitly listed.
    |   |-- lib
    |   |   `-- 4 third-party libraries, explicitly listed.
    |   `-- templates
    |       `-- sample
    |-- install.xml
    `-- package.xml
```

That solution builds a lighter package than the No-NXR method but we don't know if it will be missing some dependencies or not. The embedded bundles and libraries list must be manually maintained.
