---
name: eth-contract-upgrade-history
description: Use when asked to find a contract's upgrade history, list past implementation addresses, or trace when a proxy was upgraded on EVM chains
---

# ETH Contract Upgrade History

## Overview

Use `eth_getLogs` via RPC to fetch all `Upgraded` events for a proxy contract and return the upgrade history directly.

**Always present results as a markdown table** with columns: `Block`, `Implementation Address`, `TX Hash`.

---

## Steps

1. **Get the deployment block** so you don't query from block 0:
```bash
cast creation-block <proxy_address> --rpc-url $ETH_RPC_URL
```

2. **Fetch all Upgraded events** via `eth_getLogs`:
```bash
curl -s https://ethereum-rpc.publicnode.com \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0","id":1,"method":"eth_getLogs",
    "params":[{
      "fromBlock": "<deploy_block_hex>",
      "toBlock": "latest",
      "address": "<proxy_address>",
      "topics": ["0xbc7cd75a20ee27fd9adebab32041f755214dbc6bffa90cc0225b39da2e5c2d3b"]
    }]
  }'
# Parse: implementation is in topics[1] if indexed, otherwise in data (last 40 chars)
# Use Python for reliable parsing — see example below
```

3. **Parse each log** — implementation address may be in `topics[1]` (indexed) or `data` (non-indexed):
```python
topics = log.get("topics", [])
data   = log.get("data", "")
if len(topics) > 1:
    impl = "0x" + topics[1][-40:]
elif len(data) >= 40:
    impl = "0x" + data[-40:]
```

4. **Present the results** as a markdown table: Block, Implementation Address, TX Hash.

---

## Key Topics

| Event | Topic0 |
|-------|--------|
| `Upgraded(address indexed impl)` — EIP-1967 | `0xbc7cd75a20ee27fd9adebab32041f755214dbc6bffa90cc0225b39da2e5c2d3b` |
| `AdminChanged(address,address)` — OZ v4 | `0x7e644d79422f17c01e4894b5f4f588d331ebfa28653d42ae832dc59e38c9798f` |

---

## Block Range

`fromBlock` and `toBlock` both accept a hex block number or `"latest"`. If the user specifies a range, use it directly:

```python
from_block = hex(10_000_000)   # e.g. "0x989680"
to_block   = hex(15_000_000)   # e.g. "0xE4E1C0"
# or: to_block = "latest"
```

## Batching (if RPC rejects large range)

Split into 10,000-block chunks. Use the deploy block as the lower bound. Run multiple requests and merge results.

---

## Fallback Public RPCs

If no `$ETH_RPC_URL` is set, use: `https://ethereum-rpc.publicnode.com`
