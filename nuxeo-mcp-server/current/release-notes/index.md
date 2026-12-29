---
"ft:title": "Release Notes"
"ft:originId": "nuxeo_nuxeo-mcp-server_release-notes_index"
---

## 2026.0 — Planned First Release

2026.0 introduces Nuxeo MCP Server, a separate service connecting MCP clients to Nuxeo content repositories.

- Fourteen tools for repository discovery, document retrieval and writes, NXQL search, Query DSL repository/audit search, and Automation execution.
- Seven resource registrations, including document and adapter templates and three query guides; one document-type search prompt.
- stdio and streamable HTTP transports. The legacy HTTP+SSE transport is not supported.
- One configured Nuxeo identity shared by all callers, with Basic authentication in Docker.
- Read-only mode omitting write tools, and an upload-folder policy restricting access to server-local files.
- A public `/health` endpoint reporting process status and configuration.
- Semantic search is unsupported: `NUXEO_MCP_EXPERIMENTAL=true` only exposes the mode; it also requires Nuxeo vector search, which neither supported LTS provides.
- User-accessible Web UI links configured with `NUXEO_PUBLIC_URL`.

Supported Nuxeo versions are **LTS 2023 and LTS 2025**. Confirm the public Docker image/tag at release; these notes do not establish availability of the planned image.

Review [Deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_deployment_index) and [Hardening](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_hardening_index) before deploying. HTTP does not authenticate MCP callers, and all admitted callers act as the configured Nuxeo user.
