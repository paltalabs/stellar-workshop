# stellar-workshop

Public teaching repo: the same Soroswap and DeFindex flows on Stellar testnet, once through the SDKs
and once through raw contract calls, plus three small Soroban contracts. Attendees follow `README.md`,
so change it together with the script it describes. Nothing here is deployed, and no other repo depends
on it.

## Commands

```bash
npm ci
npx tsc --noEmit
npm run soroswap                                # needs SOROSWAP_API_KEY
npm run defindex                                # needs DEFINDEX_API_KEY
npm run soroswap-direct
DEFINDEX_FACTORY=C... npm run defindex-direct   # fails without it

make build    # wasm32v1-none, the path scripts/deploy/ reads
make test     # builds, then runs cargo test; there are no tests
make fmt      # check only
```

- There is no CI and no test in either language. The only end-to-end check is a real run.
- Every `npm run` script creates wallets through Friendbot and submits testnet transactions.
- `scripts/deploy/*.sh` don't pass `--network`: they deploy to the `stellar` CLI's default network.
  Check it is testnet first.
- After `cp .env.example .env`, replace the values with your own keys.

## Before a workshop

- Testnet is reset periodically and every deployed contract disappears. The IDs hardcoded in `src/` and
  `scripts/` (router, USDC, vault, strategy) predate a reset, so no flow completes until
  they are replaced. Test one with `stellar contract fetch --id <id> --network testnet`.
- Current testnet addresses are in `public/testnet.contracts.json` of `soroswap/core` (router) and
  `defindex-io/stellar-contracts` (factory, strategies). Replace an ID everywhere it appears: nothing shares them.
- `src/soroswap.ts` and `src/defindex.ts` are written for old SDK versions, and the live APIs have moved
  on: vault creation takes different field names, and `/send` returns a parsed `result` instead of
  `returnValue`. Upgrade the SDK and the code that uses it together. `ts-node` type-checks, so bumping
  only the version stops the script from starting.
- "Workshop Completed!" is not proof of success: the Soroswap scripts catch a failed swap or liquidity
  step and still print it. Read the log above it.

## Module docs

`docs/modules/README.md` routes each source path to one doc. Read only the doc of the module you change.
They hold what the code can't tell you: quirks, invariants, contracts with other modules. When your
change alters one of those, rewrite that line in the same change. No file maps, changelogs or dates,
150 lines max per doc, and never business or private information (partner terms, prices, people, deals).
