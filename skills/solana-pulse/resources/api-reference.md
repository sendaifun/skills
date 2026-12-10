# Solana Pulse API Reference

Base URL: `https://solana.pulsegateway.dev`

- HTTP: `POST /api/tools/<name>` with a JSON body of inputs.
- MCP: Streamable HTTP at `/mcp`, `tools/call` with the tool name.
- Live docs for every input and output, with a ready-to-run `example`: `GET /api/tools/<name>`. All tools: `GET /api/tools`.
- `network` is optional on every tool: `"mainnet-beta"` (default) or `"devnet"`.

Prices: 25 free calls per tool per day per caller, then per call in USDC via x402 on Solana or Base: $0.005 `token_safety`, `find_token`; $0.01 `send_check`, `check_address`, `read_transaction`; $0.02 `read_wallet`, `check_tx`, `tx_matches`; $0.05 `rug_check`, `token_traders`. Failed calls are never charged.

## check_tx

Dry-runs a transaction on mainnet and reports what it would do.

| Input | Type | Notes |
|-------|------|-------|
| `tx` | string (base64) | Signed or not; legacy, v0 or v1 |

| Output | Type | Meaning |
|--------|------|---------|
| `verdict` | `"OK"` \| `"REVIEW"` \| `"BLOCK"` | The worst check wins: any fail is BLOCK, any warn is REVIEW |
| `summary` | string | The verdict and the main reason in one sentence |
| `fee_payer`, `signers` | string, string[] | Who pays the fee and who signs |
| `checks[]` | `{ name, result, detail }` | `name`: simulation, blockhash, already_landed, fee_payer_balance, token_approval, authority_change, wallet_reassigned, close_to_other, unknown_programs, priority_fee, outflow. `result`: pass / info / warn / fail |
| `balance_changes[]` | `{ wallet, is_you, token, symbol, before, after, change, raw_change, decimals }` | Every wallet's SOL and token changes; negative `change` means the wallet loses it |
| `steps[]` | object[] | Every instruction, decoded |
| `fee` | object | Base, priority and total fee; compute unit limit and price |

## tx_matches

Confirms a transfer or swap does exactly what was asked.

| Input | Type | Notes |
|-------|------|-------|
| `tx` | string (base64) | The transaction to check |
| `expected.action` | `"transfer"` \| `"swap"` | Default `"transfer"` |
| `expected.token` | `"SOL"` or mint address | Transfers: the token to send |
| `expected.amount` | string (decimal) | Normal units: `"5"` = 5 USDC. Swaps: the amount sold |
| `expected.to` | wallet address | Transfers: the person's wallet, not their token account |
| `expected.from` | wallet address | Optional; default is the fee payer |
| `expected.sell`, `expected.buy` | `"SOL"` or mint address | Swaps only |

| Output | Type | Meaning |
|--------|------|---------|
| `verdict` | `"MATCH"` \| `"MISMATCH"` | MISMATCH: don't sign |
| `summary` | string | Names the first thing that's off |
| `compared[]` | `{ what, expected, actual, ok }` | token, amount, to, from, simulation |
| `transfers[]` | object[] | Every transfer in the transaction |
| `unexpected[]` | string[] | Anything not asked for: extra transfers, approvals, authority changes, closed accounts, other programs |
| `received`, `fees`, `extra_spent` | object | Swaps only: what reaches your wallet, cuts to other wallets, tips paid in the sold token |

## token_safety

| Input | Type | Notes |
|-------|------|-------|
| `token` | mint address | Resolve tickers with `find_token` first |
| `quick` | boolean | Optional; skips the slower checks |

| Output | Type | Meaning |
|--------|------|---------|
| `verdict` | `"SAFE"` \| `"CAUTION"` \| `"AVOID"` | AVOID: a check failed. CAUTION: a warning. SAFE: no warnings |
| `summary` | string | The verdict explained |
| `rug_chance` | `{ level: "high", reasons }` \| null | Set only when the known rug signs are present |
| `about` | object | symbol, decimals, supply, token program, who can mint / freeze, Token-2022 extensions, price, liquidity, holders, top-10 share, creator and its launch count, whether metadata can change |

## send_check

| Input | Type | Notes |
|-------|------|-------|
| `to` | address | Where the money is going |
| `token` | `"SOL"` or mint address | Optional, default `"SOL"`; what is being sent |
| `amount` | string (decimal) | Optional; catches more decimals than the token has |
| `from` | wallet address | Optional; lets it spot lookalikes of addresses this wallet paid before |

| Output | Type | Meaning |
|--------|------|---------|
| `verdict` | `"OK"` \| `"REVIEW"` \| `"BLOCK"` | BLOCK: the money can't reach someone who can use it, or the address imitates one paid before |
| `kind` | string | What the address is |
| `checks[]` | `{ name, result, detail, source }` | Each reason |

## Other tools

| Tool | Use it to | Inputs |
|------|-----------|--------|
| `find_token` | Get the real mint behind a ticker (copycats reuse tickers) | `name` |
| `check_address` | Identify an address: wallet, program, token, how busy, known names | `address` |
| `read_transaction` | Read what a landed or failed transaction really did | `signature` |
| `read_wallet` | A wallet's recent money moves and warning signs | `wallet`, `how_many?`, `before?` |
| `rug_check` | Full written rug check of a token | `token`, `quick?`, `insiders?`, `trades?`, `hours?` |
| `token_traders` | Who traded a token from launch: snipers, insiders, sellers | `token`, `pool?`, `hours?`, `max_trades?`, `how_many?` |
