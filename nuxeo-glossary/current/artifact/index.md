---
"ft:title": "Artifact"
"ft:originId": "nuxeo_glos_artifact_index"
---
<!-- source: glos\artifact\index.html -->

## (Maven) Artifact

In general software terms, an [artifact](https://en.wikipedia.org/wiki/Artifact_%28software_development%29) is one of many kinds of tangible [by-product](https://en.wikipedia.org/wiki/By-product) produced during the development of software.

In Maven terminology, artifacts are specific results from build process. In Java, artifacts are mostly JAR files, but they can be anything else (ZIP, WAR, EAR, RAR, ...).

Maven artifacts are identified by a coordinate system of GroupId, ArtifactId, Version, Extension, (and optionally a Classifier) ensuring their unicity. Those coordinates are called the artifact's "GAV". There's no standardized URN for those coordinates but the form `group:artifact:version:classifier:extension` is pretty common. Note [ant-assembly-maven-plugin](https://github.com/nuxeo/ant-assembly-maven-plugin) uses the pattern `<groupId>:<artifactId>[:<version>[:<type>[:<classifier>[:<scope>]]]]`. Also, there are slight differences between "packaging", "type" and "extension" even if they are often equal: the "packaging" will determine the "extension", the "type" can be a "classifier" and/or an "extension", the "extension" is the artifact file extension.

Maven modules are identified by their directory name (usually equal to their artifact id) and/or their "primary" artifact (when there are multiple artifacts produced by a module, one of them is set as the "primary" one, usually the [POM](http://maven.apache.org/guides/introduction/introduction-to-the-pom.html) artifact).

Maven manages the build ordering as a graph of dependencies between artifacts.

Artifacts are store locally in `M2_REPO` (usually `~/.m2/repository`) when running `mvn install`. Artifacts are also stored remotely in online [repositories](http://maven.apache.org/guides/introduction/introduction-to-repositories.html) when running `mvn deploy`. Remote artifacts can then be downloaded by Maven to avoid having to locally build or install them. Nuxeo uses [Sonatype Nexus](https://www.sonatype.com/products/sonatype-nexus-repository) for storing its artifacts: [https://packages.nuxeo.com/](https://packages.nuxeo.com/).
