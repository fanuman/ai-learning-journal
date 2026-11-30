# Day 45 - FreightLens MCP server (local)

Repo: github.com/fanuman/freightlens-mcp (public, MIT). Local path: ~/ML AWS Road Map/freightlens-mcp

## What was built
A local MCP server (stdio) that lets Claude Desktop read FreightLens documents and check invoices against quotes.
Three tools, one resource template, one prompt, 28 tests, ruff + mypy strict all clean.
Claude Desktop answered "Do any of my FreightLens invoices have overcharges?" from real (synthetic) data:
INV-791511, Origin Terminal Handling, quoted USD 230.00, invoiced USD 286.00, over USD 56.00.

## Concepts

### Why an MCP server if code can call the API directly?
- Inside your own app, call your functions directly (normal function calling). No MCP needed.
- MCP is for the boundary: AI apps you don't own (Claude Desktop, Cursor, n8n, a client's AI) can't run your code,
  but they all speak MCP. One server -> every MCP host can use FreightLens.
- The server also: describes the tools for the model, shapes answers for a model, fences what the AI may do,
  and keeps the password/token out of the chat.
- One line: the website is FreightLens's interface for humans; the MCP server is its interface for AI apps.

### When to use MCP (the boundary rule)
| AI app | Tool/data | MCP? | Example |
|---|---|---|---|
| Yours | Yours | No, call functions | LangGraph pipeline inside FreightLens |
| Not yours | Yours | Yes, build a server | Claude Desktop reading FreightLens (today) |
| Yours | Not yours | Yes, use their server | Agent using a carrier's or Gmail's MCP server (Day 48) |
| Not yours | Not yours | Yes, just connect | Claude Desktop + filesystem server (Day 44) |
The FreightLens LangGraph pipeline does NOT call MCP: it is inside the backend and is a fixed route, not a model
choosing tools. Calling MCP from it would be a loop back to its own API.

### Which project: FreightLens, not TrailPeak
FreightLens has deterministic tools (reconciliation, integer cents), read-only + write + human-only actions,
JWT login + tenants + RLS (needed for Day 47 auth). TrailPeak fits Day 48 (an agent consuming MCP).

### Where the server sits: adapter over the REST API
| Option | Trade-off |
|---|---|
| A. Adapter over REST API (chosen) | Reuses auth, RLS, validation; no DB password; one extra network hop |
| B. Import the service layer | Faster, but bypasses API auth and needs DB credentials |
| C. Mount inside FastAPI | One deployment, but MCP tied to FreightLens releases |

### Tool design rules
1. Names: verb + noun (`reconcile_invoice`).
2. Descriptions say what, when, what comes back, and limits ("only invoices").
3. Small typed inputs with limits (`limit` 1-100, document id = UUID).
4. Return computed facts ready to read: integer cents AND a `display` string made by code.
5. Errors the model can recover from ("Document not found. Call list_documents to see valid ids.").
6. Few, task-shaped tools. Every tool costs context in every chat and is one more way to pick wrong.

### Tool vs resource vs prompt
- Tool = model decides to call it (an action). "Ask a colleague to fetch the invoice."
- Resource = user/app attaches it from the host's + / @ menu; the APP reads it and puts it in the chat; the model
  calls nothing. "Hand the colleague the paper yourself." Always read-only. Needs host UI support.
- Prompt = user picks it from a menu; its text becomes the user's message.
- Typing an id in chat -> the model uses the TOOL, never the resource.
- Exposing both a tool and a resource for the same data is normal; tools are the main route.

### Who sees what
| Information | Model | Host | User | Only me |
|---|---|---|---|---|
| Tool name, description, input schema | yes, word for word | yes | | |
| Tool result and ToolError message | yes | yes | can expand | |
| Output schema, server instructions | depends on host | yes | | |
| title | rarely | yes | shown in UI | |
| Annotations | rarely | yes (approval decisions) | indirectly | |
| Resource content | only once attached | yes | picks it | |
| Prompt text | becomes user message | | yes | |
| Logs (stderr), crash details | never | its log file | | yes |
Lessons: descriptions, schemas and error messages ARE prompts. Put critical rules where the model surely sees them
(field descriptions, prompt), not only in server instructions. Third-party descriptions reach the model word for
word -> tool poisoning (Day 47).

### Annotations (hints for the host, not security)
read_only_hint (changes nothing), destructive_hint (may delete/overwrite), idempotent_hint (repeat = no extra
effect), open_world_hint (reaches outside systems). Ours: list/get read-only; reconcile writes, not destructive,
idempotent; none open-world. Real protection = not exposing approve/reject at all.

### Two kinds of error
- Protocol error (JSON-RPC, e.g. -32601): the request itself makes no sense.
- Tool error (`is_error: true` in the result): the tool ran and failed; the model reads it and can try again.
- SDK fact (read in the installed source): raise `ToolError` -> the model sees our message. Any other exception
  -> the model sees only "Error executing tool <name>", details go to stderr. So nothing internal leaks.

## Code
```
src/freightlens_mcp/
  client.py   FreightLensClient: login, token reuse, re-login once on 401 (tokens last 60 min), UUID-only ids,
              clear FreightLensError messages (can't reach / timeout / not found / 409 reason / short 5xx message)
  views.py    Pydantic models the tools return; format_money (2 decimals, like FreightLens);
              RECONCILE_MEANINGS (one fixed sentence per outcome); match_method kept
  server.py   create_server(client): 3 tools, resource template freightlens://documents/{id}, prompt
              explain_discrepancies; _tool_errors() turns FreightLensError into ToolError; main() = the
              freightlens-mcp command; httpx logs set to WARNING
tests/
  test_client.py  15 tests against httpx.MockTransport (fake API)
  test_server.py  13 tests: a real MCP Client connected in-process sends tools/list, tools/call,
                  resources/read, prompts/get
pyproject.toml    src layout, [project.scripts] freightlens-mcp, ruff rules, mypy strict, pytest
```

## SDK facts checked in the installed source (mcp 2.3.0)
- Sync `def` tools run in a worker thread, so a slow API call doesn't block the server.
- The SDK configures logging to stderr; stdout carries only JSON-RPC. Never `print()` in a stdio server.
- `load_dotenv()` searches upward from the calling file, so the server finds the repo's `.env` even when
  Claude Desktop starts it from another folder.
- `Client(server)` connects in-process for tests, no subprocess or network.

## Quality setup
- `src/` layout + `pip install -e ".[dev]"` (editable: code changes apply without reinstalling).
- ruff (lint + format), mypy --strict, pytest. Results: 28 passed, ruff clean, mypy Success (4 files).
- `[project.scripts]` gives a `freightlens-mcp` command: Claude Desktop config needs no args and no path with spaces.
- `.gitignore`: venv/, .env, __pycache__/, .pytest_cache/, *.egg-info/ (generated by pip install -e).
- Testing terms: mock (stand-in), transport (the part of httpx that sends requests), parametrize (one test, many
  inputs), monkeypatch (change env/function for one test).

## Problems and fixes
| Problem | Cause | Fix |
|---|---|---|
| Inspector 2.17.0 "Cannot find native binding" | Needs Node 22+, Mac has Node 20.18.2 | `npx @modelcontextprotocol/inspector@0.15.0 ...` (or `nvm install 24` later) |
| Inspector showed `mcp-server-everything` and "proxy session token?" | Opened an old/plain tab | Open the exact printed URL with `?MCP_PROXY_AUTH_TOKEN=...` |
| Red "Error output" in Inspector | It labels all stderr as errors; these were httpx INFO lines | Normal; httpx turned down to WARNING |
| test_server `KeyError: 'match_method'` | My file sync sent an older copy of views.py and server.py | Re-sent and read back from the Mac. The test caught it. |
| First smoke test "Can't reach FreightLens" | Docker wasn't running | Our own clear error message; started Docker |

## Results
- Inspector: all 7 checks passed (list, get, reconcile, two error cases, resource template, prompt).
- reconcile_invoice on afa3e997...: outcome "reconciled", OVERCHARGE Origin Terminal Handling,
  USD 230.00 -> USD 286.00, variance USD 56.00, matched quote ebe86c25...
- Claude Desktop: found 2 overcharged invoices (USD 56.00 and USD 2.00), the arithmetic error on INV-390493,
  and grouped duplicate uploads. It read stored results instead of re-running reconcile.
- Review lessons from that answer:
  1. Claude added 56 + 2 = 58 itself. Instructions only ask; they can't force. If a total matters, code must
     provide it. -> Day 48 eval: "did the model compute anything?"
  2. Claude inferred how the quote was matched -> added `match_method` to the view so it's data, not a guess.

## Self-check (with brief answers)
1. Why build an MCP server when code can call the API directly?
   Because AI apps I don't own can't run my code; MCP is the standard plug they all speak.
2. Should the LangGraph pipeline call FreightLens through MCP? No: it's inside the backend; that would be a loop.
3. Why an adapter over the REST API instead of importing the service layer?
   Reuses login, RLS and validation; the server holds no DB password; tenant isolation stays in one place.
4. Tool vs resource for "show me invoice X"? If the model must find it: tool. If the user attaches it: resource.
5. What reaches the model word for word? Tool names, descriptions, input schemas, results, tool error messages.
6. ToolError vs any other exception? ToolError: model sees my message. Other: model sees a generic message,
   details only in stderr.
7. Are annotations security? No, hints for the host. Real protection: not exposing approve/reject.
8. Why must a stdio server never print() to stdout? stdout carries the JSON-RPC messages; a stray print breaks it.
9. How do the server tests work without FreightLens running? A real MCP Client connects in-process; FreightLens is
   faked with httpx.MockTransport.
10. Claude summed 56 + 2 itself. How would you prevent that? Return the total from code (field or tool), and
    measure it in an eval.

## Next (Day 46)
Remote MCP: Streamable HTTP, stateless design, header routing, deploy to AWS (ECS Fargate + Terraform), CI.
