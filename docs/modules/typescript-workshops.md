# TypeScript Workshops Module

> **Living document.** Read this before modifying the module. Update it in the same change whenever the module's behavior, endpoints, files, or dependencies change.

**Source:** `src/` · **Last verified:** 2026-09-06

## Purpose

Four standalone demo scripts run with `ts-node`. Each is a complete, self-contained workshop that an attendee runs top to bottom against Stellar testnet. There is no shared library and nothing imports anything else in `src/`: helper functions are duplicated per file on purpose, so a single file reads end to end.

Blast radius is limited to the live demo. Nothing else in the repo imports these files.

## Structure

| File | Purpose |
|---|---|
| `soroswap.ts` | Soroswap swap + add-liquidity flow using `@soroswap/sdk`. |
| `defindex.ts` | DeFindex vault create + deposit flow using `@defindex/sdk`. |
| `soroswap-typescript.ts` | Same Soroswap flow, no Soroswap SDK: raw `Contract.call` against the router. |
| `defindex-typescript.ts` | Same DeFindex flow, no DeFindex SDK: raw `Contract.call` against a vault factory. |

## Public surface

Each file is an entrypoint that calls its own workshop function at import time. Run via npm scripts (`package.json:13-16`):

| Command | File |
|---|---|
| `npm run soroswap` | `src/soroswap.ts` |
| `npm run defindex` | `src/defindex.ts` |
| `npm run soroswap-direct` | `src/soroswap-typescript.ts` |
| `npm run defindex-direct` | `src/defindex-typescript.ts` |

## Key methods

SDK versions:

- **`soroswapWorkshop()`** (`src/soroswap.ts:210`) - 5 steps: random keypair, Friendbot funding (`:233`), swap 10 XLM to USDC (`:248`), balance check, add liquidity.
- **`executeSwap(...)`** (`src/soroswap.ts:89`) - the quote → build → sign → send pattern the workshop is built to teach: `soroswapSDK.quote` (`:99`), `soroswapSDK.build` (`:119`), local signing (`:130`), `soroswapSDK.send` (`:134`).
- **`getTokenBalance(contractId, walletAddress)`** (`src/soroswap.ts:62`) - reads a SAC/token balance by *simulating* a `balance` call rather than submitting; returns `0n` on any error (`:80-83`), so a failure looks like an empty wallet.
- **`defindexWorkshop()`** (`src/defindex.ts:35`) - `createVaultWithDeposit` (`:114`) then `depositToVault` (`:165`) from a second wallet. The role map keys 0-3 (emergency manager, fee receiver, manager, rebalance manager) are documented inline at `src/defindex.ts:62-74`.

Direct-call versions:

- **`invokeContract(contractId, method, params, source, sim)`** (`src/soroswap-typescript.ts:76`, near-duplicate at `src/defindex-typescript.ts:83`) - the core teaching helper: build → simulate → detect simulation error → pad resources → `assembleTransaction` → sign → send → poll. Fee padding is hardcoded (`+10000000` stroops at `src/soroswap-typescript.ts:105-107`, `+500000` instructions at `:111`, `+100000` resource fee at `:118-122`) to avoid resource-limit failures during a live demo.
- **`createVault(...)`** (`src/defindex-typescript.ts:270`) - invokes `create_defindex_vault` on the factory with six positional args (`:308-315`).
- **`depositToVault(...)`** (`src/defindex-typescript.ts:337`) - invokes `deposit(amounts_desired, amounts_min, to, invest)` (`:353-362`); it derives `amounts_min` from `slippageBps` (`:347-349`). The other place that does real slippage math is `addLiquidity` (`src/soroswap-typescript.ts:285-286`), using the same formula. Neither *swap* path does - see Gotchas.
- **`buildRolesMap` / `buildAssetsArray` / `buildNameSymbolMap`** (`src/defindex-typescript.ts:181`, `:210`, `:254`) - hand-built `xdr.ScVal` structures. This is what the SDK version hides, and the reason the direct file exists.

## Dependencies

- `@stellar/stellar-sdk` `^14.3.2`, `@soroswap/sdk` `^0.3.8`, `@defindex/sdk` `^0.1.1`, `dotenv` `^16.4.7` (`package.json:18-23`).
- Env vars: `SOROSWAP_API_KEY` (`src/soroswap.ts:34`), `DEFINDEX_API_KEY` (`src/defindex.ts:19`), `DEFINDEX_FACTORY` (`src/defindex-typescript.ts:51`).
- Network endpoints, all testnet: Horizon `https://horizon-testnet.stellar.org`, Soroban RPC `https://soroban-testnet.stellar.org` (`src/soroswap.ts:19-20`), Soroswap API `https://api.soroswap.finance` (`src/soroswap.ts:21`).
- Hardcoded testnet contract IDs: Soroswap router (`src/soroswap-typescript.ts:44`, `src/defindex-typescript.ts:47`, `src/defindex.ts:91`), Soroswap USDC (`src/soroswap.ts:243`), vault asset and strategy (`src/defindex.ts:84-86`).

## Gotchas & invariants

- **Failures are swallowed, so a "successful" run can be a no-op.** `soroswapWorkshop` catches swap and liquidity errors and keeps going (`src/soroswap.ts:253-256`, `:283-286`), then prints "Workshop Completed!". If the swap failed, `receivedAmount` stays `0n` and step 5 adds liquidity with a zero amount (`:273`). The direct version substitutes a 1 XLM fallback instead (`src/soroswap-typescript.ts:414`). Check the log body, not the final banner.
- **`src/soroswap.ts:137` reaches into undocumented XDR internals** (`swapResult.returnValue._value[1]._value._attributes.lo._value`) with no type guard. Any SDK response-shape change breaks the swap step. The direct version does the same job properly via `scValToNative` (`src/soroswap-typescript.ts:235`).
- **No real slippage protection in the Soroswap paths.** `minAmountOut` is hardcoded to `0` (`src/soroswap-typescript.ts:198`); the SDK version asks for 500 bps slippage (`src/soroswap.ts:106`) but never verifies the received amount.
- **Secret keys are printed to stdout** (`src/soroswap.ts:224`, `src/defindex.ts:49`, `src/soroswap-typescript.ts:365`, `src/defindex-typescript.ts:420`). Fine for throwaway testnet keypairs during a live demo, but do not copy the pattern anywhere else.
- **Two different funding methods.** Soroswap files use Horizon Friendbot (`src/soroswap.ts:233`); DeFindex files use `sorobanServer.requestAirdrop` (`src/defindex.ts:53`). If one rate-limits, the other may still work.
- **`npm run defindex-direct` fails fast without `DEFINDEX_FACTORY`.** The default is the literal `"YOUR_FACTORY_ADDRESS_HERE"` (`src/defindex-typescript.ts:51`) and the run throws at `:475-481`. No factory address is committed anywhere in the repo, so this script cannot be run as-is.
- **The two `invokeContract` copies poll differently.** `src/soroswap-typescript.ts:135-154` returns early for any non-`PENDING` send status then loops on `NOT_FOUND`; `src/defindex-typescript.ts:141-146` loops while status is `PENDING` or `NOT_FOUND`. Fix bugs in both, or neither.
- `tsconfig.json:7` sets `strict: true`, yet the files rely on `as any` casts (`src/soroswap.ts:77`). Do not assume type safety is load-bearing here.

## Testing

No tests. `package.json:12-17` defines no `test` script and there are no spec files under `src/`. Verification is manual: run the script against testnet and read the log. _TBD, unverified_ whether these flows still succeed on current testnet contracts.
