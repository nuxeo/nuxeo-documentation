---
"ft:title": "Nuxeo Aspera Release Notes"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-aspera-release-notes_index"
---
<!-- source: nxdoc\2023\nuxeo-aspera-release-notes\index.html -->

## What's New in Aspera for LTS 2023 (Version 2023.11.10)

This release includes new transfer status reporting, automated cleanup of old Transfer documents, and security fixes for dependencies.

## Released Changes

### Functional Enhancements

#### Partially Successful Transfer Status

Transfers that contain a mix of successfully imported and failed files now end with a new **Partially Successful** status instead of **Failed**. A transfer in which all files succeed remains **Completed**, and a transfer in which all files fail remains **Failed**.

- The Partially Successful status is shown only once processing has finished for all files in the transfer.
- The transfer view displays success and failure counters, along with per-file error messages.
- **Retry** reprocesses only the files that failed.
- A progress spinner is displayed while a completion or retry is running, and it is replaced by the final status as soon as it is known.
- Fixed an issue where a file that failed to import was still counted as in progress, causing a finished transfer to display an "Uploading" spinner next to its status.

**Note:** Folder uploads are not covered by this enhancement.

#### Automated Cleanup of Old Transfer Documents

Added an optional scheduled task that automatically removes old Transfer documents, helping keep the repository tidy for deployments with a high volume of Aspera uploads.

- Only Transfer documents in a terminal state (`completed` or `failed`) that are older than the configured retention period are eligible. In-progress transfers are never affected.
- Transfer documents are moved to the Nuxeo trash rather than permanently deleted, so they can be restored if needed. Files and documents created by the transfers are not affected.
- The feature is **disabled by default**, so existing deployments are unchanged after upgrading.
- Documents are cleaned up based on their last modification date. A transfer that was recently retried is not removed.

The task is configured in `nuxeo.conf`:

| Property | Description | Default |
| --- | --- | --- |
| `aspera.transfer.cleanup.enabled` | Enables or disables the cleanup task. | `false` |
| `aspera.transfer.cleanup.cronExpression` | How often the cleanup runs, as a cron expression. | Daily at 2 AM |
| `aspera.transfer.cleanup.retention` | Minimum age of a transfer before it is eligible, for example `365d`. | `365d` |
| `aspera.transfer.cleanup.states` | Lifecycle states to clean up. Only terminal states are accepted. | `completed,failed` |

Example:

```
aspera.transfer.cleanup.enabled=true
aspera.transfer.cleanup.cronExpression=0 0 2 * * ?
aspera.transfer.cleanup.retention=365d
```

### Security Improvements

#### Dependency Security Updates

Upgraded vulnerable npm dependencies in `nuxeo-aspera-web`, including `undici`, `ip-address`, `ws`, `moment`, `serialize-javascript`, and other libraries flagged by GitHub Dependabot. Most of the updated packages belong to the build and test toolchain.
