# CantorFi liquidation bot

Public reference liquidation bot for [CantorFi](https://www.cantorfi.xyz), a lending protocol on Base made of isolated vaults.

Each CantorFi vault lends one token against collateral in that same token. When a position's debt rises above the vault's liquidation threshold, anyone may repay part or all of the debt with `liquidatePartial` and receive the matching collateral plus the vault's liquidation bonus, minus the protocol share of that bonus.

This bot does exactly that, from your machine and your wallet. Started without a key, it only reads the chain and reports what could be liquidated and for how much. No executor contract, no API key, no CantorFi key.

- Full guide: https://www.cantorfi.xyz/bots
- How liquidations work: https://www.cantorfi.xyz/defi-liquidations
- Protocol documentation: https://www.cantorfi.xyz/docs

## Network values

| Value | Base |
| --- | --- |
| Chain id | `8453` |
| Public RPC for the scan | `https://base-rpc.publicnode.com` (50,000 blocks per log query) |
| CantorFi contract | `0x07a49526f2Bac012d80E4659D1c4640Fac49e7c5` |
| Factory of the applications' vaults | `0xaAf375db5BF40ddC9057109117d6CE512B1e3e39` |
| Deployment block | `70486643` |

CantorFi's own vaults are listed by its contract; the vaults that registered applications create for themselves are listed by the factory. The bot watches both.

## Read-only quick start

No key, nothing signed. Node.js 20 or later.

```bash
git clone https://github.com/cantorfi/liquidation-bot.git
cd liquidation-bot
npm install

RPC_URL=https://base-rpc.publicnode.com \
PROTOCOL_ADDRESS=0x07a49526f2Bac012d80E4659D1c4640Fac49e7c5 \
CLIENT_FACTORY_ADDRESS=0xaAf375db5BF40ddC9057109117d6CE512B1e3e39 \
FROM_BLOCK=70486643 \
CHAIN_ID=8453 \
LOG_RANGE=50000 \
npm start -- --once
```

The bot lists every vault and every position that can be liquidated now.

The first pass reads every `Borrowed` event since the deployment block, so it depends on the RPC. The one in the command above is free, needs no key and serves 50,000 blocks per log query; the official `https://mainnet.base.org` refuses log queries. Progress is saved in the state file (`cantorfi-liquidation-state.json`): Ctrl+C stops the scan, the next start resumes it, and later passes take seconds.

## Liquidate with your wallet

Use a wallet dedicated to the bot, holding only the capital you accept to use and some ETH for gas. Add the key and `EXECUTE=1`, then leave it watching:

```bash
RPC_URL=https://base-rpc.publicnode.com \
PROTOCOL_ADDRESS=0x07a49526f2Bac012d80E4659D1c4640Fac49e7c5 \
CLIENT_FACTORY_ADDRESS=0xaAf375db5BF40ddC9057109117d6CE512B1e3e39 \
FROM_BLOCK=70486643 \
CHAIN_ID=8453 \
LOG_RANGE=50000 \
LIQUIDATOR_PRIVATE_KEY=<your dedicated wallet key> \
EXECUTE=1 \
MAX_REPAY=1000 \
MIN_PROFIT=1 \
npm start
```

`MAX_REPAY` caps the capital engaged per liquidation and `MIN_PROFIT` skips opportunities below your threshold (both in the vault token). The key is read locally by ethers and never leaves your machine.

There is no zero-capital liquidation: your wallet must hold the vault's token and a little ETH for gas. The profit is paid in that same token.

## How one pass works

1. **Discover.** The bot reads the vault lists from the CantorFi contract and from the factory, then every `Borrowed` event since the deployment block. Borrowers are cached in a state file, so later passes only scan new blocks. A position that is fully repaid or liquidated leaves the list; borrowing again brings it back.
2. **Preview.** For each open position it calls `previewLiquidation`, 200 positions per request: the exact amount to repay, the collateral you receive, your profit and any bad debt, at the current block. A healthy position returns zero and is skipped.
3. **Liquidate** (only with `EXECUTE=1`). It approves exactly the capital needed, simulates `liquidatePartial` in the latest block, sends it, then resets the approval to zero. A position already repaid or liquidated by someone else fails in simulation and costs nothing.

## Configuration

| Variable | Use | Description |
| --- | --- | --- |
| `RPC_URL` | Required | JSON-RPC endpoint of the CantorFi network. |
| `PROTOCOL_ADDRESS` | Required | CantorFi contract: the bot lists CantorFi's own vaults from it. |
| `FROM_BLOCK` | Required | Protocol deployment block, where the borrower scan starts. |
| `CLIENT_FACTORY_ADDRESS` | Optional | Factory of the vaults created by the applications registered on CantorFi: they are watched too. |
| `CHAIN_ID` | Recommended | Expected chain id; the bot stops on any other network. |
| `LIQUIDATOR_PRIVATE_KEY` | Execution | Your own wallet. It holds the repayment capital and the gas. Never shared. |
| `EXECUTE` | Execution | Set to 1 to send transactions. Without it the bot only reads and reports. |
| `MAX_REPAY` | Optional | Capital cap per liquidation, in the vault token (default: whole balance). |
| `MIN_PROFIT` | Optional | Minimum profit per liquidation, in the vault token (default 0). |
| `INTERVAL_SECONDS` | Optional | Delay between passes in watch mode (default 30). |
| `CONFIRMATIONS` / `REORG_DEPTH` | Optional | Blocks behind head, and blocks rescanned each pass (defaults 2 and 64). |
| `LOG_RANGE` | Optional | Blocks per `eth_getLogs` request (default 2000; a larger value is lowered automatically to the limit the RPC states). |
| `SCAN_PARALLEL` | Optional | Block ranges requested at a time during the scan (default 16). |
| `STATE_FILE` | Optional | Borrower cache; keep it so restarts only scan new blocks. |

`--once` runs a single pass and exits; without it the bot runs a pass every `INTERVAL_SECONDS` until Ctrl+C. `--help` prints this list.

## Output

Every line is one JSON event, easy to pipe into your own alerts: `started`, `scan` (progress of a long scan), `vault`, `opportunity`, `skipped` (with its reason), `executed` and `error`.

```json
{"event":"started","chainId":"8453","mode":"read-only","liquidator":null}
{"event":"vault","vault":"0x…","token":"USDC","borrowers":12,"liquidationsPaused":false}
{"event":"opportunity","borrower":"0x…","token":"USDC","repay":"850.000007","receive":"888.250007","profit":"38.25","badDebt":"0.0"}
```

## License

MIT. Provided as-is, without warranty. You pay the gas, you choose the capital at risk.
