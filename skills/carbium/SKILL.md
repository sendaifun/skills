---
name: carbium
creator: carbium
description: Build on Solana mainnet with Carbium. Use for JSON-RPC, DAS, WebSocket subscriptions, the Yellowstone gRPC Carbon Stream, webhooks, and the Quote API and router that return an unsigned transaction for the user's own wallet. Also use when code still calls the old carbium.io API hosts.
---

# Carbium

Carbium serves Solana mainnet APIs at `services.carbium.sh`. Accounts, keys and docs are at https://carbium.sh.

## Overview

This file is a short index. Carbium keeps the full guide for agents at https://carbium.sh/skill.md. Fetch it, then the file for the area the task needs, before writing code. Where this file and the guide differ, follow the guide.

| Area | Endpoint | Key goes in | Guide |
|---|---|---|---|
| RPC | `https://services.carbium.sh` | header `x-api-key` | https://carbium.sh/skill/rpc.md |
| DAS | `https://services.carbium.sh` | header `x-api-key` | https://carbium.sh/skill/das.md |
| Quote and router | `https://services.carbium.sh` | header `x-api-key` | https://carbium.sh/skill/quote.md |
| WebSocket | `wss://services.carbium.sh` | header `x-api-key` | https://carbium.sh/skill/websocket.md |
| Carbon Stream (Yellowstone gRPC) | `https://services.carbium.sh:9443` | metadata `x-token` | https://carbium.sh/skill/stream.md |
| Webhooks | `https://carbium.sh/v1/webhooks` | `Authorization: Bearer` | https://carbium.sh/skill/webhooks.md |
| Account API | `https://carbium.sh/v1` | `Authorization: Bearer` | https://carbium.sh/skill/account.md |

## Instructions

1. Fetch https://carbium.sh/skill.md and the guide for the area in the table above.
2. Get a key. A person signs in at https://carbium.sh. An agent can follow "Get a key with only a Solana keypair" in the guide. Service keys start with `c_serv_`.
3. Keep the key in the `CARBIUM_KEY` environment variable, on the server side.
4. Read plans, prices and limits from https://carbium.sh/pricing.md. Do not write them from memory.
5. For a quote, call `quote`, then `swap` with its `quoteId` within 30 seconds. `swap` returns one unsigned transaction. The user's own wallet checks it, signs it and sends it.

## Examples

### Read the current slot

This works with no key, at up to 30 calls a minute per IP address.

```bash
curl -s https://services.carbium.sh -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"getSlot"}'
```

### Quote 0.01 SOL to USDC

`quote` works with no key at the same limit. Send the key for your plan's limits.

```bash
curl -s https://services.carbium.sh -H "x-api-key: $CARBIUM_KEY" -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"quote","params":{"src_mint":"So11111111111111111111111111111111111111112","dst_mint":"EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v","amount_in":"10000000","slippage_bps":50}}'
```

### Move code off the old carbium.io hosts

| Old | Now |
|---|---|
| `https://rpc.carbium.io` | `https://services.carbium.sh` |
| `wss://wss-rpc.carbium.io` | `wss://services.carbium.sh` |
| `grpc.carbium.io` | `https://services.carbium.sh:9443` |
| `https://api.carbium.io` | the `quote` and `swap` methods at `https://services.carbium.sh` |

The quote parameters are `src_mint`, `dst_mint`, `amount_in` and `slippage_bps`. Read the rest in the quote guide.

## Guidelines

- **DO**: Treat amounts as decimal strings in base units and parse them with `BigInt`.
- **DO**: Send `"maxSupportedTransactionVersion": 1` with `getTransaction`, `getBlock` and `blockSubscribe`.
- **DO**: Read the HTTP status first, then `error.data.reason`, then `error.code`.
- **DO**: Tell the user that these endpoints are mainnet and a transaction they send moves real funds.
- **DON'T**: Ask for, print or store a private key or a seed phrase.
- **DON'T**: Retry `sendTransaction` automatically. Check `getSignatureStatuses` first.
- **DON'T**: Put a service key in browser code or in a commit.

## Common Errors

### Error: 401 `KEY_REQUIRED` or `UNKNOWN_KEY`
**Cause**: The method needs a key, or the key is wrong or only the short prefix from the dashboard.
**Solution**: Send the whole `c_serv_` key. Do not retry the same request.

### Error: 402 `CREDITS_EXHAUSTED`
**Cause**: The account has no credits left for the call.
**Solution**: Stop. The user adds credits or picks a plan at https://carbium.sh/account.

### Error: 403 `MODULE_NOT_ENABLED`
**Cause**: The key's account does not have the quote module, which `quote`, `swap`, `prices` and `health` need.
**Solution**: Add the free quote plan on the dashboard, or follow step 5 of "Get a key with only a Solana keypair" in https://carbium.sh/skill.md.

### Error: 429
**Cause**: The call is over a rate limit.
**Solution**: Wait for the time in `retry-after-ms` or `Retry-After`, then retry with backoff.

## References

- [Full guide for agents](https://carbium.sh/skill.md)
- [API docs](https://carbium.sh/docs)
- [Carbium plugin for Claude Code, Cursor and Codex](https://github.com/carbium-sh/skills)
- [MCP server](https://carbium.sh/sdk/mcp)
- [SDKs and command line tool](https://carbium.sh/sdk)
