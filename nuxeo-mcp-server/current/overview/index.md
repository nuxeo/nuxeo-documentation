---
"ft:title": "Overview"
"ft:originId": "nuxeo_nuxeo-mcp-server_overview_index"
---

Nuxeo MCP Server exposes Nuxeo content to AI assistants through MCP tools, resources and a prompt template. It runs in Docker and calls the configured Nuxeo server.

## Intended Use

Run the server locally next to your agents or MCP clients, connecting to Nuxeo with your own Nuxeo account. Stdio is the safe default: the image's HTTP listener does not validate Host or Origin by default, and loopback publishing does not protect against browser-origin requests through DNS rebinding. Use direct HTTP only where browsers and other untrusted callers cannot reach it, including on the same machine; otherwise use an authenticating proxy that validates Host and Origin and is the only route to the listener. On shared hosts, stdio is appropriate only if users who must not share the Nuxeo identity also lack Docker daemon access, which exposes the container environment including `NUXEO_PASSWORD`; see [Deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_deployment_index). A shared instance is acceptable only on a trusted network where every caller may act as that account.

Shared multi-user deployment is planned for a later version.

## Capabilities in 2026.0

- Retrieve documents, main blobs, conversions and renditions.
- Search with NXQL and a normalized document result envelope.
- Submit guarded OpenSearch/Elasticsearch Query DSL requests for repository search and audit search.
- Create, update, move and delete documents, and execute Nuxeo Automation operations.
- Discover repository information, document types, schemas and operations.
- Read document resources and query guides, and request a search prompt.
- Connect over stdio or streamable HTTP in Docker, using Basic authentication to Nuxeo.
- Restrict the interface with read-only mode and a local upload folder.

## One Nuxeo Identity

The server uses one Nuxeo identity, fixed at startup. **Every client that reaches the process acts as that identity**, over either transport. Nuxeo applies that account's permissions; the MCP server does not map individual client users to separate Nuxeo users.

The index's permission filter can count, aggregate or (for Query DSL) return documents that individual/group DENY entries or recent revocations should hide, while NXQL hits re-read through the repository may be filtered even though `totalCount` still reflects the index (see [Tools and Resources](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_tools-and-resources_index)).

`NUXEO_MCP_AUTH_MODE=local` is the default and the only supported mode. Other values stop startup. The HTTP endpoint has no authentication of its own; an authenticating proxy controls admission, not the identity used for Nuxeo calls.

Start with [Deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_deployment_index) and review [Hardening](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_hardening_index) before exposing HTTP.
