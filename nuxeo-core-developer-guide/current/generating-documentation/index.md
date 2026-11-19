---
"ft:title": "Generating documentation"
"ft:originId": "nuxeo_corg_generating-documentation_index"
---
<!-- source: corg\generating-documentation\index.html -->

## Publish Javadoc and TLD documentation

Documentation of current code is continuously built by the Jenkins job [http://qa.nuxeo.org/jenkins/job/nuxeo-doc/](http://qa.nuxeo.org/jenkins/job/nuxeo-doc/).

For releases, run the job manually ("Build Now" link). Then change the job parameters (see parameters' description for details).

This is publishing Javadoc and TLDdoc into [http://community.nuxeo.com/api/](http://community.nuxeo.com/api/).

## Publish Nuxeo product into the Explorer

[Platform Explorer](http://explorer.nuxeo.org/) is upgraded and updated with an export from the released distribution, using [the platform-explorer addon](https://connect.nuxeo.com/nuxeo/site/marketplace/package/platform-explorer), see [documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_explorer_index).

Since Nuxeo version 11.3, this export is automated and run by a [Jenkins job](https://jenkins.platform.dev.nuxeo.com/job/nuxeo/job/nuxeo-explorer-jobs/job/export-platform-explorer-reference/).
