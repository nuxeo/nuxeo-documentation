---
"ft:title": "Upgrade"
"ft:originId": "nuxeo_nxdoc_1010_upgrading-the-nuxeo-platform_index"
---
<!-- source: nxdoc\1010\upgrading-the-nuxeo-platform\index.html -->

This page describes a general upgrade procedure. You will find below the list of required manual steps per version. Follow them carefully from your current version to the new version.

- To upgrade from one LTS version to another, from 5.8 to 7.10 for instance, follow 5.8 -> 6.0 -> 7.10.
- To upgrade from an LTS version to the latest Fast Track version, from 6.0 to 8.3 for instance, follow 6.0 -> 7.10 -> 8.1 -> 8.2, etc.

!!! Note
    **Upgrade Notes:** Although major changes are explicitly documented, it is recommended to look at the upgrade notes before upgrading. Upgrade notes list changes that may affect existing configuration or features after upgrade (changes on parameters, API, default behavior, etc.).


## Nuxeo Upgrade Policy

Each version of the Nuxeo Platform comes with bug fixes, new features and improvements. This means upgrading to the latest public release is a smart move. In order to make upgrade easy, we are very careful not to break anything:

- We don't break the APIs between two versions: we add new APIs and deprecate old ones,
- There are several minor versions between the deprecation and the removal so you have time to adapt your code,
- If we completely replace a service (that was the case for `SearchService` and `EventService` for example), we provide compatibility packages so you can continue using the old API (even if migrating to the new API is highly recommended).

In terms of data migration we are also very careful not to break anything. When some changes or optimizations impact the storage layer we either:

- Make the upgrade automatically,
- Or provide guidelines for the upgrade.

Upgrading is usually a simple and painless process. Using the template system also allows to easily transpose your configuration from one version to an other. In the worse cases, in case of problem, the Nuxeo Support is there to help you :smile:

## General Upgrade Procedure

You should have [configured Nuxeo with a specific configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_setup-best-practices_index) (and optionally with custom templates) setting a database (for production) and a data directory. In that case, follow the steps below to upgrade your Nuxeo Platform.

!!! Note
    **Note about Redis jobs:** Make sure no jobs are still queued or running before starting the upgrade procedure.


1. Do a [backup.](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_backup-and-restore_index)
2. Stop the old Nuxeo Platform.
3. Deploy the new Nuxeo Platform version (see the [Installation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installation_index) pages).
4. Update the environment variable `NUXEO_HOME`.
5. Update your nuxeo.conf file to make it use your custom configuration, database and data directory.

    - Report your custom configuration (uncommented lines in the old Nuxeo Platform `nuxeo.conf`) into the nuxeo.conf file of the target Nuxeo Platform version.

        !!! Caution
            Be very careful about the two properties allowing to configure the backend for audit logs, make sure you read the related documentation:

            - `audit.elasticsearch.enabled`: [Disabling Elasticsearch for Audit Logs](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_elasticsearch-setup_index)
            - `audit.elasticsearch.migration`: [Triggering SQL to Elasticsearch Audit Logs Migration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_elasticsearch-setup_index)


6. Upgrade your Nuxeo Packages.
7. Upgrade and install your Studio project customization.
8. Upgrade and install your custom code.
9. If you have manually copied JARs in `$NUXEO/nxserver/plugins` or `$NUXEO/nxserver/bundles` (like nuxeo-platform-login-cas2 if you are using the CAS2 authentication), install the corresponding new version of the JARs.
10. Start the new Nuxeo Platform.
11. Check for `ERROR` or `WARN` logs in `$NUXEO/log/console.log` or `$NUXEO/log/server.log`, or Nuxeo Runtime startup errors after log `Nuxeo Platform Started`.

### Upgrading Your Nuxeo Packages

1. Run `nuxeoctl mp-list` to get the list of all downloaded and installed (started state) Nuxeo Packages.
2. Get the list of all started Nuxeo Packages.
3. Run `nuxeoctl mp-install` on each addon that was in started state at step 2.

### Upgrading Your Nuxeo Studio Project

To upgrade your Nuxeo Studio project:

1. in the Nuxeo Studio **Settings**, change your target platform from the **Application Definition** menu.
2. In **Source Control** > **Branch Management**, click on the **Tag** button of the last commit (or of the last relevant commit) to save your Studio project state in a new version.
3. Install the newly tagged version of your Project on your platform by running `nuxeoctl mp-install StudioProjectName-tagName`.

**Note**

The XML extensions contributed in Nuxeo Studio are not processed by the Studio upgrade compatibility checks. Follow the custom code upgrade guidelines to ensure they will work as expected.

### Upgrading Your Custom Code

Since the Platform evolves, you will also need to upgrade your custom code:

1. Identify your customization in your code so as to be able to easily find where changes may be needed on the test phase of the upgrade.

    - Contributions to the extension points you defined: although we maintain compatibility between versions, you may need to check the extension point definition in the [Nuxeo Platform Explorer](http://explorer.nuxeo.org/nuxeo/site/distribution/10.10/listExtensionPoints) to see if the descriptor has changed (new attributes for instance) ;
    - The XHTML templates from the Nuxeo Platform you overrode to get a custom behavior: some of these templates may have changed (sometimes a lot if you plan to upgrade several versions up) and you have to identify the modifications you did before in order to apply them to the new version of these Nuxeo templates;
    - The API you used in your custom Java code: some APIs were deprecated, other ones removed (like everything around jBPM).

2. At server startup, check for error or warn logs that could give deprecation or upgrade information.
3. For each version of the upgrade path, build your custom plugin and check if it's running correctly once deployed in the Nuxeo Platform target version. If you run into issues, you know where to search since you already identified where customizations have been done at step 1.

## Detailed Upgrade by Version

### To LTS 2019 from LTS 2017

See [Upgrade from LTS 2017 to LTS 2019](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_upgrade-from-lts-2017-to-lts-2019_index) to upgrade to the LTS 2019 version or [Upgrade from LTS 2017 following Fast Tracks](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-lts-2017-following-fast-tracks_index) to upgrade from a Fast Track version to LTS 2019.

Release Notes:

[10.x Release notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-server-release-notes_index)

### To LTS 2017 from LTS 2016

See [Upgrade from LTS 2016 to LTS 2017](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_upgrade-from-lts-2016-to-lts-2017_index) to upgrade to the LTS 2017 version or [Upgrade from LTS 2016 following Fast Tracks](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-lts-2016-following-fast-tracks_index) to upgrade from a Fast Track version to LTS 2017.

Release notes:

- [9.x Release notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-server-release-notes_index)

### To LTS 2016 from LTS 2015

See [Upgrade from LTS 2015 to LTS 2016](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-lts-2015-to-lts-2016_index) to upgrade directly to the LTS 2016 version or [Upgrade from LTS 2015 following Fast Tracks](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-lts-2015-following-fast-tracks_index) to upgrade from a Fast Track version to LTS 2016.

Release notes:

- [8.1 release notes](http://nuxeo.github.io/releasenotes/8.1/)
- [8.2 release notes](http://nuxeo.github.io/releasenotes/8.2/)
- [8.3 release notes](http://nuxeo.github.io/releasenotes/8.3/)
- [LTS 2016 release notes](http://nuxeo.github.io/releasenotes/8.10/)

### To LTS 2015 from LTS 6.0 or FT 7.x

See [Upgrade from 6.0 to LTS 2015](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-60-to-lts-2015_index)

Release notes:

- [7.1 release notes](http://nuxeo.github.io/releasenotes/7.1/)
- [7.2 release notes](http://nuxeo.github.io/releasenotes/7.2/)
- [7.3 release notes](http://nuxeo.github.io/releasenotes/7.3/)
- [7.4 release notes](http://nuxeo.github.io/releasenotes/7.4/)
- [7.10 release notes](http://nuxeo.github.io/releasenotes/7.10/)

Upgrade notes:

- [Upgrade notes for 7.1](https://jira.nuxeo.com/browse/NXP-16113?jql=project%20in%20%28NXP%2C%20NXCM%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20IN%20%28%227.1%22%20%29%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC)
- [Upgrade notes for 7.2](https://jira.nuxeo.com/browse/NXP-16623?jql=project%20in%20%28NXP%2C%20NXCM%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20IN%20%28%227.2%22%20%29%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC)
- [Upgrade notes for 7.3](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%2C%20NXCM%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20IN%20%28%227.3%22%20%29%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC)
- [Upgrade notes for 7.4](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%2C%20NXCM%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20IN%20%28%227.4%22%20%29%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC)
- [Upgrade notes for 7.10](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%2C%20NXCM%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20IN%20%28%227.10%22%20%29%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC)

### To 6.0 from 5.8 or 5.9.x

[6.0 release notes.](http://nuxeo.github.io/releasenotes/6.0/)

[5.9.5 upgrade notes.](https://jira.nuxeo.com/browse/NXP-14884?jql=project%20%3D%20%22NXP%22%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.5%22%20AND%20(%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY)

[5.9.4 upgrade notes.](https://jira.nuxeo.com/browse/NXP-14478?jql=project%20%3D%20%22NXP%22%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.4%22%20AND%20(%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY)

[5.9.3 upgrade notes.](https://jira.nuxeo.com/browse/NXP-13877?jql=project%20%3D%20%22NXP%22%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.3%22%20AND%20(%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY)

[5.9.1 upgrade notes.](https://jira.nuxeo.com/browse/NXP-13268?jql=project%20%3D%20%22NXP%22%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.1%22%20AND%20(%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY)

See [Upgrade from 5.8 to 6.0](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-58-to-60_index)

### To 5.8 from 5.6 or 5.7.x

[5.8 release notes.](http://nuxeo.github.io/releasenotes/5.8/)

[5.7.3 upgrade notes.](https://jira.nuxeo.com/browse/NXP-12299?jql=project%20%3D%20%22NXP%22%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.7.3%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20ASC%2C%20key%20ASC)

[5.7.2 upgrade notes](https://jira.nuxeo.com/issues/?jql=project%20%3D%20%22NXP%22%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.7.2%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20ASC%2C%20key%20ASC) [.](https://jira.nuxeo.com/issues/?jql=project%20%3D%20%22NXP%22%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.7.1%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20ASC%2C%20key%20ASC)

[5.7.1 upgrade notes](https://jira.nuxeo.com/issues/?jql=project%20%3D%20%22NXP%22%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.7.1%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20ASC%2C%20key%20ASC).

See [Upgrade from 5.6 to 5.8](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-56-to-58_index).

### To 5.6 from 5.5

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+in+%28%22NXP%22%2C+%22NXCM%22%29+AND+resolution+%3D+Fixed+AND+fixVersion+%3D+%225.6%22+AND+%28%22Impact+type%22+%3D+%22API+change%22+OR+%22Upgrade+notes%22+is+not+EMPTY%29+ORDER+BY+component+DESC%2C+key+DESC).

See [Upgrade from 5.5 to 5.6](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-55-to-56_index).

### To 5.5 from 5.4.2

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+in+%28%22NXP%22%2C+%22NXCM%22%29+AND+resolution+%3D+Fixed+AND+fixVersion+%3D+%225.5%22+AND+%28%22Impact+type%22+%3D+%22API+change%22+OR+%22Upgrade+notes%22+is+not+EMPTY%29+ORDER+BY+component+DESC%2C+key+DESC).

See [Upgrade from 5.4.2 to 5.5](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-542-to-55_index).

### To 5.4.2 from 5.4.1

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+in+%28%225.4.2%22%2C+%225.4.2-RC1%22%2C+%225.4.2-RC2%22%29+AND+%22Upgrade+notes%22+is+not+EMPTY).

#### Oracle

If using Oracle, see [Upgrade to 5.4.2 with Oracle.](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-541-to-542-with-oracle_index)

### To 5.4.1 from 5.4.0.1

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+%3D+%225.4.1%22+AND+%22Upgrade+notes%22+is+not+EMPTY).

### To 5.4.0.1 from 5.4.0

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+%3D+%225.4.0.1%22+AND+%22Upgrade+notes%22+is+not+EMPTY).

### To 5.4.0 from 5.3.2

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+%3D+%225.4%22+AND+%22Upgrade+notes%22+is+not+EMPTY).

#### JBoss

If using the JBoss distribution, see Upgrade to 5.4 and JBoss 5.

#### Workflow Feature

The workflow implementation has changed, see [From the old workflow system to the new 5.4 workflow system](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_from-the-old-workflow-system-to-the-new-54-workflow-system_index).

### To 5.3.2 from 5.3.1

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+%3D+%225.3.2%22+AND+%22Upgrade+notes%22+is+not+EMPTY).

See [Upgrade from 5.3.1 to 5.3.2](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-531-to-532_index).

#### MySQL

If using MySQL, see [Upgrade from 5.3.1 with MySQL to 5.3.2](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-531-with-mysql-to-532_index).

### To 5.3.1 from 5.3.0

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+%3D+%225.3.1%22+AND+%22Upgrade+notes%22+is+not+EMPTY).

See [Upgrade from 5.3.0 to 5.3.1](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-530-to-531_index).

### To 5.3.0 from 5.2.0

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+in+%28%225.3+RC%22%2C+%225.3+GA%22%29+AND+%22Upgrade+notes%22+is+not+EMPTY).

### To 5.2.0 from 5.1.6

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+in+%28%225.2+GA%22%2C+%225.2+GA+SP1%22%2C+%225.2+M1%22%2C+%225.2+M2%22%2C+%225.2+M3%22%2C+%225.2+M4%22%2C+%225.2+RC%22%2C+%225.2+RC1%22%2C+%225.2+RC1+SP1%22%29+AND+%22Upgrade+notes%22+is+not+EMPTY).

If using JCR with PostgreSQL, see [How to migrate a Nuxeo 5.1.6 to Nuxeo 5.2 under JCR+PostgreSQL configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-516-with-jcr-postgresql-to-520_index).

### To 5.1.6 from 5.1.3

[Upgrade notes](https://jira.nuxeo.com/secure/IssueNavigator.jspa?reset=true&jqlQuery=project+%3D+NXP+AND+resolution+%21%3D+Unresolved+AND+fixVersion+%3D+%225.1.6%22+AND+%22Upgrade+notes%22+is+not+EMPTY).

### To 5.1.3 from 5.1.2

No upgrade notes.

See [Upgrade from 5.1.2 to 5.1.3](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-from-512-to-513_index).

### To 5.1.x from Earlier

1. First, stop Nuxeo EP and, before any upgrade, always backup (at least)

    - `$JBOSS/server/default/lib/nuxeo*`
    - `$JBOSS/server/default/deploy/nuxeo.ear/`
    - `$JBOSS/server/default/data/`
    - dump your database(s) if you have any.

2. If you have specific configuration, back up separately the configuration files in order to easily re-apply them onto the default one (take care not to lose any modification on these files):

    - `$JBOSS/server/default/deploy/[nuxeo.ear/config/](http://nuxeo.ear/config/)`
    - `$JBOSS/server/default/deploy/[nuxeo.ear/datasources/](http://nuxeo.ear/datasources/)`
    - `$JBOSS/server/default/deploy/[nuxeo.ear/platform/nuxeo-platform-search-compass-plugin*/compass.cfg.xml](http://nuxeo.ear/platform/nuxeo-platform-search-compass-plugin*/compass.cfg.xml)`
    - any other JBoss files you could have changed (`mail-service.xml`, etc.).

3. It could also be useful to back up logs from $JBOSS/server/default/log/.
4. Move your JBoss directory and replace it with the one coming from the new Nuxeo EP version.
5. Replace `$JBOSS/server/default/data/` with your backup data.
6. Apply again you configuration.
7. Start Nuxeo.
