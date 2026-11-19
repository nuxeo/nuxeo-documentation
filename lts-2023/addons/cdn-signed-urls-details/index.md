---
"ft:title": "CDN Signed URLs Details"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2023"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_2023_cdn-signed-urls-details_index"
---
<!-- source: nxdoc\2023\cdn-signed-urls-details\index.html -->

CDN signed URLs let users share **stored blobs** (main file and existing picture views such as OriginalJPEG and FullHD) through Amazon CloudFront without routing downloads through the Nuxeo server. URLs are signed and time-limited; end users access content directly from CloudFront edge locations.

This page covers prerequisites and `nuxeo.conf` configuration. For the end-user workflow (**Share → Create CDN URL**), see [Nuxeo Media Manipulation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-media-manipulation_index).

## Prerequisites

Before enabling CDN signed URL sharing, ensure that the following criteria are met:

- **Nuxeo Platform** — LTS 2023 (or the platform version supported by your Media Manipulation package)
- **[Amazon S3 Online Storage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_amazon-s3-online-storage_index)** — binaries stored in S3 via `S3BlobProvider`
- **[Amazon CloudFront](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_amazon-cloudfront-distribution_index)** — distribution in front of the S3 bucket, with **Restrict Viewer Access** enabled so objects require signed URLs
- **CloudFront signing key** — Key Pair ID and private key file mounted on every Nuxeo node
- **Nuxeo Media Manipulation** add-on is installed

Picture view generations for **OriginalJpeg** and **FullHD** must be enabled if you intend to share those renditions.

## Overview

When S3 and CloudFront are configured, users generate CDN signed URLs from the **Share** card in the Media Manipulation dialog:

1. Select the blob to share from **Select a Value** (main file or an existing picture view).
2. Click **Create CDN URL**.
3. Copy the generated URL.

Nuxeo signs the URL. Subsequent downloads are served by CloudFront, not by Nuxeo. Optional date fields in the Share card control **document permissions** in Nuxeo; **URL validity** is governed solely by the CloudFront signature expiration.

**Important:** CDN signed URLs apply to **stored blobs only**. On-the-fly crop, resize, or format changes from the manipulation dialog are not included. Use **Download as** or **Save** to persist a transformation first, then share the resulting blob if needed.

## Nuxeo Configuration

Add the following to `nuxeo.conf`:

```
# S3 binary storage (required)
nuxeo.core.binarymanager=org.nuxeo.ecm.blob.s3.S3BlobProvider
nuxeo.s3storage.bucket=<your-bucket-name>

# CloudFront signing (required for CDN delivery)
nuxeo.s3storage.cloudfront.enabled=true
nuxeo.s3storage.cloudfront.distribDomain=<your-cloudfront-domain>
nuxeo.s3storage.cloudfront.distribId=<cloudfront-distribution-id>
nuxeo.s3storage.cloudfront.privKey=/etc/nuxeo/cloudfront/pk-<Key-Pair-Id>.pem
nuxeo.s3storage.cloudfront.privKeyId=<Key-Pair-Id>
nuxeo.s3storage.cloudfront.bucket.prefix=binaries

# Media Manipulation — enable CDN URL sharing in the Share card
nuxeo.media.downloadlinks.cloudfront.enabled=true

# Signed URL lifetime (default: 3600 seconds / 1 hour)
nuxeo.s3storage.cloudfront.expiration.seconds=3600
```

Restart Nuxeo after changing these properties. Mount the private key file at the same path on **all** Nuxeo nodes in the cluster.

You do not need `nuxeo.aws.accessKeyId` and `nuxeo.aws.secretKey` when using IAM instance roles for S3 access.

### Configuration reference

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nuxeo.s3storage.cloudfront.enabled</code></td>
<td>Enables CloudFront signed URL generation at the S3 storage layer.</td>
</tr>
<tr>
<td><code>nuxeo.media.downloadlinks.cloudfront.enabled</code></td>
<td>Enables <strong>Create CDN URL</strong> in the Media Manipulation Share card.</td>
</tr>
<tr>
<td><code>nuxeo.s3storage.cloudfront.distribDomain</code></td>
<td>CloudFront distribution domain (for example <code>d111111abcdef8.cloudfront.net</code>).</td>
</tr>
<tr>
<td><code>nuxeo.s3storage.cloudfront.distribId</code></td>
<td>CloudFront distribution ID.</td>
</tr>
<tr>
<td><code>nuxeo.s3storage.cloudfront.privKey</code></td>
<td>Filesystem path to the CloudFront private key (<code>.pem</code>).</td>
</tr>
<tr>
<td><code>nuxeo.s3storage.cloudfront.privKeyId</code></td>
<td>CloudFront Key Pair ID (<code>K...</code> for Key Groups, <code>APK...</code> for Trusted Signers).</td>
</tr>
<tr>
<td><code>nuxeo.s3storage.cloudfront.bucket.prefix</code></td>
<td>S3 key prefix where binaries are stored (default: <code>binaries</code>).</td>
</tr>
<tr>
<td><code>nuxeo.s3storage.cloudfront.expiration.seconds</code></td>
<td>Signed URL validity in seconds (default: <code>3600</code>).</td>
</tr>
</tbody>
</table>

## CloudFront Signing — Key Groups and Trusted Signers

Nuxeo supports both modern and legacy AWS CloudFront signing setups:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Signing approach</th>
<th>Key-Pair-Id format</th>
<th>Private key format</th>
<th>PEM header</th>
</tr>
</thead>
<tbody>
<tr>
<td>Key Groups (modern)</td>
<td><code>K...</code></td>
<td>PKCS#8</td>
<td><code>-----BEGIN PRIVATE KEY-----</code></td>
</tr>
<tr>
<td>Trusted Signers (legacy)</td>
<td><code>APK...</code></td>
<td>PKCS#1</td>
<td><code>-----BEGIN RSA PRIVATE KEY-----</code></td>
</tr>
</tbody>
</table>

Store the private key at the path configured in `nuxeo.s3storage.cloudfront.privKey` (for example `/etc/nuxeo/cloudfront/pk-<Key-Pair-Id>.pem`).

For CloudFront distribution settings (Restrict Bucket Access, Query String Forwarding, Restrict Viewer Access), follow [Amazon CloudFront](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_amazon-cloudfront-distribution_index).

## Lambda@Edge Migration

When `nuxeo.s3storage.cloudfront.privKey` and `nuxeo.s3storage.cloudfront.privKeyId` are configured, Nuxeo signs CloudFront URLs directly. Customers who previously used **Lambda@Edge** for URL signing can remove it after validating Nuxeo-generated signed URLs in production:

1. Configure `nuxeo.conf` as above and confirm signed URLs return `200 OK`.
2. Remove the Lambda@Edge association from the CloudFront distribution once Nuxeo signing is confirmed.

## Link Lifetime

Signed URL expiration defaults to **3600 seconds (1 hour)** via `nuxeo.s3storage.cloudfront.expiration.seconds`. Increase this value to extend link validity (for example `7200` for two hours).

Revocation before expiration is **not supported** from the UI or via API. A signed URL remains valid until its CloudFront signature expires.

## Known Limitations

- CDN signed URLs are limited to **stored blobs** (main file and picture views); on-the-fly transformations cannot be shared via CDN URL.
- Signed URLs **cannot be revoked** before their CloudFront signature expires.
- **New** CDN signed URLs cannot be generated while Nuxeo is unavailable (signing happens on the server).
- Links **already issued** can continue to work until they expire, even if Nuxeo is temporarily down.
- Not intended for permanent public URLs or CDN-based on-the-fly image transformation (see [Future Scope](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-media-manipulation_index) on the main page).
- Requires S3-backed blob storage and a CloudFront distribution configured for signed access.

When the underlying blob changes, create a **new** CDN URL so consumers access the updated content.

## Frequently Asked Questions

**Does the CDN signed URL replace the original asset in Nuxeo?**

No. Nuxeo remains the system of record. The feature changes how a stored blob is delivered publicly, not where it is managed.

**How long does a CDN signed URL remain valid?**

By default, about one hour. Configure `nuxeo.s3storage.cloudfront.expiration.seconds` to change the duration.

**Can I revoke a CDN signed URL before it expires?**

No. If you need stronger revocation control, use Nuxeo's classic authenticated download or public link models instead.

**What happens if the file is updated?**

Create a new CDN URL for the updated blob. Existing signed URLs continue to serve the version that was stored when the URL was generated, until they expire.

**Will CDN signed URLs work if Nuxeo is down?**

Already-created links can keep working until they expire. New URLs cannot be generated while Nuxeo is unavailable.
