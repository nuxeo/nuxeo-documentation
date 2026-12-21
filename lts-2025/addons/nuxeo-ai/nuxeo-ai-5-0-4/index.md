---
"ft:title": "Nuxeo AI 5.0.4"
"ft:originId": "nuxeo_nxdoc_nuxeo-ai-5-0-4_index"
---
<!-- source: nxdoc\nuxeo-ai-5-0-4\index.html -->

## What's New in Nuxeo AI (version 5.0.4)

Nuxeo AI 5.0.4 (Nuxeo Server LTS 2025) is a maintenance release. It resolves an issue that caused Content Intelligence to return outdated results after a configuration change, and it restores AWS Rekognition video enrichment on LTS 2025.

## Bug Fixes

### Content Intelligence Now Respects Configuration Changes

Previously, if you changed an enrichment setting (for example, lowering `maxWordCount` to get shorter summaries) and re-enriched the same file, the `nuxeo-ai-content-intelligence` addon returned the earlier cached result instead of calling the service again with your new settings.

Enrichment results are now cached per configuration. Changing settings such as the enrichment actions, `maxWordCount`, or similar-metadata options triggers a fresh enrichment, while repeat enrichments with an unchanged configuration continue to be served from the cache. <br>

### AWS Rekognition Video Enrichment Restored on LTS 2025

On Nuxeo Server LTS 2025 with S3 storage, video enrichment through AWS Rekognition failed for every uploaded video, and no tags or enrichment data were produced. Image enrichment was not visibly affected.

This release fixes the underlying issues, and video enrichment now works end to end on LTS 2025 with S3 storage (upload, Rekognition job, SNS notification, and results saved on the document):

- **S3 storage detection** — The addon now correctly recognizes S3 storage on LTS 2025.
- **SNS subscription at startup** — The addon now subscribes to your Rekognition SNS topic reliably, so you no longer see a `Could not subscribe to SNS topic` warning at startup.
- **Rekognition notifications** — Video jobs are now sent with the notification channel they need, so job results are delivered back to Nuxeo.
- **Callback handling** — Asynchronous video results are now stored correctly when the Rekognition callback is received.

All five video analyses — labels, faces, celebrities, unsafe content, and segments — return their results in `enrichment:items`. Results typically arrive within 5 to 15 minutes, depending on the length of the video. <br>

## Upgrade Notes

- No configuration changes are required to benefit from these fixes.
- Nuxeo AI 5.0.4 requires Nuxeo Server LTS 2025.27 or later. This requirement was introduced with Nuxeo AI 5.0.3.
- AWS video enrichment requires S3 binary storage, a Rekognition role ARN, and an SNS topic ARN to be configured.

## Installation

Install the `nuxeo-ai-core` package first, then the `nuxeo-ai-aws` package, and restart the server:

```
nuxeoctl mp-install nuxeo-ai-core
nuxeoctl mp-install nuxeo-ai-aws
```

To use AWS video enrichment, make sure the following are set in your `nuxeo.conf`:

```
nuxeo.ai.video.enabled=true
nuxeo.enrichment.aws.video=true
```

## Requirements

- Nuxeo Server LTS 2025.27 or later
- AWS video enrichment: S3 binary storage, an AWS Rekognition role, and an SNS topic
- `nuxeo-ai-content-intelligence`: valid Hyland Content Innovation Cloud credentials
