---
"ft:title": "Nuxeo Distributions"
"ft:originId": "nuxeo_nxdoc_910_nuxeo-distributions_index"
---
<!-- source: nxdoc\910\nuxeo-distributions\index.html -->

## The nuxeo-distribution Module Purpose

The `nuxeo-distribution` module is used for the packaging and the high-level testing of the Nuxeo Platform: Nuxeo Server, Nuxeo Static WAR, Nuxeo Shell, Startup Wizard, Functional and Performance Tests... The key concepts are: [assembly](https://docs.hyland.com/access?ft:originId=nuxeo_corg_creating-your-own-distribution_index), [ant-assembly-maven-plugin](https://github.com/nuxeo/ant-assembly-maven-plugin), [NXR](https://docs.hyland.com/access?ft:originId=nuxeo_glos_nxr_index), [WAR](https://docs.hyland.com/access?ft:originId=nuxeo_glos_war_index), [Nuxeo Package](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_creating-nuxeo-packages_index), [tools-nuxeo-ftest](https://docs.hyland.com/access?ft:originId=nuxeo_corg_functional-testing_index), [WebDriver](http://www.seleniumhq.org/projects/webdriver/), [FunkLoad](http://funkload.nuxeo.org/), [Gatling](http://gatling.io).

With `nuxeo-distribution`, you can [build from Nuxeo sources](https://docs.hyland.com/access?ft:originId=nuxeo_corg_compiling-nuxeo-from-sources_index), run tests against existing distributions and much more: if you need to [assemble your own distribution](https://docs.hyland.com/access?ft:originId=nuxeo_corg_creating-your-own-distribution_index), you will find in `nuxeo-distribution` some resources, templates and samples on which to base your packaging.

You don't need to use the `nuxeo-distribution` module if:

- You want a standard Nuxeo distribution: download it manually from [http://www.nuxeo.com/downloads/](http://www.nuxeo.com/downloads/) or with [Maven](http://maven.nuxeo.org/), manually via the online interface or automatically while building.
- You want to customize configuration files: use the [Configuration Templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_configuration-templates_index) system.
- You want to [build your own distribution](https://docs.hyland.com/access?ft:originId=nuxeo_corg_creating-your-own-distribution_index): rely on the same tools and principles as `nuxeo-distribution` in your own project, with your own Maven Assembly.

You have to use the `nuxeo-distribution` module if:

- You want to reproduce the Nuxeo build process.
- You are working on the Nuxeo source code and need a quick feedback on your changes.
- You want to run the Nuxeo main functional or performance test suites against a given distribution.

Read the [Nuxeo Core Developer Guide](https://docs.hyland.com/access?ft:originId=nuxeo_corg_working-on-nuxeo-sources_index) for more information on how to package from sources using or miming `nuxeo-distribution`.

## The nuxeo-distribution Module Usage and Outputs

The module is used for building and testing. It is executed at the very end of the whole Nuxeo Platform source code build, including the addons, but before the Nuxeo Packages build and tests.

There are several kinds of products built by the `nuxeo-distribution` module:

- Static resources like configuration templates.
- The Nuxeo NXR for use in package assemblies.
- The Nuxeo Server Tomcat distribution.
- Standalone products to embed in a final package like the Launcher (aka [NuxeoCtl](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_understanding-bundles-deployment_index)) and the Startup Wizard.

Sample usage:

- Build all Nuxeo products without running unit, functional, integration and performance tests:

        mvn clean package

        mvn clean verify -DskipTests -DskipITs

- Build all Nuxeo products running integration tests:

        mvn clean verify

- Build only the Nuxeo Server Tomcat distribution:

        mvn clean package -pl :nuxeo-distribution-tomcat


See the [nuxeo-distribution/README.md](https://github.com/nuxeo/nuxeo/blob/release-9.10/nuxeo-distribution/README.md) file for a detailed description of the `nuxeo-distribution` module usage and outputs.
