# stellar-workshop

## Entry summary

Educational workshop repo by PaltaLabs for teaching Stellar and Soroban DeFi development on testnet.
It teaches two flows twice over: a Soroswap swap plus add-liquidity, and a DeFindex vault create plus deposit.
Each flow ships in an SDK version and a raw `@stellar/stellar-sdk` contract-call version, so attendees see what the SDK hides.
Three small Rust contracts extend that into Soroban's authorization model: proxy swap, authorized-aggregator swap, and a swap-and-deposit zapper.
PaltaLabs tooling used: `@soroswap/sdk`, `@defindex/sdk`, the Soroswap REST API, the deployed Soroswap Router, and a DeFindex vault WASM.
Nothing here is production code. Slippage, deadlines, and error handling are deliberately simplified.

## What it teaches, in order

Per `README.md:104-118`, verified against the sources:

1. Soroswap flow (`src/soroswap.ts:210`): create wallet, fund via Friendbot, swap XLM to USDC, check balances, add liquidity.
2. DeFindex flow (`src/defindex.ts:35`): create manager wallet, configure roles and fees, create vault with initial deposit, create a second depositor, deposit again.
3. The same two flows without SDKs (`src/soroswap-typescript.ts`, `src/defindex-typescript.ts`), building `ScVal` args and transactions by hand.
4. Optional Rust track: three contracts under `contracts/`, read in the order simple, auth, zap.

## Stack

- TypeScript on `ts-node`, CommonJS, `strict: true` (`tsconfig.json`). Deps at `package.json:18-28`.
- Rust Soroban contracts, `soroban-sdk` 23.0.2 (`Cargo.toml:14-15`), toolchain pinned to 1.89.0 / `wasm32v1-none` (`rust-toolchain.toml`).
- Stellar testnet only: Horizon and Soroban RPC testnet URLs (`src/soroswap.ts:19-20`).

## Layout

| Path | What it is |
|---|---|
| `src/` | Four standalone workshop scripts. See `docs/modules/typescript-workshops.md`. |
| `contracts/` | Three Soroban crates plus imported WASM blobs. See `docs/modules/soroban-contracts.md`. |
| `scripts/` | One-line `stellar` CLI snippets. See `docs/modules/cli-scripts.md`. |
| `README.md` | The workshop script itself. Treat as narrative, not spec. |
| `docs/modules/README.md` | Module doc router. Start here before touching any module. |

## Build and run

```bash
npm install                 # README.md:53-55
npm run soroswap            # package.json:13
npm run defindex            # package.json:14
npm run soroswap-direct     # package.json:15
DEFINDEX_FACTORY=C... npm run defindex-direct   # package.json:16, README.md:99

make build                  # Makefile:9-10 -> cargo build --target wasm32v1-none --release
make test                   # Makefile:6-7 -> cargo test (no tests exist)
make fmt                    # Makefile:12-13 -> cargo fmt --all --check
```

Env vars: `SOROSWAP_API_KEY` (`src/soroswap.ts:34`), `DEFINDEX_API_KEY` (`src/defindex.ts:19`), `DEFINDEX_FACTORY` (`src/defindex-typescript.ts:51`). Copy `.env.example` to `.env` (`README.md:57-63`). Note that `.env.example` has real-looking key values committed; do not reuse or echo them.

## Cross-repo dependencies

| Dependency | Kind | Evidence |
|---|---|---|
| `@soroswap/sdk` `^0.3.8` | npm package | `package.json:20`, used at `src/soroswap.ts:12,33` |
| `@defindex/sdk` `^0.1.1` | npm package | `package.json:19`, used at `src/defindex.ts:1,18` |
| Soroswap REST API `https://api.soroswap.finance` | service | `src/soroswap.ts:21` |
| Soroswap Router, testnet `CCMAPXWVZD4USEKDWRYS7DA4Y3D7E2SDMGBFJUCEXTC7VN6CUBGWPFUS` | deployed contract | `src/soroswap-typescript.ts:44`, `src/defindex-typescript.ts:47`, `src/defindex.ts:91`, all three `scripts/deploy/*.sh:1` |
| Soroswap Router WASM | compile-time import | `contracts/{soroswap-simple,soroswap-auth,defindex-zap}/src/soroswap_router.rs:1` |
| DeFindex vault WASM, fetched from testnet `CDM7U3IQTUE65ZUFOBLV7NI46GYHNBSXAYAXJ3W3EK4Z7S2RE2EYIBDW` | compile-time import | `contracts/defindex-zap/src/defindex_vault.rs:1`, `scripts/fetch/fetch_defindex_vault_wasm.sh:1` |
| DeFindex vault factory | deployed contract, address supplied by env | `src/defindex-typescript.ts:51` |
| OpenZeppelin `stellar-contracts` (`stellar-access`, `stellar-macros`, ...) | declared, unused | `Cargo.toml:17-47`; no crate depends on them |

No `create-soroban-dapp` and no `soroban-toolkit` usage anywhere in the repo.

## Known README drift

Stale workshop material is a real problem for attendees. Verified mismatches:

- `README.md:185` gives `cargo build --target wasm32-unknown-unknown --release`. The real target is `wasm32v1-none` (`Makefile:10`, `rust-toolchain.toml:3`), and the deploy scripts read `./target/wasm32v1-none/release/`. The README command produces nothing they can deploy.
- `README.md:141` says the contracts use OpenZeppelin Stellar contracts. They do not; each crate declares only `soroban-sdk` (`contracts/*/Cargo.toml:10`).
- `README.md:192` lists "Custom token implementations" under `scripts/deploy/`. No such script exists.
- `README.md:248` points at a LICENSE file. There is none in the repo.
- `README.md:39` requires Node.js 18+. _TBD, unverified_ - `package.json` declares no `engines` field.

When you fix code that a README section describes, check this list and update it too. Attendees follow the README.

## Module docs

`docs/modules/README.md` routes each source path to one doc. Before changing a module, read only its doc, never the whole folder.

A module doc holds only what the code can't tell you: quirks, invariants, footguns, and contracts with other modules. No file maps, endpoint lists, changelogs or dates; git has the history.

- Update the doc only when your change adds, changes or invalidates one of those. Rewrite the affected lines and delete what is no longer true; don't append.
- Budget: 150 lines and 8 KB per doc. Over budget means prune before adding.
- Never write business or private information: partner or customer names tied to commercial terms, prices, negotiated fees, deal status, people and roles, internal discussions, or who decided what and when. State the technical rule without the story ("the fee is set per partner, `fee_bps`").
- Verify every claim against the source; anchor by symbol name, not line number.
- A new module gets its doc and a README row in the same change.
