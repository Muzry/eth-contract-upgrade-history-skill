# eth-contract-upgrade-history

Query the full upgrade history of an EVM proxy contract.

## What it does

Fetches all `Upgraded` events via `eth_getLogs` and returns:
- Block number
- New implementation contract address
- Transaction hash

## How to trigger

Just describe what you need:

- "Show me the upgrade history of `0x1234...`"
- "How many times has this contract been upgraded?"
- "What are the past implementation addresses for USDC?"

## Supported proxy standards

- **EIP-1967** (TransparentProxy / UUPS) — implementation address in `topics[1]`
- **Legacy Zeppelin proxy** (e.g. USDC) — implementation address in `data` field

## Output

Markdown table with columns: `Block` | `Implementation Address` | `TX Hash`
