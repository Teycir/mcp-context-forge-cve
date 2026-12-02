# Version coverage gap — `/llmchat/connect` across tags

Inspected locally from release tarballs (codeload, GitHub), 2026-12-02T16:59:56Z.
Method: extracted each tag, read `mcpgateway/routers/llmchat_router.py`, grepped the
router and `mcpgateway/services/mcp_client_chat_service.py` for
`validate_url|private|loopback|ssrf|resolver|getaddrinfo`.

| Tag | Commit | `/connect` decorator / signature | SSRF / address validation |
|---|---|---|---|
| v0.9.0 | f616afb2ffd7d265b3984520495bc62c29c7a40c | `@llmchat_router.post("/connect")` / `async def connect(input_data: ConnectInput, request: Request):` | none |
| v1.0.0-BETA-1 | 77c081c2e0a574651a3377958b80f73d2e17caf4 | `@llmchat_router.post("/connect")` / `async def connect(input_data: ConnectInput, request: Request):` | none |
| v1.0.0-RC1 | 256e8dc49a2f0648ad66b4068df4545aa595fbfd | `@llmchat_router.post("/connect")` / `async def connect(..., user=Depends(get_current_user_with_permissions)):` | none |
| v1.0.0 | 50e26841bd62bb00cd5df8303e0796ea1fd69f63 | `@llmchat_router.post("/connect")` + `@require_permission("llm.invoke")` + `Depends(...)` | yes — comment at handler: "Validate user-supplied server URLs with SSRF protections before any outbound connection setup." |
| v1.1.1 | dbc643befb6f412e62584179c8f0ebb0207d44fb | as v1.0.0 | yes; validation-then-re-resolve TOCTOU documented as CVE-2026-136657 |

Permalinks:

- v0.9.0:  https://github.com/IBM/mcp-context-forge/blob/f616afb2ffd7d265b3984520495bc62c29c7a40c/mcpgateway/routers/llmchat_router.py#L730
- BETA-1:  https://github.com/IBM/mcp-context-forge/blob/77c081c2e0a574651a3377958b80f73d2e17caf4/mcpgateway/routers/llmchat_router.py#L748
- RC1:     https://github.com/IBM/mcp-context-forge/blob/256e8dc49a2f0648ad66b4068df4545aa595fbfd/mcpgateway/routers/llmchat_router.py#L613
- v1.0.0:  https://github.com/IBM/mcp-context-forge/blob/50e26841bd62bb00cd5df8303e0796ea1fd69f63/mcpgateway/routers/llmchat_router.py#L732
- v1.1.1:  https://github.com/IBM/mcp-context-forge/blob/dbc643befb6f412e62584179c8f0ebb0207d44fb/mcpgateway/config.py#L1378

## Observations

1. **v0.9.0 and v1.0.0-BETA-1 `/connect` have no auth dependency.** The only token handling is: if
   `server.auth_token` is absent, the JWT cookie is copied in as the *outbound* MCP
   auth token, and a 401 is raised if there is no cookie. There is no
   `Depends(get_current_user_with_permissions)` and no `require_permission`.
2. **v0.9.0, v1.0.0-BETA-1 and v1.0.0-RC1 have no SSRF/address validation in the router or
   the MCP client service.** The only URL validator present, `validate_url_for_transport`, just
   requires a URL for HTTP transports (`streamable_http`, `sse`); it does not inspect the host or
   the resolved address. A user-supplied URL is passed straight to the transport. If that holds
   end-to-end, the SSRF is direct — no DNS rebinding, no TOCTOU — so `AC:H` does not
   describe those versions.
3. **IBM's published affected range is `v1.0.0 - v1.1.1`**, i.e. it starts *after*
   the two versions above. Those tags are public and downloadable.

## CVSS 3.1 arithmetic for the uncovered tags

Computed, not vendor-published. Formula: base = roundup(min(Impact + Exploitability, 10)).

| Tag | Vector | Base |
|---|---|---|
| v0.9.0 (no auth, direct SSRF) | `AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` | **7.2** |
| v1.0.0-BETA-1 (no auth, direct SSRF) | `AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` | **7.2** |
| v0.9.0 / BETA-1 (same, C:H/I:H) | `AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N` | **10.0** |
| v1.0.0-RC1 (auth, direct SSRF) | `AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:L/A:N` | **6.4** |
| v1.0.0-RC1 (same, C:H/I:H) | `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` | **9.6** |

## Corrections

- **Correction note (2026-12-02T17:25:40Z):** RC1 `C:L/I:L` base was listed as 6.3; recomputed per the CVSS 3.1
  spec it is **6.4**. Fixed here and in `README.md`.
- **Correction note (2026-12-02T17:25:40Z):** the earlier wording "no URL validation" was too broad — the client
  model does contain `validate_url_for_transport`, but it only enforces URL presence for HTTP
  transports. The accurate claim is "no SSRF/address validation", which is what the table and
  observation 2 now say.

## Limits of this evidence

- Pre-GA tags. IBM can reasonably decline to score unsupported snapshots; this
  documents the mismatch, it is not a request to re-score.
- Absence of validation was established by symbol grep of two files, not by running
  the 0.9.0 container. Treat as strong indicator, not a live PoC.
- The scored CVE remains about the 1.0.0–1.1.1 rebinding path; nothing here changes
  that record.
