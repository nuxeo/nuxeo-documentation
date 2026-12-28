---
"ft:title": "LTS 2023.58 / LTS 2023-HF58"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-58_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes-2023-58\index.html -->

## What's New in LTS 2023.58 / LTS 2023-HF58

### Do Not Warn for Unknown Dependency on Conflict Package in Offline Mode

No more Unknown dependency warnings for conflicting packages when installing packages offline.

When running `nuxeoctl mp-install` in offline mode, packages referenced as conflicts by installed packages but not available locally (for example, `nuxeo-audit-opensearch1` and `nuxeo-search-client-opensearch1`, conflicting with the installed `opensearch2` packages) are no longer reported as `Unknown dependency` warnings, but logged at debug level. Unknown dependencies, and unknown conflicts in online mode, are still logged as warnings.

### Add Thundering Herd Protection to DirectoryCache Entry Loading

Added thundering herd protection to directory cache entry loading.

On a directory cache miss, for example right after a cache invalidation or entry expiration, concurrent requests for the same entry now load it only once from the directory backend: `DirectoryCache#getEntry` relies on the single-flight `Cache#computeIfAbsent` API, and the other requests wait for the result. This prevents excessive memory consumption and backend load when expensive entries, such as groups with a very large number of members, are reloaded under concurrency.

### Security Fixes

This release also contains security fixes.
