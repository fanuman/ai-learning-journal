# Day 46 - Remote MCP: Streamable HTTP, Docker, CI

Repo: github.com/fanuman/freightlens-mcp (CI green: checks 3.11, checks 3.13, docker)

## What was built
- `freightlens-mcp --transport http`: stateless Streamable HTTP at http://127.0.0.1:8765/mcp, health check at /healthz,
  DNS rebinding protection always on. stdio stays the default, so Claude Desktop is unchanged.
- 5 HTTP tests against a real uvicorn server (33 tests in total).
- Dockerfile (non-root, no secrets in the image) + .dockerignore. Ran next to FreightLens, reached it via
  host.docker.internal; Inspector connected over Streamable HTTP.
- GitHub Actions CI: ruff, mypy strict, pytest on Python 3.11 and 3.13, plus a job that builds the image and waits
  for /healthz.
- Decision: deploy to AWS AFTER OAuth (Day 47), together with FreightLens. Never a public URL that hands out my data.

## Concepts

### How stdio worked (Days 44-45): the host starts the server
- I never started the server. Claude Desktop read `"command"` from its config, started it as a CHILD PROCESS,
  and talked through its stdin/stdout pipes. Quitting Claude Desktop stops it.
- No port, no URL, no network inbound. (The server only calls OUT to FreightLens at localhost:8000.)
- Each host starts its own copy (Claude Desktop one, Inspector another).
- `python server.py` waited silently because nobody was writing to its stdin.
- See it: `ps -ef | grep "[f]reightlens-mcp"`; the parent process is Claude.

### stdio vs Streamable HTTP
| | stdio | Streamable HTTP |
|---|---|---|
| Who starts it | The host | You / Docker / AWS; it runs on its own |
| How they talk | stdin/stdout pipes | HTTP POST to a URL (/mcp) |
| Where | Same computer only | Anywhere |
| Users | One host, one copy each | Many clients share one server |
What doesn't change: tools, views, client. Only the transport. That's why `create_server(client)` is separate.

### Stateless (2026-07-28 spec)
- Old: `initialize` handshake + session id (`Mcp-Session-Id`) -> the client must keep hitting the SAME server copy
  (sticky sessions) -> hard to load balance.
- New: every request is a self-contained POST (version and client info travel with it) -> ANY copy can answer ->
  load balancer, autoscaling, serverless.
- SDK serves both; `stateless_http=True` also makes old-style clients sessionless (test proves no mcp-session-id).
- Header routing: `Mcp-Method` / `Mcp-Name` headers let a gateway route or rate-limit without reading the body.
- Cacheable lists: clients may reuse `tools/list` for `ttlMs`.
- The Inspector's "sessionId" in its log is between the browser and the Inspector's own proxy, not my server.

### New risks once it's a URL
1. Anyone who can reach the URL can call the tools (stdio: only my own host could).
2. DNS rebinding: a malicious web page in my browser tries to call a server on localhost. Defence: accept only
   allowed Host/Origin headers. SDK enables it automatically only when listening on 127.0.0.1; I enable it always.
   Wrong host -> 421 Misdirected Request; wrong origin -> 403.
3. Bind address: 127.0.0.1 = this computer only; 0.0.0.0 = every network interface (needed inside Docker).
   `docker run -p 127.0.0.1:8765:8765` keeps it reachable only from my Mac.
4. Confused deputy: the server logs in with MY FreightLens password, so on a public URL every caller would act as me.
   -> OAuth first (Day 47), deploy after.

### Health check
- /healthz returns {"status":"ok"} and deliberately does NOT call FreightLens: if FreightLens blips, the load
  balancer must not kill a healthy MCP server. (FreightLens's own /healthz follows the same rule.)
- Custom routes are outside the host check, so an AWS load balancer (which uses an IP as Host) can reach it.

### Docker
- Image = code + Python + dependencies; runs the same on Mac, CI and AWS (ECS Fargate runs containers).
- Only pyproject.toml and src/ are copied: no tests, no .env, no venv. Secrets arrive at run time (`--env-file`,
  later AWS Secrets Manager). A password baked into an image can be read by anyone who gets the image.
- Non-root user (uid 10001): a break-in doesn't get root in the container.
- HEALTHCHECK uses Python's urllib (slim image has no curl). `docker ps` shows (health: starting) then (healthy).
- `.dockerignore`: keeps venv, .git, .env, caches and tests out of the build context (faster, and no accidental leak).
- Inside a container `localhost` = the container itself; `host.docker.internal` = my Mac.
- Build took ~2 min (pip installs all dependencies whenever src/ changes). Later: put dependencies in their own
  layer so they're cached.

### CI (GitHub Actions)
- Runs on every push to main and every pull request; green check / red cross per commit.
- `permissions: contents: read` (least privilege); `concurrency` cancels an older run of the same branch.
- Matrix: 3.11 (oldest supported, promised by pyproject) and 3.13 (what I use).
- Docker job: build, run with placeholder settings (`freightlens.invalid` can never resolve), wait for /healthz,
  print logs on failure.
- My Mac blocks remote tools from writing `.github/workflows/` (a workflow can run code on GitHub), so I created
  ci.yml myself.

## Code changes
- server.py: `LOCAL_HOSTS`, `create_http_app(mcp, extra_hosts)` (stateless app + /healthz + TransportSecuritySettings),
  `_healthz`, `main(argv)` with `--transport/--host/--port` (or MCP_TRANSPORT, MCP_HOST, MCP_PORT,
  MCP_ALLOWED_HOSTS from env or .env), `uvicorn.run(...)` for HTTP.
- `main(argv)` takes a list so tests can call `main([])` (otherwise argparse reads pytest's own arguments).
- I read the SDK source first: run_streamable_http defaults (127.0.0.1:8000, /mcp, stateless_http=False), the
  automatic DNS rebinding protection only for localhost, and that `custom_route` is untyped (mypy strict would
  complain), so I used Starlette's `app.add_route` instead.
- tests/test_http.py: module-scoped fixture runs uvicorn in a background thread on a free port; 5 tests
  (health, MCP over HTTP, unknown host 421, allowed extra host, no session for old-style initialize).

## Results
- curl /healthz -> {"status":"ok"}; POST with Host: evil.example -> HTTP/1.1 421 Misdirected Request.
- Inspector (Streamable HTTP, http://localhost:8765/mcp) listed tools and called list_documents, both with the
  server run directly and in Docker.
- pytest 33 passed, ruff clean, mypy Success; CI: 3 green jobs.

## Commands
```
freightlens-mcp --transport http
docker build -t freightlens-mcp .
docker run --rm -d --name freightlens-mcp -p 127.0.0.1:8765:8765 --env-file .env \
  -e FREIGHTLENS_API_URL=http://host.docker.internal:8000 freightlens-mcp
docker ps --filter name=freightlens-mcp ; docker logs freightlens-mcp ; docker stop freightlens-mcp
npx @modelcontextprotocol/inspector@0.15.0   # Streamable HTTP, http://localhost:8765/mcp
cd freight-doc-intelligence && docker compose --profile app up -d   # start FreightLens
```

## Self-check (with brief answers)
1. With stdio, who starts the MCP server and how do they talk?
   The host starts it as a child process and talks through its stdin/stdout. No port.
2. What changes in my code when moving from stdio to HTTP? Only the transport; tools, views and client are the same.
3. What does "stateless" mean in the 2026-07-28 spec, and why does it matter?
   Each request is self-contained, so any server copy can answer: load balancing and scaling without sticky sessions.
4. What is DNS rebinding and how does the server defend against it?
   A web page in the browser trying to reach a local server; only allowed Host/Origin headers are accepted (421/403).
5. 127.0.0.1 vs 0.0.0.0? This computer only vs every network interface (needed inside a container).
6. Why doesn't /healthz call FreightLens? So a FreightLens blip doesn't make the load balancer kill a healthy server.
7. Why are secrets not in the Docker image? Anyone with the image could read them; pass them at run time.
8. Why deploy only after OAuth? The server uses my FreightLens account, so a public URL would let anyone act as me
   (confused deputy).
9. What does the CI matrix prove? That the promised Python 3.11 works, not just my 3.13.

## Next (Day 47)
Authorization and security: OAuth 2.1 (authorization code, PKCE, scopes, audience), protected resource metadata,
mapping each caller to their own FreightLens company, threat model (tool poisoning, rug pull, confused deputy,
token passthrough). Then deploy with FreightLens.
