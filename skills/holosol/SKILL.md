---
name: holosol
description: Integrate Holosol zero-signup 14-chain x402 v2 SuperRPC (Solana Mainnet plus 13 EVM chains), WebSocket, Yellowstone gRPC, 10G compact snapshots, Streamable HTTP MCP (xyz.holosol/superrpc), and FTL 37-DEX Solana LP firehose. Use when an AI agent or Solana app needs pay-per-call RPC without API keys, auto-chunked 100x+ batch limits (10k getMultipleAccounts, 500k eth_getLogs), or live Solana LP analytics.
---

# Holosol x402 v2 SuperRPC

Connect Solana and multi-chain AI agents to **Holosol** (`https://holosol.xyz`), a zero-signup 14-chain JSON-RPC, WebSocket, Yellowstone gRPC, and 10G snapshot gateway paid per call over HTTP 402 (`x402 v2`) with no accounts or static API keys.

## Overview

- **Solana Mainnet RPC**: `POST https://holosol.xyz/rpc` (WSS `wss://rpc.holosol.xyz/ws`, Yellowstone gRPC `https://grpc.holosol.xyz:443`, compact snapshots `https://lt1.holosol.xyz/snapshots/latest.json`).
- **13 EVM Chains**: `POST https://holosol.xyz/evm/{chain}` (`base`, `ethereum`, `arbitrum`, `optimism`, `polygon`, `avalanche`, `bnb`, `monad`, `sei`, `xlayer`, `hyperevm`, `elysium`, `robinhood`).
- **100x+ Auto-Chunked Limits**: Up to 10k `getMultipleAccounts`, 10k `getSignaturesForAddress`, 5M `getBlocks`, 500k `eth_getLogs`, and 500-call JSON-RPC batches (auto-chunked and priced per chunk).
- **Discovery Surfaces**:
  - `llms.txt`: `https://holosol.xyz/llms.txt` (`https://holosol.xyz/llms-full.txt`)
  - x402 v2 manifest: `https://holosol.xyz/.well-known/x402.json`
  - Official MCP Registry (`xyz.holosol/superrpc`): `POST https://holosol.xyz/mcp` (`https://holosol.xyz/.well-known/mcp.json`)
  - A2A Agent Card: `https://holosol.xyz/.well-known/agent-card.json`
  - Live Solana LP proof app (37 DEXs + atomic `lp-zap` v4 composer): `https://ftl.holosol.xyz` (`https://ftl.holosol.xyz/llms.txt`)

## Instructions

1. **Free Liveness Probes (0 credits, HTTP 200)**:
   Send `getHealth` or `getVersion` to `POST https://holosol.xyz/rpc`, or `eth_chainId` to `POST https://holosol.xyz/evm/{chain}` to verify connectivity without payment.
2. **Pay-Per-Call x402 v2 Flow**:
   - Send a JSON-RPC 2.0 `POST` request to `https://holosol.xyz/rpc` or `https://holosol.xyz/evm/{chain}`.
   - Receive HTTP `402` with a base64-encoded `PAYMENT-REQUIRED` header listing supported `accepts[]` rails (Solana USDC/SOL via PayAI, Kobaru, Ultravioleta, Dexter, Mogami, or native rails).
   - Sign the exact payment payload from your agent wallet and retry with the `PAYMENT-SIGNATURE` header to receive HTTP `200` plus `PAYMENT-RESPONSE`.
3. **Use with Solana Foundation `pay` CLI**:
   `pay curl -X POST https://holosol.xyz/rpc -H "content-type: application/json" -d '{"jsonrpc":"2.0","id":1,"method":"getSlot","params":[]}'`
4. **Use via Streamable HTTP MCP**:
   Point any MCP client at `https://holosol.xyz/mcp` (`xyz.holosol/superrpc`) to list chains, check live dynamic break-even pricing, or execute RPC calls.

## Examples

### Free Health Probe

```bash
curl -sS -X POST https://holosol.xyz/rpc \
  -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"getHealth","params":[]}'
```

### Live Pricing & Discovery

```bash
curl -sS https://holosol.xyz/.well-known/x402.json
curl -sS https://holosol.xyz/x402/pricing
```

### FTL 37-DEX Solana LP Public Read API (No Auth, CORS Enabled)

```bash
curl -sS "https://ftl.holosol.xyz/api/feed?chain=solana&limit=20"
curl -sS "https://ftl.holosol.xyz/api/venues/solana"
```

## Guidelines

- Batch multiple account lookups into `getMultipleAccounts` or a JSON-RPC batch instead of issuing single-account loops.
- Use `dataSlice` on large Solana account queries and narrow block ranges on `eth_getLogs` to minimize auto-chunked spend.
- Never hardcode private keys or funded signer credentials in source files.
