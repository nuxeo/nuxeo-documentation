---
"ft:title": "Nuxeo Studio Release Notes"
"ft:originId": "nuxeo_studio_nuxeo-studio-release-notes_index"
---
<!-- source: studio\nuxeo-studio-release-notes\index.html -->

Discover upcoming and recent changes in Nuxeo Studio.

## Recently Released Changes

## Improvements

### Marketplace Groups: Share Packages with Trusted Organizations
Marketplace Groups let you share packages with selected customer or partner organizations without making them publicly discoverable. Package publishers can now control exactly who can access and use their extensions.

**What Changed:**
Previously, packages on the Marketplace were either completely public (visible to everyone) or completely private (visible only to your organization). Marketplace Groups introduce a middle ground: you can now share packages with specific groups of organizations while keeping them hidden from the general public marketplace.

**Impact:**
Publishers can share industry-specific or specialized extensions with trusted peer networks and partner groups without exposing them to every customer. Organizations get a secure, governed alternative to sharing packages via email or zip files. This makes it easier and safer for teams to reuse solutions across your partner ecosystem while maintaining control over who has access.

## Bug fixes

### Directory Resolver Configuration Now Preserved for Inherited Fields
Directory resolver settings are now correctly retained when inherited Studio Directory fields are used as predicates in page providers, even when those fields come from dependent Studio projects.

**What Changed:**
When a Studio Directory field was inherited from another project and then used as a predicate in a page provider, the directory resolver configuration would be lost. The resolver information is now properly preserved throughout the inheritance chain, ensuring inherited fields work correctly in all contexts.

**Impact:**
Developers using inherited fields in page provider predicates no longer encounter missing or misconfigured directory resolvers. Inherited field behavior is now consistent and predictable, reducing the need for workarounds or manual configuration fixes.

## Previous Release Notes

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Release Date</th>
<th>Summary</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-11_index">November 2026</a></td>
<td>Service support levels, customizable date range labels, LTS 2023/2025 search page support</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-10_index">October 2026</a></td>
<td>Studio Designer layout parsing, group hierarchy visibility, and icon preview accuracy</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-09_index">September 2026</a></td>
<td>Marketplace search ranking, history/audit tabs in Connect, API documentation, user page performance, LTS 2025 search mapping support, Studio Designer fixes, and Pendo analytics encryption</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-08_index">August 2026</a></td>
<td>Account management improvements, Connect password migration, register security fix</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-06_index">June 2026</a></td>
<td>Marketplace security hardening, self-service org transfers, LTS 2025 fixes</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-05_index">May 2026</a></td>
<td>Fixes for automation signatures, project saves, and OrgAdmin access</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-04_index">April 2026</a></td>
<td>Compatibility improvements and multiple reliability fixes</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-03_index">March 2026</a></td>
<td>Enhance self-service trials, admin controls, Studio reliability, and Okta-aligned security</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-02_index">February 2026</a></td>
<td>Comprehensive Document Browser for JSF Deprecation, Secure User Password Encryption Implementation.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2026-01_index">January 2026</a></td>
<td>Enhanced Git workflow with conflict resolution, deployment traceability, multi-branch release fixes, and version selection capabilities.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2025-11_index">November 2025</a></td>
<td>Resolved Client Connect Document Creation page</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2025-10_index">October 2025</a></td>
<td>Modernizes the UI and Improves system stability</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2025-09_index">September 2025</a></td>
<td>Fixed trial registration process</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2025-07_index">July 2025</a></td>
<td>Bugfixes on Studio Modeler</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2024-01_index">January 2024</a></td>
<td>Connect/Account Managment</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2023-07_index">July 2023</a></td>
<td>Structure templates</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2023-04_index">April 2023</a></td>
<td>ElasticSearch Mapping</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2023-02_index">February 2023</a></td>
<td>Studio Modeler</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2022-07_index">July 2022</a></td>
<td>Disable/Re-enable features coming from dependencies</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2022-05_index">May 2022</a></td>
<td>‘Manual Field’ in default sort</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2022-03_index">March 2022</a></td>
<td>Technical Upgrade and New Version Numbering</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2022-02_index">February 2022</a></td>
<td>Facet Manager in Studio</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-12_index">December 2021</a></td>
<td>Increase in the Max Number of Users per Organisation and Removal of 11.x Platform in Studio</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-11_index">November 2021</a></td>
<td>Update All Button in Application Definition</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-09_index">September 2021</a></td>
<td>Multi-Layer public release and Marketplace changes</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-08_index">August 2021</a></td>
<td>Multi-Layer and Elasticsearch</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-07_index">July 2021</a></td>
<td>Accessibility improvements for Studio Designer</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-06_index">June 2021</a></td>
<td>CTRL + S Feature and Trial Registration Cache Resolution</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-05_index">May 2021</a></td>
<td>Web UI by default in Studio and recursive registries resolution</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-04_index">April 2021</a></td>
<td>Document Trashed and Untrashed event handlers</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-03_index">March 2021</a></td>
<td>Update of Studio Designer Catalog</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2021-01-02_index">January to February 2021</a></td>
<td>Range Support for Marketplace Packages</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2020-07-08-09_index">July to September 2020</a></td>
<td>Automatically generated translation keys, interface for account management</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2020-06_index">June 2020</a></td>
<td>Improved layout blocks experience</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2020-05_index">May 2020</a></td>
<td>Widgets Drag and Drop Instead of Mode</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2020-04_index">April 2020</a></td>
<td>Improved Visual Layout Configuration Experience</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2020-02-03_index">February / March 2020</a></td>
<td>Custom icons support, security improvements</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2020-01_index">January 2020</a></td>
<td>Automatically switch to a new branch</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_studio_studio-updates-2019-12_index">December 2019</a></td>
<td>Layout Inheritance for faster layout configuration</td>
</tr>
</tbody>
</table>
