---
"ft:title": "Connecting a Client"
"ft:originId": "nuxeo_nuxeo-mcp-server_connecting-a-client_index"
---

Run the server locally next to your MCP client, using your own Nuxeo account. The server supports **stdio** and **streamable HTTP**. The legacy HTTP+SSE transport is not supported. JSON configuration keys and file locations vary by client; these examples use the common `mcpServers` layout. See [Intended Use](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_overview_index) before sharing an instance.

## stdio

Use the image described in [Deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_deployment_index). The client launches Docker as a subprocess. Override the image's HTTP entrypoint to run `nuxeo-mcp` without arguments, which selects stdio. Keep stdin open with `-i`, and do not allocate a TTY. Use `--no-healthcheck`: stdio has no HTTP listener, so the image's health check would mark the container unhealthy. Use `--log-driver=none` to avoid Docker's default logging driver storing tool results carried on stdout.

The default example is read-only and needs no upload mount:

```json
{
  "mcpServers": {
    "nuxeo": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm", "--no-healthcheck", "--log-driver=none", "--entrypoint", "nuxeo-mcp",
        "-e", "NUXEO_URL",
        "-e", "NUXEO_USERNAME",
        "-e", "NUXEO_PASSWORD",
        "-e", "NUXEO_MCP_READ_ONLY",
        "docker.packages.nuxeo.com/nuxeo/nuxeo-mcp-server:2026.0"
      ],
      "env": {
        "NUXEO_URL": "https://nuxeo.example.com/nuxeo",
        "NUXEO_USERNAME": "<your-username>",
        "NUXEO_PASSWORD": "<password>",
        "NUXEO_MCP_READ_ONLY": "true"
      }
    }
  }
}
```

To enable write tools, change `NUXEO_MCP_READ_ONLY` to `"false"`. For host uploads, add these JSON array entries before the image name, replacing `<absolute-host-folder>` with an existing absolute folder on the Docker host:

```json
["--mount", "type=bind,source=<absolute-host-folder>,target=/uploads,readonly", "-e", "NUXEO_MCP_UPLOAD_DIR=/uploads"]
```

`file_path` resolves inside the container. When enabling writes without host uploads, also set up a dedicated empty read-only mount and `NUXEO_MCP_UPLOAD_DIR`. Otherwise, uploads can read any file inside the container.

Prefer the client's secret references or environment indirection when available; if plaintext is unavoidable, keep it only in a private user-level config file, never in a project config that is checked in or synced. Docker passes the named environment variables from its process into the container. Use Basic authentication. The Nuxeo URL must be reachable from the container, not just from the client host.

## Streamable HTTP

Start the server separately in Docker with HTTP published on `127.0.0.1`, as described in [Deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-mcp-server_deployment_index), and configure the client to connect to `/mcp`:

The image's HTTP listener is unauthenticated and does not validate Host/Origin by default; use direct HTTP only where browsers and other untrusted callers cannot reach it (a browser on the same machine can reach loopback), otherwise use stdio or an authenticating proxy that validates Host and Origin and is the only route to the listener.

```json
{
  "mcpServers": {
    "nuxeo": {
      "url": "http://127.0.0.1:8181/mcp"
    }
  }
}
```

For exceptional remote access through an authenticating proxy, use an `https://` URL (TLS) and configure proxy credentials according to the client's instructions. The shared-identity limits in Intended Use still apply.

Use `/mcp`; the legacy HTTP+SSE transport is not supported. The Docker image sets `MCP_PORT=8181`; use the host port published by your Docker deployment.

## Check the Connection

List tools in your client, then call `nuxeo_get_document` on a known readable document by full repository path or canonical UUIDv4 to check live access; for non-UUIDv4 document IDs, use the full path. Read-only deployments should expose nine tools, not the five write tools. If the process is running but calls fail, verify the Nuxeo URL, credentials and account permissions; `/health` does not test Nuxeo connectivity.
