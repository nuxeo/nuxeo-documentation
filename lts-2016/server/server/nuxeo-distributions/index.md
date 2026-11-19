---
"ft:title": "Nuxeo Distributions"
"ft:originId": "nuxeo_nxdoc_810_nuxeo-distributions_index"
---
<!-- source: nxdoc\810\nuxeo-distributions\index.html -->

## The nuxeo-distribution Module Purpose

The `nuxeo-distribution` module is used for the packaging and the high-level testing of the Nuxeo Platform: Nuxeo CAP Tomcat, Shell, Core Server, Startup Wizard, Functional and Performance Tests... The key concepts are: [CAP](https://docs.hyland.com/access?ft:originId=nuxeo_glos_cap_index), SDK, [assembly](https://docs.hyland.com/access?ft:originId=nuxeo_corg_creating-your-own-distribution_index), [ant-assembly-maven-plugin](https://github.com/nuxeo/ant-assembly-maven-plugin), [NXR](https://docs.hyland.com/access?ft:originId=nuxeo_glos_nxr_index), [WAR](https://docs.hyland.com/access?ft:originId=nuxeo_glos_war_index), [Nuxeo Package](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_creating-nuxeo-packages_index), [tools-nuxeo-ftest](https://docs.hyland.com/access?ft:originId=nuxeo_corg_functional-testing_index), [Selenium](http://www.seleniumhq.org/), [WebDriver](http://www.seleniumhq.org/projects/webdriver/), [FunkLoad](http://funkload.nuxeo.org/), [Gatling](http://gatling.io).

With `nuxeo-distribution`, you can [build from Nuxeo sources](https://docs.hyland.com/access?ft:originId=nuxeo_corg_compiling-nuxeo-from-sources_index), run tests against existing distributions and much more: if you need to [assemble your own distribution](https://docs.hyland.com/access?ft:originId=nuxeo_corg_creating-your-own-distribution_index), you will find in `nuxeo-distribution` some resources, templates and samples on which to base your packaging.

You don't need to use the `nuxeo-distribution` module if:

- You want a standard Nuxeo distribution: => Download it from [http://www.nuxeo.com/downloads/](http://www.nuxeo.com/downloads/) (manual download only); => Download it from [http://maven.nuxeo.org](http://maven.nuxeo.org/) (manually via the online interface or automatically while building with Maven);
- You want to customize configuration files: => Use [the template configuration system](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_configuration-templates_index);
- You want to [build your own distribution](https://docs.hyland.com/access?ft:originId=nuxeo_corg_creating-your-own-distribution_index): => Rely on the same tools and principles as `nuxeo-distribution` does but do it from your own project, with your own assembly.

You have to use `nuxeo-distribution` module if:

- You want to reproduce the Nuxeo build process,
- You work on Nuxeo source code and need a quick feedback on your changes,
- You want to run the Nuxeo main functional or performance test suites against a given distribution.

Read the [Nuxeo Core Developer Guide](https://docs.hyland.com/access?ft:originId=nuxeo_corg_working-on-nuxeo-sources_index) for more information on how to package from sources using or miming `nuxeo-distribution`.

## The nuxeo-distribution Module Usage and Outputs

The module is used for building and testing. It is executed at the very end of the whole Platform source code build, including the addons, but before the Nuxeo Packages build and tests.

There are four kinds of products built by the `nuxeo-distribution` module:

- Standalone products to embed in a final package like the Launcher (aka NuxeoCtl), the Startup Wizard.
- Static resources like configuration templates.
- The CAP NXR for use in package assemblies.
- The Nuxeo CAP Tomcat distribution.

Sample usage:

- Build all Nuxeo products without running Integration Tests:

        mvn clean package

        mvn clean verify -DskipTests -DskipITs

- Build all Nuxeo products running Integration Tests:

        mvn clean verify

- Build only the Tomcat distributions

        mvn clean package -pl :nuxeo-distribution-tomcat


See the [nuxeo-distribution/README.md](https://github.com/nuxeo/nuxeo/blob/8.10/nuxeo-distribution/README.md) file for a detailed description of the `nuxeo-distribution` module usage and outputs.
