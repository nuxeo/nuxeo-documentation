---
"ft:title": "nuxeoctl and Control Panel Usage"
"ft:originId": "nuxeo_nxdoc_1010_nuxeoctl-and-control-panel-usage_index"
---
<!-- source: nxdoc\1010\nuxeoctl-and-control-panel-usage\index.html -->

The `nuxeoctl` script is located in the `bin` folder of your Nuxeo installation. It enables various options and commands (explained in details below). For MS Windows users, its equivalent is the `nuxeoctl.bat` script.

## nuxeoctl Usage

Here is the Shell/Batch script usage:

```
nuxeoctl <command> [options] [--] [command parameters]
```

Issue `nuxeoctl help` to print this information.

- You can use multiple options at once but only one command.
- The values separated by `|` are choices (`|` means "exclusive or").
- Option and command parameters between square brackets (`[]`) are optional.
- Options and commands can have some parameters, optional or not. An equal sign (`=`) can be used (ie. `-d org.nuxeo com.company` equals to `-d=org.nuxeo,com.company`).
- Some options also have a shortcut (ie. `-h` equals to `--help`).
- Two dots (`..`) means the command accepts repeated parameters.
- Commands may need to be prefixed with `--` to separate them from options when confusion arises.

!!! Tip
    See [the Environment variables page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_setup-best-practices_index) for setting Nuxeo Home and Configuration paths.


### Per-command Usage

```
nuxeoctl encrypt [--encrypt <algorithm>] [<clearValue>..] [-d [<categories>]|-q]
        Output encrypted value for <clearValue>.
        If <clearValue> is not provided, it is read from stdin.

nuxeoctl decrypt '<cryptedValue>'.. [-d [<categories>]|-q]
        Output decrypted value for <cryptedValue>. The secret key is read from stdin.

nuxeoctl config [<key> <value>].. <key> [<value>] [--encrypt [<algorithm>]] [--set [<template>]] [-d [<categories>]|-q]
        Set template or global parameters.
        If <value> is not provided and the --set 'option' is used, then the value is read from stdin.

nuxeoctl config [--get] <key>.. [-d [<categories>]|-q]
        Get value for the given key(s).

nuxeoctl config [--get-regexp] <regexp>.. [-d [<categories>]|-q]
        Get value for the keys matching the given regular expression(s).

nuxeoctl help|status|showconf [-d [<categories>]|-q]

nuxeoctl configure [-d [<categories>]|-q|-hdw]

nuxeoctl wizard [-d [<categories>]|-q|--clid <arg>|--gui <true|false|yes|no>]

nuxeoctl stop [-d [<categories>]|-q|--gui <true|false|yes|no>]

nuxeoctl start|restart|console|startbg|restartbg [-d [<categories>]|-q|--clid <arg>|--gui <true|false|yes|no>|--strict|-hdw]

nuxeoctl mp-show [command parameters] [-d [<categories>]|-q|--clid <arg>|--xml|--json]

nuxeoctl mp-list|mp-listall|mp-init|mp-update [command parameters] [-d [<categories>]|-q|--clid <arg>|--xml|--json]

nuxeoctl mp-reset|mp-purge|mp-hotfix|mp-upgrade [command parameters] [-d [<categories>]|-q|--clid <arg>|--xml|--json|--accept <true|false|yes|no|ask>]

nuxeoctl mp-add|mp-install|mp-uninstall|mp-remove|mp-set|mp-request [command parameters] [-d [<categories>]|-q|--clid <arg>|--xml|--json|--nodeps|--relax <true|false|yes|no|ask>|--accept <true|false|yes|no|ask>|-s|-im]

nuxeoctl register [<username> [<project> [<type> <description>] [<pwd>]]]
        Register an instance with Nuxeo Online Services.

nuxeoctl register --clid <arg>
        Register an instance according to the given CLID file.

nuxeoctl register --renew [--clid <arg>]
        Renew an instance registration with Nuxeo Online Services.

nuxeoctl pack <target> [-d [<categories>]|-q]

nuxeoctl connect-report [--output <file>|--gzip <*true|false|yes|no>|--pretty-print <true|*false|yes|no>]
```

### Options

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Option</th>
<th>default</th>
<th>Since</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>-h,--help</code></td>
<td></td>
<td></td>
<td>Show detailed help.</td>
</tr>
<tr>
<td><code>-q,--quiet</code></td>
<td></td>
<td></td>
<td>Suppress information messages.</td>
</tr>
<tr>
<td><code>-d,--debug &lt;categories&gt;</code></td>
<td><code>org.nuxeo.launcher</code></td>
<td>7.4</td>
<td>Activate debug messages.<br> <code>&lt;categories&gt;</code>: comma-separated Java categories to debug.</td>
</tr>
<tr>
<td><code>-dc &lt;categories&gt;</code></td>
<td></td>
<td>5.6</td>
<td>Deprecated: see <code>&lt;categories&gt;</code> on <code>--debug</code> option.</td>
</tr>
<tr>
<td><code>--debug-launcher</code></td>
<td></td>
<td>5.9.4</td>
<td>Linux-only. Activate Java debugging mode on the Launcher.</td>
</tr>
<tr>
<td><code>--clid &lt;arg&gt;</code></td>
<td></td>
<td>6.0</td>
<td>Use the provided instance CLID file.</td>
</tr>
<tr>
<td><code>--xml</code></td>
<td></td>
<td>5.6</td>
<td>Output XML for <code>mp-*</code> commands.</td>
</tr>
<tr>
<td><code>--json</code></td>
<td></td>
<td>5.6</td>
<td>Output JSON for <code>mp-*</code> commands.</td>
</tr>
<tr>
<td><code>--gui [true,false,yes,no]</code></td>
<td><code>true</code> on Windows<br> <code>false</code> on other platforms</td>
<td>5.6</td>
<td>Start the Graphical User Interface (aka Nuxeo Control Panel).</td>
</tr>
<tr>
<td><code>--nodeps</code></td>
<td></td>
<td>5.6</td>
<td>Ignore package dependencies and constraints.</td>
</tr>
<tr>
<td><code>--relax [true,false,yes,no,ask]</code></td>
<td><code>ask</code></td>
<td>5.6</td>
<td>Allow relax constraint on current platform.</td>
</tr>
<tr>
<td><code>--accept [true,false,yes,no,ask]</code></td>
<td><code>ask</code></td>
<td>5.6</td>
<td>Accept, refuse or ask confirmation for all changes.<br>In non interactive mode, <code>--accept=true</code> also sets <code>--relax=true</code> if needed.</td>
</tr>
<tr>
<td><code>-s,--snapshot</code></td>
<td></td>
<td>5.9.1</td>
<td>Allow use of SNAPSHOT Marketplace packages.<br>This option is implicit:<br><em>on SNAPSHOT distributions (daily builds),<br></em> if the command explicitly requests a SNAPSHOT package.</td>
</tr>
<tr>
<td><code>-f,--force</code></td>
<td></td>
<td>5.9.1</td>
<td>Deprecated: use <code>--strict</code> option instead.</td>
</tr>
<tr>
<td><code>--strict</code></td>
<td></td>
<td>7.4</td>
<td>Abort in error the start command when a component cannot be activated or if a server is already running.</td>
</tr>
<tr>
<td><code>-im,--ignore-missing</code></td>
<td></td>
<td>6.0</td>
<td>Ignore unknown packages on <code>mp-add</code>, <code>mp-install</code> and <code>mp-set</code> commands.</td>
</tr>
<tr>
<td><code>-hdw,--hide-deprecation-warnings</code></td>
<td></td>
<td>5.6</td>
<td>Hide deprecation warnings.</td>
</tr>
<tr>
<td><code>--encrypt &lt;algorithm&gt;</code></td>
<td><code>AES/ECB/PKCS5Padding</code> (Advanced Encryption Standard, Electronic Cookbook Mode, PKCS5-style padding)</td>
<td>7.4</td>
<td>Activate encryption on the <code>config</code> command.<br>This option can be used on the <code>encrypt</code> command to customize the encryption algorithm.<br><code>&lt;algorithm&gt;</code> is a cipher transformation of the form: &quot;algorithm/mode/padding&quot; or &quot;algorithm&quot;.</td>
</tr>
<tr>
<td><code>--gzip</code></td>
<td></td>
<td></td>
<td>Compress the output.</td>
</tr>
<tr>
<td><code>--pretty-print</code></td>
<td></td>
<td></td>
<td>Pretty print the output.</td>
</tr>
<tr>
<td><code>--output &lt;file&gt;</code></td>
<td></td>
<td></td>
<td>Write output in specified file.</td>
</tr>
<tr>
<td><code>--set &lt;template&gt;</code></td>
<td></td>
<td>7.4</td>
<td>Set the value for a given key.<br>The value is stored in <code>nuxeo.conf</code> by default unless a template name is provided; if so, it is then stored in the template&#x27;s <code>nuxeo.defaults</code> file.<br>If the value is empty (&#x27;&#x27;), then the property is unset.<br>This option is implicit if no <code>--get</code> or <code>--get-regexp</code> option is used and there are exactly two parameters (key value).</td>
</tr>
<tr>
<td><code>--get-regexp</code></td>
<td></td>
<td>7.4</td>
<td>Get the value for all keys matching the given regular expression(s).</td>
</tr>
<tr>
<td><code>--get</code></td>
<td></td>
<td>7.4</td>
<td>Get the value for a given key.<br>Returns error code <strong>6</strong> if the key was not found.<br>This option is implicit if <code>--set</code> option is not used and there are more or less than two parameters.</td>
</tr>
</tbody>
</table>

### Commands

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>help</code></td>
<td>Print this message.</td>
</tr>
<tr>
<td><code>gui</code></td>
<td>Deprecated: use <code>start --gui true</code> option instead.</td>
</tr>
<tr>
<td><code>start</code></td>
<td>Start Nuxeo server in background, waiting for effective start.<br> Useful for batch executions requiring the server being immediately available after the script returned.<br> <strong>Note</strong>: On Windows, the <code>start</code> command launches the Control Panel.</td>
</tr>
<tr>
<td><code>stop</code></td>
<td>Stop any Nuxeo server started with the same <code>nuxeo.conf</code> file.</td>
</tr>
<tr>
<td><code>restart</code></td>
<td>Restart Nuxeo server.</td>
</tr>
<tr>
<td><code>config</code></td>
<td>Get and set template or global parameters.</td>
</tr>
<tr>
<td><code>encrypt</code></td>
<td>Output encrypted value for a given parameter.</td>
</tr>
<tr>
<td><code>decrypt</code></td>
<td>Output decrypted value for a given parameter.</td>
</tr>
<tr>
<td><code>configure</code></td>
<td>Configure Nuxeo server with parameters from <code>nuxeo.conf</code>.</td>
</tr>
<tr>
<td><code>wizard</code></td>
<td>Start the wizard.</td>
</tr>
<tr>
<td><code>console</code></td>
<td>Start Nuxeo server in a console mode. <code>Ctrl+C</code> will stop it.</td>
</tr>
<tr>
<td><code>status</code></td>
<td>Print server running status.</td>
</tr>
<tr>
<td><code>startbg</code></td>
<td>Start Nuxeo server in background, without waiting for effective start.<br> Useful for starting Nuxeo as a service.</td>
</tr>
<tr>
<td><code>restartbg</code></td>
<td>Restart Nuxeo server with a call to <code>startbg</code> after <code>stop</code>.</td>
</tr>
<tr>
<td><code>pack</code></td>
<td>Build a static archive.</td>
</tr>
<tr>
<td><code>showconf</code></td>
<td>Display the server configuration.</td>
</tr>
<tr>
<td><code>connect-report</code></td>
<td>Dump a json report about the running server.</td>
</tr>
<tr>
<td><code>mp-list</code></td>
<td>List local Marketplace packages (including hotfixes).</td>
</tr>
<tr>
<td><code>mp-listall</code></td>
<td>List all Marketplace packages.</td>
</tr>
<tr>
<td><code>mp-init</code></td>
<td>Pre-cache Marketplace packages locally available in the distribution.</td>
</tr>
<tr>
<td><code>mp-update</code></td>
<td>Update cache of Marketplace packages list.</td>
</tr>
<tr>
<td><code>mp-add</code></td>
<td>Add Marketplace package(s) to local cache. You must provide the package file(s), name(s) or ID(s) as parameter.</td>
</tr>
<tr>
<td><code>mp-install</code></td>
<td>Run Marketplace package installation. It is automatically called at startup if <code>installAfterRestart.log</code> file exists in data directory. Else you must provide the package file(s), name(s) or ID(s) as parameter.</td>
</tr>
<tr>
<td><code>mp-uninstall</code></td>
<td>Uninstall Marketplace package(s). You must provide the package name(s) or ID(s) as parameter (see <code>mp-list</code> command).<br> If uninstalling a package by its ID and other versions of the same package are available, the most up-to-date will be installed instead.</td>
</tr>
<tr>
<td><code>mp-remove</code></td>
<td>Remove Marketplace package(s). You must provide the package name(s) or ID(s) as parameter (see <code>mp-list</code> command).</td>
</tr>
<tr>
<td><code>mp-reset</code></td>
<td>Reset all packages to DOWNLOADED state. May be useful after a manual server upgrade.</td>
</tr>
<tr>
<td><code>mp-set</code></td>
<td>(Since Nuxeo 5.9.2) Install a list of Marketplace packages and remove those not in the list.</td>
</tr>
<tr>
<td><code>mp-request</code></td>
<td>Install and uninstall Marketplace package(s) in one command. You must provide a <strong>quoted</strong> list of package names or IDs prefixed with <code>+</code> (install) or <code>-</code> (uninstall).</td>
</tr>
<tr>
<td><code>mp-purge</code></td>
<td>Uninstall and remove all packages from the local cache.</td>
</tr>
<tr>
<td><code>mp-hotfix</code></td>
<td>Install all the available hotfixes for the current platform, but do not upgrade already installed hotfixes versions. For the latter, please use <code>mp-upgrade</code> (to upgrade everything) or <code>mp-install</code> with the desired version (to install a specific package) instead. (requires a registered instance).</td>
</tr>
<tr>
<td><code>mp-upgrade</code></td>
<td>Get all the available upgrades for the Nuxeo Packages currently installed (including installed hotfixes and Studio package(s)). If a snapshot package is installed, it will not be reinstalled even if it has been updated. In this case, you should use <code>mp-remove</code> then <code>mp-install</code> instead.</td>
</tr>
<tr>
<td><code>mp-show</code></td>
<td>(Since Nuxeo 5.7.1) Show Marketplace package(s) information. You must provide the package file(s), name(s) or ID(s) as parameter.</td>
</tr>
<tr>
<td><code>register</code></td>
<td>Register your instance with an existing Connect account. You must provide the credentials, the project name or ID, its type and a description.</td>
</tr>
</tbody>
</table>

The following commands are always executed in console/headless mode (no GUI): `configure`, `mp-init`, `mp-purge`, `mp-add`, `mp-install`, `mp-uninstall`, `mp-request`, `mp-remove`, `mp-hotfix`, `mp-upgrade`, `mp-reset`, `mp-list`, `mp-listall`, `mp-update`, `status`, `showconf`, `mp-show`, `mp-set`, `config`, `encrypt`, `decrypt`, `help`.

The following commands cannot be executed on a running server: `pack`, `mp-init`, `mp-purge`, `mp-add`, `mp-install`, `mp-uninstall`, `mp-request`, `mp-remove`, `mp-hotfix`, `mp-upgrade`, `mp-reset`.

!!! Tip
    Most `mp-*` commands will have different behavior if the instance is registered or not (they need an authenticated access to the private Marketplace channels). If the server has no access to Internet, `mp-*` commands will only use packages available in the local cache. If using a Nuxeo Package not compliant with the current platform, you will have to relax the constraint on current platform (see `--relax` option). Be very careful since that can lead to install other packages not designed for your current Nuxeo version unless you perform a unitary install (see `--nodeps` option).


### Additional Parameters

All parameters following a command which accepts no parameter are passed to the Java process when executing the command. That can be used for specific installs on which you rely on server specific parameters.

### Environment Variables

Here are the OS environment variables which are read by `nuxeoctl`.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Variable</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>NUXEO_HOME</code></td>
<td>Path to server root directory.</td>
</tr>
<tr>
<td><code>NUXEO_CONF</code></td>
<td>Path to <code>nuxeo.conf</code> file.</td>
</tr>
<tr>
<td><code>PATH</code></td>
<td></td>
</tr>
<tr>
<td><code>JAVA</code></td>
<td>Path to the <code>java</code> executable.</td>
</tr>
<tr>
<td><code>JAVA_HOME</code></td>
<td>Path to the Java home directory. Can also be defined in <code>nuxeo.conf</code>.</td>
</tr>
<tr>
<td><code>JAVA_OPTS</code></td>
<td>Optional values passed to the JVM. Can also be defined in <code>nuxeo.conf</code>.</td>
</tr>
<tr>
<td><code>REQUIRED_JAVA_VERSION</code></td>
<td>Nuxeo requirement on Java version.</td>
</tr>
</tbody>
</table>

Here is the console usage:

```
[NUXEO_CONF=/etc/nuxeo/nuxeo.conf] [...] ./nuxeoctl start
```

## Java Usage

Launcher can be run as a Java command, without using the Shell (`nuxeoctl`) or Batch (`nuxeoctl.bat`) script. The equivalent Java command to Shell command is printed at startup. See the line starting with "Launcher command:". It can be reused for writing your own scripts.

Here is the Java usage:

```
java [-Dlauncher.java.opts="JVM options"] [-Dnuxeo.home="/path/to/nuxeo"] [-Dnuxeo.conf="/path/to/nuxeo.conf"] \
     [-Djvmcheck=nofail] -jar "path/to/nuxeo-launcher.jar" \
     [options] <command> [command parameters]
```

### Java Options

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>launcher.java.opts</code></td>
<td>Parameters for the server JVM (default are <code>-Xms512m -Xmx1024m -XX:MaxPermSize=512m</code>).</td>
</tr>
<tr>
<td><code>nuxeo.home</code></td>
<td>Nuxeo server root path (default is parent of called script).</td>
</tr>
<tr>
<td><code>nuxeo.conf</code></td>
<td>Path to nuxeo.conf file (default is <code>$NUXEO_HOME/bin/nuxeo.conf</code>).</td>
</tr>
<tr>
<td><code>jvmcheck</code></td>
<td>If equals to &quot;nofail&quot;, will continue execution even if JVM does not fit requirements, else will exit.</td>
</tr>
</tbody>
</table>

### Commands

See the `nuxeoctl` commands.

### Additional Parameters

See the `nuxeoctl` additional parameters.

## Exit Code Values

Exit code values are following the [Linux Standard Base Core Specification 4.1](http://refspecs.linuxfoundation.org/LSB_4.1.0/LSB-Core-generic/LSB-Core-generic/iniscrptact.html).

If the status command was requested, `nuxeoctl` will return the following exit status codes:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>0</th>
<th>Program is running or service is OK</th>
</tr>
</thead>
<tbody>
<tr>
<td>3</td>
<td>Program is not running</td>
</tr>
<tr>
<td>4</td>
<td>Program or service status is unknown</td>
</tr>
</tbody>
</table>

In case of an error while processing any action except for status, `nuxeoctl` shall print an error message and exit with a non-zero status code:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>1</th>
<th>Generic or unspecified error</th>
</tr>
</thead>
<tbody>
<tr>
<td>2</td>
<td>Invalid or excess argument(s)</td>
</tr>
<tr>
<td>3</td>
<td>Unimplemented feature</td>
</tr>
<tr>
<td>4</td>
<td>User had insufficient privilege</td>
</tr>
<tr>
<td>5</td>
<td>Program is not installed</td>
</tr>
<tr>
<td>6</td>
<td>Program is not configured</td>
</tr>
<tr>
<td>7</td>
<td>Program is not running</td>
</tr>
</tbody>
</table>

**Related Documentation**

- [Configuration Parameters Index (nuxeo.conf)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_configuration-parameters-index-nuxeoconf_index)
