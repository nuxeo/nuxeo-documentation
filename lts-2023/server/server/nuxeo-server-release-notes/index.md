---
"ft:title": "Nuxeo Server LTS 2023 Release Notes"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes\index.html -->

This page relates to the release notes of Nuxeo Server and related addons for LTS 2023 cycle. It will list the improvements and features that are successively shipped with the 2021.x releases.

!!! Tip
    **Upgrade Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_upgrade-from-lts-2021-to-lts-2023_index) to transition to this version.


## What's New in LTS 2023.58 / LTS 2023-HF58

### Do Not Warn for Unknown Dependency on Conflict Package in Offline Mode

No more Unknown dependency warnings for conflicting packages when installing packages offline.

When running `nuxeoctl mp-install` in offline mode, packages referenced as conflicts by installed packages but not available locally (for example, `nuxeo-audit-opensearch1` and `nuxeo-search-client-opensearch1`, conflicting with the installed `opensearch2` packages) are no longer reported as `Unknown dependency` warnings, but logged at debug level. Unknown dependencies, and unknown conflicts in online mode, are still logged as warnings.

### Add Thundering Herd Protection to DirectoryCache Entry Loading

Added thundering herd protection to directory cache entry loading.

On a directory cache miss, for example right after a cache invalidation or entry expiration, concurrent requests for the same entry now load it only once from the directory backend: `DirectoryCache#getEntry` relies on the single-flight `Cache#computeIfAbsent` API, and the other requests wait for the result. This prevents excessive memory consumption and backend load when expensive entries, such as groups with a very large number of members, are reloaded under concurrency.

### Security Fixes

This release also contains security fixes.

!!! Tip
    **Upgrade Notes:** Refer to the [LTS 2023 upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_hotfixes-installation-notes-for-nuxeo-platform-lts-2023_index) to transition to this version.


### LTS 2023 Release Notes summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Version</th>
<th>Release date</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-58_index">LTS 2023.58 / 2023-HF58</a></td>
<td>2026-12-07</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-57_index">LTS 2023.57 / 2023-HF57</a></td>
<td>2026-11-19</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-56_index">LTS 2023.56 / 2023-HF56</a></td>
<td>2026-11-16</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-55_index">LTS 2023.55 / 2023-HF55</a></td>
<td>2026-10-26</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-54_index">LTS 2023.54 / 2023-HF54</a></td>
<td>2026-10-05</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-53_index">LTS 2023.53 / 2023-HF53</a></td>
<td>2026-09-14</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-52_index">LTS 2023.52 / 2023-HF52</a></td>
<td>2026-08-24</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-51_index">LTS 2023.51 / 2023-HF51</a></td>
<td>2026-08-03</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-50_index">LTS 2023.50 / 2023-HF50</a></td>
<td>2026-07-21</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-49_index">LTS 2023.49 / 2023-HF49</a></td>
<td>2026-06-22</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-48_index">LTS 2023.48 / 2023-HF48</a></td>
<td>2026-06-01</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-47_index">LTS 2023.47 / 2023-HF47</a></td>
<td>2026-05-11</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-46_index">LTS 2023.46 / 2023-HF46</a></td>
<td>2026-04-20</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-45_index">LTS 2023.45 / 2023-HF45</a></td>
<td>2026-03-30</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-44_index">LTS 2023.44 / 2023-HF44</a></td>
<td>2026-03-09</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-43_index">LTS 2023.43 / 2023-HF43</a></td>
<td>2026-02-16</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-42_index">LTS 2023.42 / 2023-HF42</a></td>
<td>2026-01-26</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-41_index">LTS 2023.41 / 2023-HF41</a></td>
<td>2026-01-12</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-40_index">LTS 2023.40 / 2023-HF40</a></td>
<td>2025-12-15</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-39_index">LTS 2023.39 / 2023-HF39</a></td>
<td>2025-11-24</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-38_index">LTS 2023.38 / 2023-HF38</a></td>
<td>2025-11-03</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-37_index">LTS 2023.37 / 2023-HF37</a></td>
<td>2025-10-13</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-36_index">LTS 2023.36 / 2023-HF36</a></td>
<td>2025-09-22</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-35_index">LTS 2023.35 / 2023-HF35</a></td>
<td>2025-09-01</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-34_index">LTS 2023.34 / 2023-HF34</a></td>
<td>2025-08-11</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-33_index">LTS 2023.33 / 2023-HF33</a></td>
<td>2025-07-21</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-32_index">LTS 2023.32 / 2023-HF32</a></td>
<td>2025-06-30</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-31_index">LTS 2023.31 / 2023-HF31</a></td>
<td>2025-06-02</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-30_index">LTS 2023.30 / 2023-HF30</a></td>
<td>2025-05-12</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-29_index">LTS 2023.29 / 2023-HF29</a></td>
<td>2025-04-21</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-28_index">LTS 2023.28 / 2023-HF28</a></td>
<td>2025-03-31</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-27_index">LTS 2023.27 / 2023-HF27</a></td>
<td>2025-03-10</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-26_index">LTS 2023.26 / 2023-HF26</a></td>
<td>2025-02-17</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-25_index">LTS 2023.25 / 2023-HF25</a></td>
<td>2025-01-27</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-24_index">LTS 2023.24 / 2023-HF24</a></td>
<td>2025-01-06</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-23_index">LTS 2023.23 / 2023-HF23</a></td>
<td>2024-12-16</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-22_index">LTS 2023.22 / 2023-HF22</a></td>
<td>2024-11-25</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-21_index">LTS 2023.21 / 2023-HF21</a></td>
<td>2024-11-04</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-20_index">LTS 2023.20 / 2023-HF20</a></td>
<td>2024-10-14</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-19_index">LTS 2023.19 / 2023-HF19</a></td>
<td>2024-09-23</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-18_index">LTS 2023.18 / 2023-HF18</a></td>
<td>2024-09-09</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-17_index">LTS 2023.17 / 2023-HF17</a></td>
<td>2024-08-26</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-16_index">LTS 2023.16 / 2023-HF16</a></td>
<td>2024-08-12</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-15_index">LTS 2023.15 / 2023-HF15</a></td>
<td>2024-07-22</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-14_index">LTS 2023.14 / 2023-HF14</a></td>
<td>2024-07-08</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-13_index">LTS 2023.13 / 2023-HF13</a></td>
<td>2024-06-10</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-12_index">LTS 2023.12 / 2023-HF12</a></td>
<td>2024-05-20</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-11_index">LTS 2023.11 / 2023-HF11</a></td>
<td>2024-04-29</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-10_index">LTS 2023.10 / 2023-HF10</a></td>
<td>2024-04-08</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-9_index">LTS 2023.9 / 2023-HF09</a></td>
<td>2024-03-18</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-8_index">LTS 2023.8 / 2023-HF08</a></td>
<td>2024-02-26</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-7_index">LTS 2023.7 / 2023-HF07</a></td>
<td>2024-02-05</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-6_index">LTS 2023.6 / 2023-HF06</a></td>
<td>2024-01-17</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-5_index">LTS 2023.5 / 2023-HF05</a></td>
<td>2023-12-18</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-4_index">LTS 2023.4 / 2023-HF04</a></td>
<td>2023-11-06</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-3_index">LTS 2023.3 / 2023-HF03</a></td>
<td>2023-09-25</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-2_index">LTS 2023.2 / 2023-HF02</a></td>
<td>2023-09-04</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-1_index">LTS 2023.1 / 2023-HF01</a></td>
<td>2023-08-14</td>
</tr>
</tbody>
</table>
