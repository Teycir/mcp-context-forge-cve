# MITRE CNA-LR tracking — CAN-2026-2046089

- Captured (UTC): 2026-12-02T23:50:46Z
- Source: authenticated `https://cveform-api.mitre.org/api` (read-only)
- Record: `cveMetadata.cveId=CAN-2026-2046089`, state PUBLISHED
- Reserved: 2026-11-30T15:35:25.649Z · Published: 2026-11-30T15:54:26.972Z
- assignerShortName: `teycir:gmail.com..0` · assignerOrgId: `397c5922-3da6-48de-95f3-538a0e9568e8`
- Official CVE: **none** (`x_Official_CVE_ID=null`); CAN is a request tracking id, not a CVE
- Record subject: mcp-context-forge SSRF via DNS rebinding (`POST /llmchat/connect`)
- CVSS v3.1 base 8.2 · CWE-918

## Files

| File | sha256 |
|---|---|
| `8963cf9c79b8c1e742a935e174b561bd4a0d08c7e4d0d6a8dc9868211a23ddcb` | cve-id-CAN-2026-2046089.json |
| `025032a132b0f9082e2469b261df18d557309c41f2797e69ae9aee8c487500e1` | cve-record-CAN-2026-2046089.json |

## Reproduce (read-only)

```http
GET /api/cve/CAN-2026-2046089 HTTP/1.1
Host: cveform-api.mitre.org
Authorization: Bearer <portal JWT>
→ 200 CVE_RECORD v5.2 (7938 bytes)
```

No portal writes were performed.
