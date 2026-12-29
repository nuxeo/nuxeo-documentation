---
"ft:title": "Authentication"
"ft:originId": "nuxeo_nuxeo-mcp-server_authentication_index"
---

## Local Single-Identity Mode

The supported setup for 2026.0 is Docker with Basic authentication in local single-identity mode. `NUXEO_MCP_AUTH_MODE` is set to `local` by default, and `local` is the only value supported. See [Intended Use](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_overview_index) for the shared-identity and network limits. `/health` is public and exposes the Nuxeo URL, username and settings.

## Basic Authentication

Set both `NUXEO_USERNAME` and `NUXEO_PASSWORD`; there is no default account. The default value of `NUXEO_AUTH_METHOD` is `basic`.

Pass these variables to the container as shown in [Deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_deployment_index).

At startup, the server probes `/api/v1/me` with redirects enabled and a ten-second connect/read timeout, not an overall deadline. Only a final HTTP 401 or 403 from this probe stops startup; other statuses or failures, including a sign-in page returned as HTTP 200 that fails JSON parsing, are logged without stopping startup. A running process or an `OK` health response therefore does not prove the account can reach Nuxeo.

Confirm the user id in the startup log (`Successfully authenticated as: <id>`) matches `NUXEO_USERNAME`: the server does not check it, and anonymous access could hide a credential problem.

Use your regular Nuxeo account with the least privileges needed, not an administrator. Most tools work with any authenticated user, subject to Nuxeo permissions. Only administrators can use `nuxeo_search_audit_with_query_dsl`; regular accounts receive a permission error, which is expected behavior.

Basic authentication sends credentials on each Nuxeo request, so use HTTPS across untrusted networks.
