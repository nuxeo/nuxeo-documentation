---
"ft:title": "Hardening"
"ft:originId": "nuxeo_nuxeo-mcp-server_hardening_index"
---

## Limit Network Exposure and Privileges

- Treat every MCP client as a caller of the same configured Nuxeo account.
- Prefer a regular Nuxeo account with only the permissions needed for the intended documents and operations.
- Limit direct HTTP access to trusted callers: a private network alone does not establish that trust. When browsers can reach the endpoint, use an authenticating proxy that checks Host and Origin, and allow only the proxy to reach the listener over the network. Use TLS for remote access.
- Restrict `/health` too: it discloses the Nuxeo URL, username, authentication mode, upload policy, read-only setting and experimental-feature setting.
- Protect credentials and mounted secrets from local users and processes that should not read them.

Review the [repository Query DSL security limitations](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_tools-and-resources_index): where deployments rely on custom visibility policies, individual/group DENY entries, immediate ACL revocation or document permissions restricting aggregation results, disable repository Search Passthrough unless a custom filter enforces equivalent restrictions. Set `nuxeo.passthrough.elasticsearch.enabled=false` in the Nuxeo server's `nuxeo.conf` for OpenSearch 1 passthrough from v2025.13 or OpenSearch 2 from `nuxeo-search-client-opensearch2` 2025.5; wherever unavailable, including LTS 2023 and earlier LTS 2025 installs, use a prefix rule at the Nuxeo ingress or proxy to block the called endpoint `/site/es/nuxeo/_search`, including its context path (for example `/nuxeo/site/es/nuxeo/_search`). After changing `nuxeo.conf`, restart every Nuxeo node serving `NUXEO_URL`; verify that an authenticated POST through that URL using the configured Nuxeo account is denied by the configured control, not merely that the tool returns an error. A GET-only or unauthenticated check can be denied while the server's POST is still allowed.

The narrow `/site/es/nuxeo/_search` rule blocks only the route the MCP server uses, leaving other passthrough routes available; for a deployment-wide restriction, use the full `/site/es` deny below.

Include deployments granting Browse without Read in the disable criteria: the index filter uses Browse, so those accounts can receive indexed fields of documents they cannot fetch.

Repository-backed NXQL also filters on Browse, so `nuxeo_search_documents` can return titles, paths, property values (`metadata`) and counts of unreadable documents even with passthrough disabled; verify with a Browse-only test document and, if that visibility is unintended, do not grant Browse without Read to the MCP account.

Before applying the control, confirm the same authenticated POST succeeds as a baseline, then confirm the denial comes from that control; HTTP 403/404 can also mean missing access or a wrong URL.

Behind a load balancer, one POST tests only one backend; verify the control on every serving node for `nuxeo.conf` changes or at every applicable ingress for proxy rules.

The `nuxeo.conf` switch produces HTTP 400 with "ElasticSearch passthrough is disabled"; ingress rules typically produce 403/404, and unrelated HTTP 400 errors do not prove the control is active.

On LTS 2025 with OpenSearch 1 passthrough, the repository switch also blocks audit passthrough; to keep audit search, use the narrow repository ingress rule instead. The separate `nuxeo.passthrough.elasticsearch.audit.enabled=false` in `nuxeo.conf` is available for OpenSearch 1 from v2025.13 and OpenSearch 2 from `nuxeo-audit-opensearch2` 2025.5. On any version, denying the whole `/site/es` route (including the context path) at every Nuxeo ingress and preventing proxy bypass also disables audit Query DSL. Blocking `/site/es/nuxeo/_search` at a shared ingress affects every caller there, including the repository Query DSL guide's live field discovery.

Verify an audit block with an authenticated POST as an administrator who could query the audit index before the change, checking that the raw response shows the configured denial: regular accounts already fail, and a proxy 403 can look like a permission error in the tool.

A denied passthrough request does not cover NXQL searches, folder listings or other document adapter reads, such as the `@pp` page-provider adapter reachable through `nuxeo://` resources even in read-only mode, which may also be index-served; where individual/group DENY entries, immediate revocation or custom security policies not expressible in NXQL matter, route these reads to the repository or block them, and verify passthrough, NXQL search, folder listing and adapter reads separately. Index-backed NXQL can disclose counts for documents restricted by those custom policies; disabling passthrough alone does not cover them.

On write-enabled deployments, include Automation in these checks: `nuxeo_execute_operation` can run operations using page providers; use read-only mode when it is not needed.

To verify immediate revocation, establish a positive baseline on enabled read paths with the configured non-administrator identity, comparing returned documents, aggregations and every count field each exposes: `totalCount` (NXQL tool), paginated adapter totals (`resultsCount`, `totalSize`, `numberOfPages`, `pageCount` when present) and `hits.total` (Query DSL); `nuxeo_list_children` exposes no totals or aggregations. Verify blocked paths separately as denials; an unchanged empty result proves nothing. Revoke access and repeat immediately, including inherited access revoked on a parent folder: direct ACL changes can be indexed synchronously, while inherited changes are reindexed asynchronously. Where a search index is used, a pass requires the check to run during confirmed index lag.

When relying on a custom passthrough filter, separately verify that it rejects or restricts aggregation types that ignore the top-level query (see [Tools and Resources](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_tools-and-resources_index)).

Override defaults differ by hotfix: on LTS 2023, `REST_API_SEARCH_ADAPTER` is in the default list and v2023.41 added `ADAPTER_CURRENT_DOC_CHILDREN` and `ADAPTER_REST_API_SEARCH_ADAPTER`; on LTS 2025, v2025.13 replaced `REST_API_SEARCH_ADAPTER` with the prefixed entries and v2025.24 restored it. Check the effective override and remove whichever of `REST_API_SEARCH_ADAPTER` (NXQL search used by the server), `ADAPTER_REST_API_SEARCH_ADAPTER` and `ADAPTER_CURRENT_DOC_CHILDREN` are present, keeping other providers: `elasticsearch.override.pageproviders` on LTS 2023 or `nuxeo.search.pageproviders.override` on LTS 2025+ (see [LTS 2025.20 Release Notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-server-release-notes-2025-20_index)); on LTS 2023 the override applies only when Elasticsearch is enabled.

Removing a name only stops automatic replacement: check the effective page-provider definitions, since an explicit search-backed contribution still uses the index, and verify `nuxeo_search_documents` as well as both children paths.

Adapter page-provider names use `ADAPTER_` only from v2023.41 / v2025.13; before those hotfixes, prefixed override entries do not apply, so check the provider's contributed class instead.

From v2023.41 / v2025.13, `@pp/{name}` uses the overridden provider if `ADAPTER_{name}` is listed; on earlier hotfixes, check the contributed class instead of prefixed entries. On LTS 2025, an override selects the Search Service page provider, whose default backend follows the repository's default search index. An explicitly contributed provider can select its own search client or index; check each adapter provider's effective definition and selected backend, not only the repository default. Verify the providers the account can reach or block the adapter on the Nuxeo side and verify denial through an MCP resource read, since neither `NUXEO_MCP_READ_ONLY` nor a `/site/es` rule blocks adapter reads.

## Read-Only Mode

Set `NUXEO_MCP_READ_ONLY=true` to omit these tools from registration:

- `nuxeo_create_document`
- `nuxeo_update_metadata`
- `nuxeo_move_document`
- `nuxeo_delete_document`
- `nuxeo_execute_operation`

Clients cannot list or call those tools in read-only mode. The nine read tools remain available, subject to Nuxeo permissions and server capabilities. This setting limits the MCP interface; it does not reduce the Nuxeo account's permissions or isolate callers. `/health` reports `read_only`.

Read-only mode removes write tools, but resources still make requests as the configured account, including passthrough POSTs for either Query DSL guide's field discovery; the write boundary is the account's Nuxeo permissions, not the HTTP method, so use an account without write permissions where writes must be impossible.

## Local Upload Policy

The `file_path` parameter of `nuxeo_create_document` and `nuxeo_execute_operation` refers to a file **inside the container**, not on the client's machine. `nuxeo_execute_operation` uploads it only when `input_type="file"`; otherwise `file_path` is ignored and the operation runs without the file. With `input_type="file"` and an empty or missing `file_path`, the operation still runs without input rather than being rejected, so supply a nonempty path. Host files are reachable only through a mount. Uploading a local file can expose its contents through Nuxeo.

| Transport | `NUXEO_MCP_UPLOAD_DIR` Unset | Folder Set |
|---|---|---|
| stdio | Any regular file readable inside the container | Only regular files inside the folder |
| HTTP | Local file uploads refused | Only regular files inside the folder |

Configure an existing upload folder containing only files intended for sharing. A nonexistent folder stops startup; an empty or whitespace-only `NUXEO_MCP_UPLOAD_DIR` is treated as unset. Relative paths are resolved from that folder; absolute paths must also remain inside it. Containment is checked after resolving `..` and symlinks to real paths. A symlink resolving outside the folder is refused.

Setting `NUXEO_MCP_UPLOAD_DIR` enables container-local uploads over HTTP when write tools are enabled; leave it unset for HTTP unless uploads are needed. With write tools enabled over stdio, set it to a dedicated read-only mount even when uploads are not needed: otherwise uploads can read any regular file readable inside the container, including credentials, which permission to act as the account does not imply permission to read. Ensure UID 1200 can read the mount, and keep it separate from credentials and secrets.

Only trusted parties may write to the upload folder. The server checks a path and later reopens the file for upload, so a local writer could swap the file or symlink between those steps. Realpath containment is not protection against such a writer.

`/health` is served only over HTTP and reports `file_path` as `upload_dir` or `disabled`, without revealing the upload folder path; `any` is the stdio-only policy, visible in the startup log. Review [Authentication](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_authentication_index) for the shared-identity limits.
