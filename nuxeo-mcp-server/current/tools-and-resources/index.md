---
"ft:title": "Tools and Resources"
"ft:originId": "nuxeo_nuxeo-mcp-server_tools-and-resources_index"
---

This reference describes the interface planned for **2026.0**: 14 tools, seven resource registrations (including templates), and one prompt. Read-only mode exposes nine tools instead.

## Tools

The tool names and safety annotations below match 2026.0. Annotations are client hints, not permission checks. The index's permission filter can count, aggregate or (for Query DSL) return documents that individual/group DENY entries or recent revocations should hide, while NXQL hits re-read through the repository may be filtered even though `totalCount` still reflects the index. The read-only annotation also determines whether a tool is registered in read-only mode. Open-world (`openWorldHint`) means the tool may interact with an open set of external entities; it is a client hint, not schema validation.

| Tool | Read-only | Destructive | Open-world | Purpose |
|---|---|---|---|---|
| `nuxeo_create_document` | no | no | no | Create a document with an optional upload stored as the main file (`file:content`), requiring the document type to have the `file` schema. Read it back to confirm creation; search can lag. |
| `nuxeo_delete_document` | no | yes | no | Permanently deletes the document by UID (bypasses the trash). To delete by path, first retrieve the UID. |
| `nuxeo_execute_operation` | no | yes | yes | Execute a named Nuxeo Automation operation with parameters and input. |
| `nuxeo_get_document` | yes | no | no | Return a Markdown metadata summary by default; nonempty object-valued properties appear as `*Complex object*`, without their complex values. `as_resource`, `fetch_blob`, `conversion_format`, then `rendition` take precedence in that order and replace the response, so make separate calls for metadata and file content. `as_resource` returns only a `nuxeo://<uid>` URI; MCP `resources/read` returns formatted metadata, not file bytes. File modes require Content-Disposition, Content-Type and numeric Content-Length from Nuxeo; the blob/rendition resource fallback works without Content-Length but still needs Content-Disposition and Content-Type for a typed file, so restore either if stripped by a proxy or download directly. For `fetch_blob`, `conversion_format` and `rendition`, images return as MCP image content; other files arrive as text content without a MIME type, with UTF-8 text as-is and other bytes base64-encoded. The text form does not mark which encoding it uses, so clients cannot reliably reconstruct the bytes. References are UIDs only for canonical UUIDv4 strings; for other ID formats, pass the full repository path, which is resolved before selecting the response. To preserve the main file's bytes and MIME type, read `nuxeo://<uid>@blob/blobholder:0` (or `nuxeo://<path>@blob/blobholder:0` for other ID formats, writing the resource path without a leading slash), or download directly from Nuxeo if the path contains `@`. |
| `nuxeo_get_metadata_schema` | yes | no | no | Retrieve schema definitions. |
| `nuxeo_get_repository_info` | yes | no | no | Retrieve repository information. |
| `nuxeo_list_children` | yes | no | no | Return one page of folder children using Nuxeo's default children-listing page size, with no paging or indication that more children exist. `ref` is a UID only for canonical UUIDv4 strings; otherwise it is a path, so pass the full repository path for other folder ID formats. For large folders, use `nuxeo_search_documents` with paging, the usual exclusions and a stable sort: `SELECT * FROM Document WHERE ecm:parentId = '<uid>' AND ecm:mixinType != 'HiddenInNavigation' AND ecm:isProxy = 0 AND ecm:isVersion = 0 AND ecm:isTrashed = 0 ORDER BY ecm:uuid`. Increment `page_index` until `hasMore` is false, subject to the index result-window limit below. |
| `nuxeo_list_document_types` | yes | no | no | Retrieve document types and associated schemas. |
| `nuxeo_list_operations` | yes | no | no | Discover available Automation operations and their parameters. |
| `nuxeo_move_document` | no | yes | no | Move a document by UID under `target_path`, optionally with `new_name`. Repeating the call can rename it. |
| `nuxeo_search_audit_with_query_dsl` | yes | no | yes | Search the audit index with Query DSL; administrators only. |
| `nuxeo_search_documents` | yes | no | no | Search with NXQL and return a normalized envelope. |
| `nuxeo_search_documents_with_query_dsl` | yes | no | yes | Search the repository index with Query DSL for aggregations, highlighting and sorting. |
| `nuxeo_update_metadata` | no | yes | no | Update properties by UID or path (provide one, not both). |

### Permissions and Operation Breadth

Most tools do not require administrator privileges, but the configured account still needs the Nuxeo permissions for each request.

- Repository Query DSL search always requests the index named `nuxeo` at `/site/es/nuxeo/_search` and needs passthrough access for the account; on LTS 2025, the repository index must be served by `nuxeo-search-client-opensearch1` or `nuxeo-search-client-opensearch2`, not another search client package. If the repository index has another name, use NXQL.
- Audit Query DSL search calls `/site/es/audit/_search` and is administrator-only: on LTS 2023 it needs the Elasticsearch audit backend with `/site/es/audit` passthrough; on LTS 2025 it needs both an OpenSearch search client package providing REST passthrough and an audit backend package, `nuxeo-audit-opensearch1` (also covering Elasticsearch 7.x–8.x) or `nuxeo-audit-opensearch2` (see [Audit](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index)); the audit package alone does not provide that route.

On LTS 2025 with OpenSearch 1, audit passthrough requests use the repository's search client, so the audit index must be reachable from the repository search cluster.

NXQL search with `nuxeo_search_documents` avoids the passthrough route and helps when it is blocked or disabled, but still fails if its configured search index is unavailable; configure repository-backed NXQL in that case. Permission and unavailable-backend errors are surfaced to the client.

Repository Query DSL results and aggregations follow the platform's default passthrough filter: indexed ACLs only, without custom security policies. Administrator accounts bypass that indexed-ACL filter; use a regular non-administrator account as recommended in [Authentication](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_authentication_index). See [Search Passthrough](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_elasticsearch-passthrough_index) (LTS 2025) or [Elasticsearch Passthrough](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_elasticsearch-passthrough_index) (LTS 2023).

The index filter uses Browse permission, so accounts granted Browse without Read can receive indexed fields of documents they cannot fetch; include these deployments in the [passthrough disable guidance](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_hardening_index).

The index's simplified-ACL permission filter does not enforce individual/group DENY entries and can lag after folder permission changes, so index-backed reads may count, aggregate or (for Query DSL) return hidden documents even when repository re-reads filter NXQL hits without correcting `totalCount` (see [Search Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_elasticsearch-indexing-logic_index), LTS 2025, and [Elasticsearch Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_elasticsearch-indexing-logic_index), LTS 2023).

The default filter applies ACLs to the top-level query; aggregations that ignore it, such as global aggregations, are not restricted by that filter and are not rejected by the server. See [Hardening](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_hardening_index) for disabling or blocking repository passthrough.

A folder's own ACL update may be indexed synchronously, while inherited updates on descendants are reindexed asynchronously; test descendants, not only the folder, since revoked access can remain in Query DSL results and aggregations until reindexing completes, and keep Search Passthrough disabled where revocations must apply immediately (see [Search Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_elasticsearch-indexing-logic_index), LTS 2025, and [Elasticsearch Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_elasticsearch-indexing-logic_index), LTS 2023).

The NXQL fallback and folder listings (`nuxeo_list_children` and the `@children` adapter) may use the search index, depending on the Nuxeo search configuration; where revocations must apply immediately, ensure these searches and listings are served by the repository, not the index, and [verify each read path separately](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_hardening_index).

`nuxeo_execute_operation` is not restricted to document CRUD operations. The caller chooses an Automation operation ID, parameters and input; its privileges and effects depend on that operation and are enforced by Nuxeo. Discover operations with `nuxeo_list_operations`, and disable this tool through read-only mode if that breadth is unnecessary.

### Search and Index Lag

`nuxeo_search_documents` uses `query` for the NXQL statement. The default mode is `nxql`, with a page size of 20 and page index of zero. Page size is clamped to 1–100; negative page indexes become zero. `nxql_filter` is not used in NXQL mode: a nonblank value is refused, while whitespace-only is ignored. Put conditions in the query's `WHERE` clause and use `nuxeo://nxql-guide` for syntax and examples; index-backed `totalCount` can include documents the account cannot read.

The normalized envelope contains `documents`, `totalCount`, `pageIndex`, `pageSize`, `hasMore`, `mode`, `interpretedQuery` and `degraded`. `totalCount` can be negative when the total is unknown; page using `hasMore`, not `totalCount`. Document hits include `id`, `documentType`, `title`, `path`, `url`, metadata and dates. Web UI links use `NUXEO_PUBLIC_URL` when set, otherwise `NUXEO_URL`, with the document path URL-encoded.

Both Query DSL tools take a `query` argument containing the full request body (for example, `{"size": 10, "query": {"match_all": {}}}`), not just the engine's inner query clause, and return the engine response with `_nuxeo_executed_query` (the guarded request). `_nuxeo_hint` is added when the reported `hits.total` is zero and may be absent when total tracking is disabled. Unless the request sets `"track_total_hits": true`, the engine may report a lower-bound total (`hits.total.relation` is `"gte"`); check `hits.total.value` and treat zero as definitive only with relation `"eq"`. Empty `hits.hits` is not enough: with `"size": 0` it is always empty. Check completion status (`_shards` and `timed_out`) before treating zero as definitive: partial responses, such as failed shards, can also report zero. Use their guide resources for field names and query limits. An unknown indexed field can match nothing without an engine error.

Query DSL responses over **262,144 bytes**, including the echoed `_nuxeo_executed_query`, return a tool error. Narrow the response with a smaller `size`, a short `_source` include list, or a request with top-level `"size": 0` and aggregations; if reducing hits does not help, shorten the request.

The cap is applied after search execution and limits client output, not search cost; read-only mode still exposes the Query DSL tools, so bound search workload on the Nuxeo/engine side or disable passthrough.

Top-level `"size": 0` removes hits, not aggregation buckets; if buckets cause the overflow, reduce aggregation output with fewer or smaller buckets.

`top_hits` aggregations and `inner_hits` are each clamped to 10 hits by the server; lower their `size` or narrow their `_source` to trim the response. For nested queries, `inner_hits` returns matching nested objects, not whole documents, and skips the server's document projection; narrow its `_source` using nested-object fields only.

Repository Query DSL search always reads the index; NXQL search and folder listing may also be served by it. In these cases, newly created, modified or moved documents can take a few seconds to appear. After a write, confirm the result with `nuxeo_get_document` by UID or path rather than treating an empty search as a failed write.

When NXQL is served by OpenSearch/Elasticsearch, offset paging is bounded by both Nuxeo's page-provider paging cap and the engine's `index.max_result_window` (each defaults to 10,000 and is configured separately), including the paged folder-listing alternative above; `hasMore=false` does not prove all matches were returned. The provider stops when offset + 2 × page size would exceed its cap. For complete listings, use repository-backed NXQL or non-overlapping ranges well below the smaller limit, with a page size that divides that limit (for example 100 or 50 when both are 10,000).

On LTS 2025, the Search Service page provider's paging cap also applies on the repository backend, so listings can still end early; for complete listings, use a core query page provider that queries the repository directly, or non-overlapping ranges below the limit.

Each page is a separate offset query, not a snapshot; if children change during enumeration, entries can be skipped or repeated even with `ORDER BY ecm:uuid`.

## Resources and Templates

| URI | Purpose |
|---|---|
| `nuxeo://info` | Basic server metadata; `connected` is not a connectivity check. Use the live-access check in [Connecting a Client](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_connecting-a-client_index). |
| `nuxeo://{uid}` | Document by UID; this plain resource does not apply the UUIDv4 check used by the tool and adapter resources. |
| `nuxeo://{path*}` | Document by path, written without a leading slash; the wildcard includes path segments. An `@` in the path always starts an adapter, even for a plain metadata read; for such paths, use `nuxeo_get_document` with the full path. |
| `nuxeo://{uid}@{adapter}/{adapter_param}` | Document adapter response, including binary blobs or renditions when the adapter returns a file. Typed files need Content-Disposition and Content-Type, not Content-Length; restore either if stripped by a proxy or download directly from Nuxeo. The `/{adapter_param}` suffix is optional, for example `nuxeo://<uid>@children`; only canonical UUIDv4 references are treated as UIDs. Use the full path for other ID formats unless it contains `@`, which starts the adapter: then use `nuxeo_get_document` by path, or download directly from Nuxeo for original bytes and MIME type. |
| `nuxeo://nxql-guide` | NXQL syntax, examples and recommended default filter clauses for hidden documents, proxies, versions and trash to add to `WHERE`; `nuxeo_search_documents` runs the NXQL as supplied. |
| `nuxeo://query-dsl-guide` | Repository Query DSL fields, limits and examples; its statement that results are filtered to what the user may read refers only to the index's permission filter, with the limits in Permissions and Operation Breadth above. |
| `nuxeo://audit-query-dsl-guide` | Audit Query DSL fields, limits and examples. |

Plain document resources return the same Markdown metadata summary: nonempty object-valued properties appear as `*Complex object*`, without their complex values.

Write resource paths without a leading slash, for example `nuxeo://default-domain/workspaces` or `nuxeo://default-domain/workspaces/my-file@blob/blobholder:0`.

For example, read a folder with `nuxeo://default-domain/workspaces` or a main blob with `nuxeo://<uid>@blob/blobholder:0`, where `<uid>` is a canonical UUIDv4. Other adapter references are treated as paths, but the first `@` starts the adapter, so the full-path workaround fails for paths containing `@`; use `nuxeo_get_document` by path, or download directly from Nuxeo for original bytes and MIME type.

Single-segment paths such as `nuxeo://default-domain` match the `{uid}` template and are looked up as UIDs; use the UID for top-level documents.

## Prompt

`list_doc_by_type` takes a `type` string and returns the instruction: “Search for the 20 most recent documents of type &lt;type&gt;.” It is a prompt template, not a search execution.
