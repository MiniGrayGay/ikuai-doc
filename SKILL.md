---
name: ikuai-openapi-docs
description: Use when working with iKuai soft router API documentation, including finding endpoints, explaining OpenAPI 3.1 specs, generating request examples or clients, validating request/response shapes, and mapping features across the extracted iKuai v4.x API docs in this repository.
---

# iKuai OpenAPI Docs

Use this skill for iKuai soft router API work based on the extracted Redocly/OpenAPI documentation in this repository. The docs target iKuai v4.x; v3.x is expected to remain compatible in many areas, but do not guarantee that without user verification.

## Sources

Prefer repository files over memory:

- `openapi-catalog.json`: category and spec index from the documentation page.
- `openapi-summary.json`: extraction totals.
- `openapi.json`: combined map of all specs, keyed by original YAML path.
- `openapi_specs/`: one standalone OpenAPI JSON file per original spec.

Do not rely on `_rapi_assets/`; it is local extraction material and is intentionally ignored by Git.

## Quick Facts

- Format: OpenAPI `3.1.0`
- Specs: 102
- Categories: 11
- Paths: 236
- Schemas: 1257
- Auth scheme: `bearerAuth` HTTP bearer token, usually sent as `Authorization: Bearer <token>`
- Common API prefix: `/api/v4.0/...`
- Main HTTP methods in the docs: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`

## Categories

Use `openapi-catalog.json` to select a spec before inspecting endpoints.

| Key | Label | Count | Examples |
| --- | --- | ---: | --- |
| `system` | System | 13 | basic settings, backup, reboot plans, web admin accounts, custom SSL certificate |
| `monitor` | Monitor | 11 | clients, interfaces, load, wireless, traffic audit, policy traffic |
| `network` | Network | 16 | WAN/LAN, DHCP, DNS, VLAN, NAT, QoS |
| `object_group` | Object groups | 7 | IP, IPv6, MAC, port, domain, protocol, time objects |
| `route` | Routing and shunting | 6 | static routes, stream/domain/IP-port/L7/load rules |
| `vpn` | VPN | 10 | PPTP, L2TP, OpenVPN, IPsec, IKEv2, WireGuard |
| `wireless` | Wireless | 3 | AC service, access control, wireless VLAN |
| `security` | Security | 12 | ACL, MAC ACL, domain blacklist, URL policies, peer connection limits |
| `auth` | Auth management | 5 | PPPoE, web auth, users, online users, packages |
| `advanced` | Advanced features | 6 | FTP, HTTP server, Samba, SNMP, router health check, speed test |
| `log` | Logs | 13 | ARP, auth, DHCP, DDNS, system, URL visits, warnings |

## Lookup Workflow

1. Identify the product area from the user request.
2. Search `openapi-catalog.json` for matching titles or paths.
3. Open the matching file under `openapi_specs/<category>/<name>.json`.
4. Inspect the exact operation by path, method, `operationId`, `tags`, parameters, request body, responses, and local `$ref` schemas.
5. When generating code or examples, include all required path parameters, query parameters, and request body fields from the spec.
6. If multiple specs match, show the closest candidates and state the ambiguity.

Useful commands:

```bash
rg -n "keyword|operationId|/api/v4.0" openapi_specs
rg -n "\"operationId\":|\"summary\":|\"/api/v4.0" openapi_specs/network
```

Prefer structured JSON parsing with Node, `jq`, or the target language when extracting many fields. Avoid copying large raw sections into answers.

## API Semantics

- Treat the user's router address as the API base URL. Do not use `rapi-docs.ikuai8.com` as the runtime API target.
- Use bearer auth only when the user supplies a token or an existing project already has auth handling.
- Do not invent tokens, router IPs, passwords, or private configuration values.
- Many list responses use a wrapper such as `message` plus `results`, with `total`/`data` or resource-specific totals.
- Many create/update/status operations can return HTTP success while the body still reports a business failure. Check body `code`; `code = 0` means success, nonzero means business error.
- Common pagination/query parameters include `page`, `limit`, `order`, `order_by`, `key`, `pattern`, and `filter`, but verify each operation before using them.
- `filter` strings are documented per endpoint; preserve exact field names and operators from the spec.

## Safety

For live router interaction:

- Ask for or confirm the base URL and token before making requests.
- Treat `POST`, `PUT`, `PATCH`, and `DELETE` as mutating operations and confirm before executing them.
- For read-only `GET` requests, avoid exposing tokens in logs or final answers.
- If the docs and the user's device behavior conflict, report the mismatch and prefer observed device behavior for that device.

## Output Guidance

When answering API questions:

- Cite the spec file path, path, method, and `operationId` when available.
- Include concise request examples only after validating required fields.
- Mention business-level success checks for mutation examples.
- If generating client code, model reusable auth, base URL configuration, error handling, and response body `code` checks.
