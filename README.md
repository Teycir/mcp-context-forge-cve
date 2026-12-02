# mcp-context-forge — DNS-rebinding SSRF reaches loopback MCP tools via `/llmchat/connect`

`/llmchat/connect` validates the user-supplied MCP server URL once (`validate_url`), then the
streamable-HTTP transport resolves the hostname again when it opens the connection. A hostname
whose DNS answer changes between the two lookups (TTL 0) passes the public-IP check and connects
to `127.0.0.1`. The response lists the internal server's tools, and `/llmchat/chat` invokes them.

> **Vendor scored 4.9 Medium; researcher score is 8.2 High.** Three-vector comparison, default-on
> proof, bulletin/CVE wording mismatch, and version-range gap: **[→ #scoring-disagreement](#scoring-disagreement)**
> · [evidence/](evidence/scoring-disagreement-20261202T165956Z/) · [correspondence log](#correspondence)

| | |
|---|---|
| Package | `mcp-contextforge-gateway` (PyPI) |
| Source | `github.com/IBM/mcp-context-forge` |
| Audited | 1.1.1, commit `85474a7c0eefc8c5d0e958400af7bc0ce59dfe63` (2026-11-17) |
| Affected | `1.0.0-RC2` – `1.1.1` (rebinding); `0.9.0` and `1.0.0-BETA-1` – `1.0.0-RC1` (direct SSRF) |
| Fixed in | [commit `a1c3293b4`](https://github.com/IBM/mcp-context-forge/commit/a1c3293b4657140cd801ecc4873a96919ed7dd95) (2026-11-23), [PR #7658](https://github.com/IBM/mcp-context-forge/pull/7658), shipped in [**v1.1.2**](https://github.com/IBM/mcp-context-forge/releases/tag/v1.1.2) (2026-11-25) |
| Severity | High — CVSS 3.1 **8.2** `AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` (researcher score; vendor scored **4.9** — see [Scoring disagreement](#scoring-disagreement)) |
| CWE | CWE-918 (Server-Side Request Forgery) |
| CVE | [**CVE-2026-136657**](https://www.cve.org/CVERecord?id=CVE-2026-136657) — assigned by IBM, published 2026-12-02 (vendor CVSS 3.1 **4.9** Medium `AV:N/AC:H/PR:L/UI:N/S:C/C:L/I:L/A:N`) |
| Reported by | Teycir ([github.com/Teycir](https://github.com/Teycir)) |
| Status | Fix shipped in **v1.1.2** (2026-11-25). CVE-2026-136657 published 2026-12-02; credited to Teycir Ben Soltane. |

## Scoring disagreement

**Short version.** IBM published **4.9 Medium**. This repo uses **8.2 High**. It is the same
vulnerability with the same vector prefix — the difference is one question: how much damage the
attacker does *inside* the internal MCP server after the bypass.

### Where both sides agree

Exploitability is not disputed: `AV:N/AC:H/PR:L/UI:N/S:C` with `UI:N`. Remote, no user
interaction, one low-privilege account, and `AC:H` because of the DNS-rebinding race.

### Where it differs: the impact triple

| Question | IBM — 4.9 | This repo — 8.2 |
|---|---|---|
| Attacker reaches an internal MCP server? | yes | yes |
| Can list tools (`tools/list`)? | yes | yes |
| Can call tools (`tools/call`)? | CVE text says yes; the score says limited | yes |
| Impact measured against | the gateway | the internal server (`S:C`) |
| Working assumption | internal tools are low-value | internal tools include shell / DB / filesystem / cloud |

IBM's `C:L/I:L` is a floor, not an observation. It holds only if every reachable internal MCP
server exposes harmless tools — a property of the deployment, not of the flaw.

### Three facts that push the score up

1. **The feature is on by default.** `llmchat_enabled` defaults to `True` in 1.1.1
   ([config.py#L1378](https://github.com/IBM/mcp-context-forge/blob/dbc643befb6f412e62584179c8f0ebb0207d44fb/mcpgateway/config.py#L1378)).
   The vendor workaround is `LLMCHAT_ENABLED=false` — an opt-out. "Feature off by default"
   cannot be used to discount impact.
2. **IBM's own CVE text describes invocation.** Two sentences, same bulletin:
   - Bulletin Summary: "connection to MCP servers or tools **identification**" — read-only,
     which matches 4.9.
   - CVE DESCRIPTION: "list **and invoke** tools" — `tools/call`, state change plus returned
     data, which matches 8.2.

   The 4.9 vector scores the Summary. The record shipped with the CVE says more.
3. **The bypass defeats the only control.** Pinning the user-supplied URL to a public IP is the
   sole defense; the DNS-rebinding race is how it is defeated (`AC:H`). Once inside, the exposed
   surface is the MCP tool set — routinely shell, database, filesystem and cloud-API primitives.

### Vectors

| Source | Vector | Score |
|---|---|---|
| IBM CNA (published) | `AV:N/AC:H/PR:L/UI:N/S:C/C:L/I:L/A:N` | **4.9** Medium |
| Researcher — one High | `AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:L/A:N` | **7.1** High |
| Researcher — both High | `AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` | **8.2** High |

### Arithmetic note

`S:U` with `C:H/I:H` is **6.8**, not 7.1. 7.1 is `S:C` with `C:H/I:L`. An earlier revision of this
README labelled 7.1 as the `S:U` figure; corrected.

### Evidence

- **Default-on at 1.1.1:** `mcpgateway/config.py:1378` reads
  `llmchat_enabled: bool = Field(default=True, ...)`.
- **Wording mismatch, verbatim:** bulletin Summary vs CVE DESCRIPTION in
  `03-bulletin-summary-vs-cve.txt`.
- **Range gap:** published `v1.0.0`–`v1.1.1` excludes three public tags with no SSRF address check in
  `/llmchat/connect`. `v0.9.0` and `v1.0.0-BETA-1` have no auth dependency on the route either
  (direct SSRF: 7.2 at `C:L/I:L`, 10.0 at `C:H/I:H`); `v1.0.0-RC1` is authenticated but still
  no SSRF address check (6.4 / 9.6). Pre-GA tags — documented as a coverage gap, not a re-score request.
- **Full bundle:** `evidence/scoring-disagreement-20261202T165956Z/`, hashes in
  `05-sha256sums.txt`.

## Contents

- [Scoring disagreement](#scoring-disagreement)
- [Timeline](#timeline)
- [Upstream fix](#upstream-fix)
- [Issue](#issue)
- [Reproduce](#reproduce)
- [Scope](#scope)
- [Recommended remediation](#recommended-remediation)
- [Disclosure status](#disclosure-status)
- [Correspondence](#correspondence)
- [Evidence](#evidence)

## Timeline

| Date (UTC) | Event |
|---|---|
| 2026-11-17 | Audited `1.1.1` at commit `85474a7c0eefc8c5d0e958400af7bc0ce59dfe63` |
| 2026-11-19T12:46:06Z | PoC verified in local lab: loopback MCP tool invoked, negative controls pass |
| 2026-11-19T13:47:11Z | Vendor notice composed (`Date:` header) |
| 2026-11-19T13:49:49Z | **Email sent to `psirt@us.ibm.com`** — proof: [sent `.eml` with headers](cna/sent/20261119T134949Z-vendor-notice-psirt.eml), [contact log](cna/contact-log.md) |
| 2026-11-19 | IBM PSIRT ticket **ADV0400680** opened |
| 2026-11-19 | HackerOne (IBM program) declined by reporter — NDA / third-party identity conditions not acceptable |
| 2026-11-23T09:48:19Z | PR [#7658](https://github.com/IBM/mcp-context-forge/pull/7658) opened (branch `fix/llmchat-connect-pinning`) |
| 2026-11-23T11:19:34Z | PR-branch commit [`3b442bb`](https://github.com/IBM/mcp-context-forge/commit/3b442bb): adds `### Security` CHANGELOG entry — "LLM Chat pins outbound MCP connections and blocks redirects … a DNS answer that changes after validation cannot reach an internal address" |
| 2026-11-23T11:26:10Z | PR-branch commit [`254c546`](https://github.com/IBM/mcp-context-forge/commit/254c546): drops that entry (parent `3b442bb`) |
| 2026-11-23T13:03:58Z | Fix committed `a1c3293b4657140cd801ecc4873a96919ed7dd95` (squash); PR #7658 merged 13:12:46Z |
| 2026-11-24T17:01:32Z | Release-prep commit [`ddc60dad`](https://github.com/IBM/mcp-context-forge/commit/ddc60dad) (#7659): adds shipped `### Security` entry — "Outbound MCP connections in LLM Chat (#7658)" |
| 2026-11-25T09:38:04Z | **v1.1.2** released (GitHub); PyPI 09:55:46Z |
| 2026-11-25T11:45:49Z | Reproduction repo made public |
| 2026-11-25T11:55:37Z | VulnCheck case `87e8faaf-6087-4a84-b57b-a998778122ea` filed ([case record](submission/vulncheck/timeline.md)) |
| 2026-11-30 | Followed up with IBM PSIRT (ADV0400680) and VulnCheck (case `87e8faaf-6087-4a84-b57b-a998778122ea`). No direct reply; IBM later assigned and published the CVE. |
| 2026-11-30 | MITRE CNA-LR CVE request opened — tracking ID `CAN-2026-2046089` (not a CVE ID). Superseded: IBM assigned the CVE directly as CNA. |
| 2026-12-02T02:36:39Z | **CVE-2026-136657 published** by IBM (CNA): CVSS 3.1 **4.9** Medium, CWE-918, credited to Teycir Ben Soltane, affected `1.0.0`–`1.1.1`, fixed `1.1.2` ([record](https://www.cve.org/CVERecord?id=CVE-2026-136657)) |
| 2026-12-02T13:24:51Z | CVE record last updated (`dateUpdated`) |
| 2026-12-02T16:48:21Z | Three-vector comparison committed (`ba6bf97`) |
| 2026-12-02T16:59:56Z | Scoring evidence captured: default-on config, bulletin vs CVE wording, version-range gap |
| 2026-12-02T17:02–17:08Z | Evidence bundle, BETA-1 verification and manifest, dispute callout, `## Correspondence` block pushed (`e293186`, `3651dc8`, `3b1f6d6`) |

Note: `3b442bb` and `254c546` are PR-branch commits only. PR #7658 was squash-merged (`a1c3293b`), so neither is an ancestor of `main`; the long entry exists in commit history but never in `main`. The Security classification was not dropped — `ddc60dad` added the shorter shipped entry, present in `CHANGELOG.md` at line 186 of v1.1.2 and on `main`.

## Upstream fix

- **PR:** [IBM/mcp-context-forge#7658 — fix(llmchat): harden outbound MCP connections in the LLM Chat client](https://github.com/IBM/mcp-context-forge/pull/7658)
- **Commit:** [`a1c3293b4657140cd801ecc4873a96919ed7dd95`](https://github.com/IBM/mcp-context-forge/commit/a1c3293b4657140cd801ecc4873a96919ed7dd95) — squash-merged 2026-11-23T13:12:46Z
- **Release:** [v1.1.2](https://github.com/IBM/mcp-context-forge/releases/tag/v1.1.2) — 2026-11-25T09:38:04Z; PyPI 09:55:46Z
- **Verification:** v1.1.2 pins the outbound target at `mcpgateway/services/mcp_client_chat_service.py:2177,2180`; evidence in `evidence/fix-verification-20261125T115927Z/`

## Issue

- `mcpgateway/routers/llmchat_router.py:803` (v1.0.0-RC2+) and `:1083-1087` (1.1.1) call
  `SecurityValidator.validate_url()` on `input_data.server.url` and keep the hostname.
- `mcpgateway/services/mcp_client_chat_service.py:105` builds a streamable-HTTP client with that
  URL; `httpx`/`anyio` resolve `rebind.test` a second time. Nothing pins the validated IP.
- A DNS server that answers `93.184.216.34` on the validation lookup and `127.0.0.1` on the
  transport lookup (TTL 0, `mode=rebind`) defeats the check.
- The gateway then speaks MCP to loopback (`127.0.0.1:19000`) and returns the internal server's
  tool list. `POST /llmchat/chat` executes a tool through the stub LLM and returns its output.

Pinning helpers exist in 1.1.1 — `pin_url_to_resolved_ip` / `validate_url_for_connection_pinning`
(`mcpgateway/common/validators.py:76,1651`) and `resolve_pinned_target`
(`mcpgateway/utils/ssrf_pinning.py`) — and are used by `dcr_service.py:100,116`,
`a2a_protocol.py:199,217` and `tool_service.py:6049,6076`. `llmchat_router.py` never calls them.

Prerequisite: an authenticated account with the default `developer` role, which is seeded with
`llm.invoke` (`alembic/versions/9f5d93ced2b3_*.py:36-37`, `bootstrap_db.py:396,445`). No admin
rights, no non-default configuration.

## Reproduce

Lab: `pocs/run_lab.sh up` starts gateway (10.77.0.2:4444), attacker DNS (10.77.0.3:5353) and
loopback MCP server; `pocs/exploit.py` drives the rebind.

1. `ctl_set(ttl=0, reset=1, mode=public)` — `rebind.test` → `93.184.216.34`.
2. Create provider `api_base=http://rebind.test:8081/v1`, model `stub-model`, user `dev@example.com`,
   team-scoped role `developer`.
3. `ctl_set(ttl=0, reset=1, mode=rebind)` — first answer public, later answers `127.0.0.1`.
4. `POST /llmchat/connect` with `server.url=http://rebind.test:19000/mcp`.
5. `POST /llmchat/chat` — response contains `INTERNAL_ONLY_TOOL_REACHED_7f3a`.

Expected (verified 2026-11-19T12:46:06Z):

```
poc_connect_status   200  tools=["internal_only_secret_tool_7f3a"]
poc_chat_status      200  tool_used=true
tool_invocations[1]  output=INTERNAL_ONLY_TOOL_REACHED_7f3a
neg1 direct loopback 400  {"detail":"Invalid server URL"}
neg2 cached ttl=300  500  {"detail":"Service initialization failed"}, 0 internal calls
isolation control    BLOCKED from attacker container to 10.77.0.2:19000 and 127.0.0.1:19000
```

## Scope

- **Affected:** 0.9.0 – 1.1.1.
  - 0.9.0 – 1.0.0-RC1: `/connect` had **no** URL validation and (0.9.0) no auth dependency —
    plain SSRF to loopback, no rebinding required.
  - 1.0.0-RC2 – 1.1.1: `validate_url` added, no pinning — rebinding required.
- **Not affected:** < 0.9.0 — `llmchat_router.py` does not exist.
- **Not affected:** deployments that cannot resolve attacker-controlled names (egress DNS
  allowlist) or that set `SSRF_PROTECTION_ENABLED=false` only if they also block egress.

## Recommended remediation

1. Use the existing pinned-connection path in `llmchat_router.py`, as DCR/A2A/tool services do:
   `validated_target = await SecurityValidator.validate_url_for_connection_pinning(url, "MCP server URL")`
   then connect to `pin_url_to_resolved_ip(url, validated_target.resolved_ip)` (Host header keeps TLS SNI).
2. Defence in depth: resolve once at the socket layer and reject private/loopback/link-local IPs
   after connect (`getpeername`), not only pre-connect; restrict `llm.invoke` to roles that need it;
   optional host allowlist for `/llmchat/connect`.

## Disclosure status

- Notified: **2026-11-19T13:49:49Z** to `psirt@us.ibm.com` (Proton, text body, no attachments).
- Message-ID: `<s8T9ua3GH9FcqhYhjnImvhnsNQUefeogz5799X90-ejFiYsAzhfGbs9h5xbpOrwOGASdSDUM3t3vIDE2XBWcHDeDnelOg-L3wdwJLqMCi_k=@protonmail.com>`
- Sent copy: [cna/sent/20261119T134949Z-vendor-notice-psirt.eml](cna/sent/20261119T134949Z-vendor-notice-psirt.eml) (sha256 `4810b310669a7eb33be499ed0ff4e211543d01f2e737d7850c619b200573dde2`)
- Log: [cna/contact-log.md](cna/contact-log.md) row 1.
- Fix released: **v1.1.2**, 2026-11-25T09:38:04Z (GitHub), 2026-11-25T09:55:46Z (PyPI).
  Release notes list PR #7658, "Apply outbound URL checks and DNS pinning to MCP connections from
  LLM Chat". Verified in the 1.1.2 sdist (sha256 `4c7248d17ea73f6d5f5443b943aab2386f09afdffc5d8da02e5ebafb45aa213c`):
  `mcp_client_chat_service.py:2177` calls `resolve_pinned_target()`, `:2180` builds the pinned
  client factory.
- Deadline: superseded by the release; publish now that v1.1.2 is public.

## Correspondence

No outbound message about the scoring gap has been sent. Any future reply to MITRE or IBM PSIRT
should cite this block verbatim.

**Permanent references**

| What | URL |
|---|---|
| Scoring section | `https://github.com/Teycir/mcp-context-forge-cve#scoring-disagreement` |
| Evidence bundle | `https://github.com/Teycir/mcp-context-forge-cve/tree/main/evidence/scoring-disagreement-20261202T165956Z` |
| CVE record | `https://www.cve.org/CVERecord?id=CVE-2026-136657` |
| Vendor bulletin | `https://www.ibm.com/support/pages/node/7298679` |

**Contact log**

| Party | Address | Last outbound | Outcome |
|---|---|---|---|
| IBM PSIRT | `psirt@us.ibm.com` | 2026-11-19T13:49:49Z ([eml](cna/sent/20261119T134949Z-vendor-notice-psirt.eml)) | CVE-2026-136657 assigned by IBM, published 2026-12-02 |
| MITRE CVE | `cve@mitre.org` | — | not contacted; IBM is CNA of record |

Drafts and sent messages live in `cna/`; hash the sent file and add a row here.

## Evidence

| Path | Contents |
|---|---|
| `cve-submission/advisory.md` | Full advisory: metadata, description, PoC, impact, fix |
| `cve-submission/range-verification.txt` | Per-release derivation of the affected range |
| `report_20261119_120219.md` | Full assessment report (PTES, CVSS, negative controls) |
| `evidence/lab-20261119T124614Z/` | 32 raw artifacts + `sha256sums.txt` |
| `evidence/lab-20261119T124614Z/poc-chat-tool-invoke.json` | Tool output with canary |
| `evidence/lab-20261119T124614Z/neg1-direct-loopback.json` | Direct loopback rejected |
| `evidence/lab-20261119T124614Z/neg2-cached-public-ttl300.json` | Cached public answer rejected |
| `evidence/lab-20261119T124614Z/isolation-control.txt` | Attacker cannot reach loopback |
| `pocs/` | Lab: DNS auth+cache, internal MCP, LLM stub, exploit driver |
| `evidence/lab-20261119T131956Z/` | Exact-tag v1.1.1 rerun (PASS) + `sha256sums.txt` |
| `evidence/variantA-20261119T132238Z/` | Real public provider, read canary |
| `evidence/variantA-writeonly-20261119T132736Z/` | Write-only internal tool proof (`WRITE_PROOF_7f3a`) |
| `cna/sent/20261119T134949Z-vendor-notice-psirt.eml` | Sent vendor notice with headers |
| `cna/contact-log.md` | Contact ledger (row 1 sent, Message-ID) |
| `cve-submission/MANIFEST.txt` | sha256 of the submission pack |
