---
"ft:title": "Nuxeo Studio Release Notes"
"ft:originId": "nuxeo_studio_nuxeo-studio-release-notes_index"
---
<!-- source: studio\nuxeo-studio-release-notes\index.html -->

Discover upcoming and recent changes in Nuxeo Studio.

## Recently Released Changes

## Improvements

### 'No Support' Option Now Available for Service Support Levels

Studio now includes a "No support" option when setting service support levels, providing the flexibility to distinguish between trial accounts and customer accounts without assigning a specific support tier.

**What Changed:**
The service support level dropdown previously only offered "Trial" and customer support tiers (Gold, Silver, and so on), leaving no option for accounts that do not require support. The "No support" option has been restored to match the JSF interface, giving organizations more granular control over how they categorize and manage their customer relationships.

**Impact:**
Account teams can now accurately reflect the support status of customers and presales environments. Organizations no longer have to misclassify accounts or use workarounds to track deals and trials that fall outside the standard support tier structure.

### Date Range Aggregation Labels Are Now Customizable

Custom label keys used in date range aggregations are now properly respected during generation and rendering, allowing you to control how date ranges appear in your search results.

**What Changed:**
Previously, custom label keys defined in date range aggregations (for example, my.custom.key) were ignored, and the system would instead concatenate the from and to date values, resulting in labels like "from_now-24h_to_now." Now, custom label keys are properly processed and displayed as configured.

**Impact:**
Search interfaces can display date ranges with meaningful, localized labels instead of showing technical date range syntax. This improves the user experience when browsing search results and makes it easier to build search experiences in multiple languages.

## Bug fixes

### Studio Designer Now Supports LTS 2023 and LTS 2025 Search Pages

Saving new or copied search drawer pages in Studio Designer now works correctly for LTS 2023 and LTS 2025 projects, eliminating a blocking validation error.

**What Changed:**
When working on LTS 2023 or LTS 2025 projects, Studio Designer would fail to save search drawer pages (for example, the default defaultSearchMenuPage or new copies) with the error "The element 'nuxeo-search-form' does not exist." The validation logic has been updated to properly recognize the search form component in these LTS versions, allowing pages to be saved without errors.

**Impact:**
Developers using LTS 2023 or LTS 2025 can now customize search drawer pages and create new search interfaces without encountering blocking validation errors. The previously broken workflow is now fully operational, unblocking design-time customization for these LTS versions.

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
