# TypeScript Workshops

**Source:** `src/`

## Purpose

Four standalone `ts-node` scripts an attendee runs top to bottom against testnet: Soroswap and DeFindex flows, each once via the SDK and once via raw `Contract.call`. Nothing imports anything else in `src/`; helpers are duplicated per file on purpose so each file reads end to end.

## Gotchas & invariants

- **Failures are swallowed, so a "successful" run can be a no-op.** `soroswapWorkshop` catches swap and add-liquidity errors, keeps going, and still prints "Workshop Completed!". If the swap failed, the SDK version adds liquidity with a zero USDC amount; the direct version substitutes a 1-unit fallback. Read the log, not the banner.
- **`getTokenBalance` returns `0` on any error,** so a failed simulation looks like an empty wallet.
- **`executeSwap` in `soroswap.ts` reads the result through raw XDR internals** (`returnValue._value[1]._value._attributes.lo._value`) with no type guard. Any SDK response-shape change breaks it. The direct version decodes with `scValToNative` instead.
- **No real slippage protection on the swap paths.** The direct swap hardcodes `minAmountOut = 0`; the SDK swap asks for 500 bps but never checks the received amount. Only add-liquidity and the DeFindex deposit derive minimums from `slippageBps`.
- **Secret keys are printed to stdout** in all four files. Acceptable only for throwaway testnet keypairs; don't copy the pattern.
- **Two funding methods.** Soroswap files use Horizon Friendbot; DeFindex files use `sorobanServer.requestAirdrop`. If one is rate-limited the other may still work.
- **`npm run defindex-direct` needs `DEFINDEX_FACTORY`.** The fallback is the literal `"YOUR_FACTORY_ADDRESS_HERE"` and the script throws on it; no factory address is committed, so it can't run as-is.
- **The two `invokeContract` copies poll differently.** The Soroswap one returns early on any non-`PENDING` send status, then loops on `NOT_FOUND`; the DeFindex one loops while status is `PENDING` or `NOT_FOUND`. Fix bugs in both.
- **`strict: true` is not load-bearing.** The files lean on `as any` casts around simulation and error responses.

## Contracts with other modules

- All network endpoints and contract IDs (Soroswap router, USDC, vault asset and strategy) are hardcoded testnet values. They must match what `scripts/` and `contracts/` deploy against; nothing in the repo keeps them in sync.

## Testing

No tests and no `test` script. Verify by running the npm script against testnet and reading the log.
