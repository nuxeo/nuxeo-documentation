---
"ft:title": "Eclipse Setup"
"ft:originId": "nuxeo_corg_eclipse-setup_index"
---
<!-- source: corg\eclipse-setup\index.html -->

## Install Eclipse

Download and install Eclipse from [Eclipse website](https://www.eclipse.org/downloads/).

### Import Nuxeo Source Code in Eclipse

Before importing Nuxeo source code in Eclipse, you need to generate Eclipse project files in terminal. Compared to doing it in Eclipse, using the command-line makes the process much faster. Please launch the following command at the root of the Git repository.

Generate Eclipse's project files with maven-eclipse-plugin

```
mvn eclipse:clean eclipse:eclipse \
    -Paddons,distrib -fae -nsu -T 1C \
  [ -DdownloadSources=true ] \
  [ -DdownloadJavadocs=true ] \
  [ -Declipse.useProjectReferences=true ] \
  [ -Declipse.workspace=/path/to/eclipse/workspace ]
```

!!! Note
    For details, see [Maven Eclipse Plugin documentation](https://maven.apache.org/plugins/maven-eclipse-plugin/eclipse-mojo.html).


You should then run the following script to make Eclipse use different build directories than Maven:

Linux and OS X

```
./fixeclipse
```

Windows

```
python scripts/fixeclipse.py
```

Now, you can import Nuxeo modules into Eclipse:

```
File -> Import -> General -> Existing Projects into Workspace
```

#### Configure Eclipse

See [Java Code Style](https://docs.hyland.com/access?ft:originId=nuxeo_corg_java-code-style_index) to configure Eclipse with the Nuxeo conventions on the formatting, code style and other coding preferences.
