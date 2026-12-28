---
"ft:title": "Nuxeo Server LTS 2025 Release Notes"
"ft:originId": "nuxeo_nxdoc_nuxeo-server-release-notes_index"
---
<!-- source: nxdoc\nuxeo-server-release-notes\index.html -->

This page relates to the release notes of Nuxeo Server and related addons for LTS 2025 cycle. It will list the improvements and features that are successively shipped with the 2025.x releases.

!!! Tip
    **Upgrade Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_upgrade-from-lts-2023-to-lts-2025_index) to transition to this version.


## What's New in LTS 2025.30 / LTS 2025-HF30

### User and Group Searches Find Nothing When the Keyword Has Several Words

User and group searches match each word of a multi-word keyword.

User search, group search, and the group member filter (`/user/search`, `/group/search`, `/group/{id}/@users?q=`, and the Web UI Users & Groups page) now also find entries where each word of the keyword matches one of the search fields, in any order. For example, John Doe and Doe John both find John Doe.

- Matching follows the directory's `substringMatchType`. With the default subinitial, each word must match the start of a field.
- Matching follows the directory's substringMatchType. With the default subinitial, each word must match the start of a field.
- Repeated words are ignored. Beyond 5 distinct words, only the whole keyword is matched, which limits the load on the directory backend.
- Works with SQL, MongoDB, LDAP, and multiple directories.

### Do Not Warn for Unknown Dependency on Conflict Package in Offline Mode

No more Unknown dependency warnings for conflicting packages when installing packages offline.

When running `nuxeoctl mp-install` in offline mode, packages referenced as conflicts by installed packages but not available locally (for example, `nuxeo-audit-opensearch1` and `nuxeo-search-client-opensearch1`, conflicting with the installed `opensearch2` packages) are no longer reported as `Unknown dependency` warnings, but logged at debug level. Unknown dependencies, and unknown conflicts in online mode, are still logged as warnings.

### Overriding a @WebObject by Type Name Is No Longer Deterministic in LTS 2025 (Web Types Collected in a HashSet): ClassCastException and Ignored Overrides

Restored deterministic WebEngine web type registration order.

WebEngine registers the web types of a module (`@WebObject`, `@WebAdapter`) following the bundle entries order again and keeps the first class declaring a given type, so the class serving the requests no longer changes between server starts.

A fragment bundle overrides a web type of its host when the host bundle declares the `Nuxeo-AllowOverride: true` manifest header, otherwise the host class wins and the ignored fragment class is logged at `WARN` level.

### Fix S3 Direct Upload for Big Files With Unknown MIME Type

Files uploaded with S3 direct upload no longer fail at the end of the upload when they have no MIME type.

### Multi-Directory Query Drops or Fails on Predicates Spanning Subdirectories

Multi-directory queries spanning several subdirectories return complete results.

Queries on a multi-directory that combine fields from different subdirectories no longer miss entries or fail:

- An OR returns the matches of one side when the other side matches nothing. Before, it returned nothing.
- A query with three or more conditions no longer fails with `No column: … for directory: …` when its first conditions target the same subdirectory.
- A condition on the `id` is no longer evaluated on an optional subdirectory, so entries without a row there are found.

### Add Thundering Herd Protection to DirectoryCache Entry Loading

Added thundering herd protection to directory cache entry loading.

On a directory cache miss, for example right after a cache invalidation or entry expiration, concurrent requests for the same entry now load it only once from the directory backend: `DirectoryCache#getEntry` relies on the single-flight `Cache#computeIfAbsent` API, and the other requests wait for the result. This prevents excessive memory consumption and backend load when expensive entries, such as groups with a very large number of members, are reloaded under concurrency.

### Use Single-Flight Cache#computeIfAbsent in Nuxeo Drive and LiveConnect Cache Loading

Added thundering herd protection to Nuxeo Drive and LiveConnect cache loading.

On a cache miss, for example right after a cache invalidation or entry expiration, concurrent requests for the same Nuxeo Drive synchronization roots, collection synchronization root members, LiveConnect files or Google Drive API responses now load them only once: `NuxeoDriveManagerImpl` and `AbstractLiveConnectBlobProvider` rely on the single-flight `Cache#computeIfAbsent` API, and the other requests wait for the result. This reduces repository queries and external API calls under concurrency. LiveConnect blob providers can use the new `AbstractLiveConnectBlobProvider#computeIfAbsentInCache(String, IOSupplier)` helper for their own cached calls.

### Security Fixes

This release also contains security fixes.

!!! Tip
    **Upgrade Notes:** Refer to the [LTS 2025 upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_hotfixes-installation-notes-for-nuxeo-platform-lts-2025_index) to transition to this version.


### LTS 2025 Release Notes summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Version</th>
<th>Release date</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-30_index">LTS 2025.30 / 2025-HF30</a></td>
<td>2026-12-07</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-29_index">LTS 2025.29 / 2025-HF29</a></td>
<td>2026-11-19</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-28_index">LTS 2025.28 / 2025-HF28</a></td>
<td>2026-11-16</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-27_index">LTS 2025.27 / 2025-HF27</a></td>
<td>2026-10-26</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-26_index">LTS 2025.26 / 2025-HF26</a></td>
<td>2026-10-05</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-25_index">LTS 2025.25 / 2025-HF25</a></td>
<td>2026-09-14</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-24_index">LTS 2025.24 / 2025-HF24</a></td>
<td>2026-08-24</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-23_index">LTS 2025.23 / 2025-HF23</a></td>
<td>2026-08-03</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-22_index">LTS 2025.22 / 2025-HF22</a></td>
<td>2026-07-21</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-21_index">LTS 2025.21 / 2025-HF21</a></td>
<td>2026-06-22</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-20_index">LTS 2025.20 / 2025-HF20</a></td>
<td>2026-06-01</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-19_index">LTS 2025.19 / 2025-HF19</a></td>
<td>2026-05-11</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-18_index">LTS 2025.18 / 2025-HF18</a></td>
<td>2026-04-20</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-17_index">LTS 2025.17 / 2025-HF17</a></td>
<td>2026-03-30</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-16_index">LTS 2025.16 / 2025-HF16</a></td>
<td>2026-03-09</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-15_index">LTS 2025.15 / 2025-HF15</a></td>
<td>2026-02-16</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-14_index">LTS 2025.14 / 2025-HF14</a></td>
<td>2026-01-26</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-13_index">LTS 2025.13 / 2025-HF13</a></td>
<td>2026-01-12</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-12_index">LTS 2025.12 / 2025-HF12</a></td>
<td>2025-12-15</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-11_index">LTS 2025.11 / 2025-HF11</a></td>
<td>2025-11-24</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-10_index">LTS 2025.10 / 2025-HF10</a></td>
<td>2025-11-03</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-9_index">LTS 2025.9 / 2025-HF09</a></td>
<td>2025-10-13</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-8_index">LTS 2025.8 / 2025-HF08</a></td>
<td>2025-09-22</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-7_index">LTS 2025.7 / 2025-HF07</a></td>
<td>2025-09-01</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-6_index">LTS 2025.6 / 2025-HF06</a></td>
<td>2025-08-11</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-5_index">LTS 2025.5 / 2025-HF05</a></td>
<td>2025-07-21</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-4_index">LTS 2025.4 / 2025-HF04</a></td>
<td>2025-06-30</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-3_index">LTS 2025.3 / 2025-HF03</a></td>
<td>2025-06-02</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-2_index">LTS 2025.2 / 2025-HF02</a></td>
<td>2025-05-12</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-1_index">LTS 2025.1 / 2025-HF01</a></td>
<td>2025-04-21</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-0_index">LTS 2025.0 / 2025-HF0</a></td>
<td>2025-03-31</td>
</tr>
</tbody>
</table>
