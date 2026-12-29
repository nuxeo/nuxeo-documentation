---
"ft:title": "Deployment"
"ft:originId": "nuxeo_nuxeo-mcp-server_deployment_index"
---

## Requirements

Nuxeo MCP Server 2026.0 supports **Nuxeo LTS 2023 and LTS 2025**.

Docker is the only supported deployment path.

Start locally next to your agents or MCP clients, using your own Nuxeo account. Prefer stdio with `docker run -i` as shown in [Connecting a Client](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_connecting-a-client_index); use HTTP only when needed, published on `127.0.0.1` as below. See [Intended Use](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_overview_index) for the shared-identity boundary.

On Docker Engine before 28.0.0, hosts on the same network segment can reach ports published to `127.0.0.1`; use stdio on older engines.

Provide a Nuxeo URL reachable from the MCP server and an account with the required permissions. Use HTTPS for connections to Nuxeo across an untrusted network.

The server targets the `default` repository: adapter resources, main blobs, conversions and renditions use fixed `api/v1/repo/default` paths and cannot target another repository.

## Docker

The planned release image is `docker.packages.nuxeo.com/nuxeo/nuxeo-mcp-server:2026.0`. **Its public availability and tag must be confirmed when 2026.0 is released.** The following example assumes that image is available and uses Basic authentication:

First set `NUXEO_PASSWORD` in the environment from a protected input or secret store; Docker inherits it by name without putting the password in the command arguments.

The image's HTTP listener is unauthenticated and does not validate Host/Origin by default; use direct HTTP only where browsers and other untrusted callers cannot reach it (a browser on the same machine can reach loopback), otherwise use stdio or an authenticating proxy that validates Host and Origin and is the only route to the listener.

```bash
docker run --rm --name nuxeo-mcp -p 127.0.0.1:8181:8181 \
  -e NUXEO_URL="https://nuxeo.example.com/nuxeo" \
  -e NUXEO_USERNAME="<your-username>" \
  -e NUXEO_PASSWORD \
  -e NUXEO_MCP_READ_ONLY=true \
  docker.packages.nuxeo.com/nuxeo/nuxeo-mcp-server:2026.0
```

The image uses a Docker Hardened Images (DHI) Alpine Python runtime with no shell or package manager. It runs as the non-root `nuxeo` user (UID 1200), with the entrypoint `nuxeo-mcp --http`, and serves streamable HTTP at `/mcp`, on port **8181** by default. The example binds the published port to host loopback.

Loopback publishing does not protect against browser-origin requests through DNS rebinding.

Loopback publishing does not isolate the listener from other containers on the same Docker network; on hosts running untrusted containers, use stdio or a dedicated user-defined bridge network shared only with trusted containers. A dedicated bridge does not protect against untrusted containers using `--network host`; in that setup, use stdio or an authenticating proxy as the only route to the listener. Docker's daemon `allow-direct-routing`, routed gateway mode, trusted host interfaces or host IP forwarding can make a loopback-published port reachable remotely; use stdio or host network filtering in that case. Loopback HTTP is also reachable by other users and processes on the Docker host; on a shared host where they may not act as the configured identity, use stdio. Docker daemon access permits inspection of the container environment, including `NUXEO_PASSWORD`; users who may not share the Nuxeo identity must not share daemon access either.

Remote access is the exception: admit only callers who may share the configured identity and use TLS remotely. With an authenticating proxy, remove the example's direct `-p` publication and use an isolated network shared only by the proxy and MCP container; this limits other containers, not Docker-host processes or host-network containers. Make the proxy the only path reachable by untrusted callers through host firewalling or a host where no untrusted users, processes or host-network containers can reach the listener; otherwise use stdio. When browsers can reach the endpoint, the proxy must check Host and Origin. A proxy does not provide separate Nuxeo identities; see Intended Use.

Streamable HTTP on `/mcp` can send server-sent event responses, distinct from the unsupported legacy HTTP+SSE transport, so the proxy must forward streaming responses without buffering (for example, disable proxy buffering for `/mcp`).

`GET /health` returns process status and configuration, not a live Nuxeo connectivity check. The image uses Python to probe it for its Docker health check on `MCP_PORT`. It is public and includes the Nuxeo URL, username, authentication settings, upload policy, read-only setting and experimental-feature setting. Protect it with the same network boundary as `/mcp`.

Use Basic authentication. Inside Docker, `NUXEO_URL` must identify a reachable host or service, not `localhost` unless Nuxeo runs in the same network namespace.

## Environment Variables

Authentication, transport and feature settings are read at process startup. `NUXEO_PUBLIC_URL` is read when building document links. Credentials authenticate the server **to Nuxeo**, not incoming MCP clients.

| Variable | Default | Purpose |
|---|---|---|
| `NUXEO_URL` | `http://localhost:8080/nuxeo` | Nuxeo base URL. Set explicitly for deployment. |
| `NUXEO_PUBLIC_URL` | `NUXEO_URL` | User-accessible Nuxeo base URL for Web UI links in created, moved and found documents. Does not change the server's connection URL. |
| `NUXEO_USERNAME` | None | Required Nuxeo username for Basic authentication. |
| `NUXEO_PASSWORD` | None | Required Nuxeo password for Basic authentication. |
| `NUXEO_AUTH_METHOD` | `basic` | Leave unset or set to `basic` for the supported setup. Empty uses the default; unrecognized values stop startup. |
| `NUXEO_MCP_AUTH_MODE` | `local` | Only `local` is supported; empty uses the default. |
| `NUXEO_MCP_UPLOAD_DIR` | Unset | Existing folder inside the container restricting `file_path` uploads. Setting it enables container-local uploads over HTTP when write tools are enabled; leave it unset for HTTP unless uploads are needed. With writes over stdio, set it to a dedicated read-only mount even when uploads are not needed, or uploads can read any regular file readable inside the container, including credentials; acting as the account does not imply permission to read its credentials. Host files are reachable only through a mount. |
| `NUXEO_MCP_READ_ONLY` | `false` | Do not register write tools. Accepts `true`/`false`, `1`/`0`, `yes`/`no`, `on`/`off` (case-insensitive); empty is false. Invalid values stop startup. |
| `MCP_PORT` | `8181` in the image | Container HTTP port. If changed, update the container side of `-p` to match, for example `-p 127.0.0.1:8181:<MCP_PORT>`, so publishing, the server and the health check use the same container port. |
| `MCP_HOST` | `0.0.0.0` | Keep this default inside the container: `127.0.0.1` there breaks port publishing. Restrict exposure with the `-p` host address instead. |

See [Connecting a Client](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_connecting-a-client_index), [Hardening](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_hardening_index) and [Authentication](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_authentication_index).
