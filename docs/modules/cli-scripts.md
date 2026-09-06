# CLI Scripts Module

> **Living document.** Read this before modifying the module. Update it in the same change whenever the module's behavior, endpoints, files, or dependencies change.

**Source:** `scripts/` · **Last verified:** 2026-09-06

## Purpose

Eight one-line `stellar` CLI invocations used live during the workshop to deploy the Rust contracts, call them, and read balances. Each file is a single command with no shebang, no `set -e`, and no arguments: they are copy-paste snippets kept in files so the presenter does not retype long contract IDs.

## Structure

| File | What it does |
|---|---|
| `deploy/soroswap_deploy_simple.sh` | Deploys `soroswap_simple.wasm` with `--router_address`. |
| `deploy/soroswap_deploy_auth.sh` | Deploys `soroswap_auth.wasm` with `--router_address`. |
| `deploy/defindex_zap_deploy.sh` | Deploys `defindex_zap.wasm` with `--vault_address`, `--router_address`, `--underlying_asset`. |
| `fetch/fetch_defindex_vault_wasm.sh` | `stellar contract fetch` of a deployed testnet vault into `./contracts/wasms/defindex_vault.wasm`. |
| `soroswap_swap.sh` | Invokes `swap` on a deployed swap contract. |
| `defindex_deposit.sh` | Invokes `deposit` on a deployed zapper contract. |
| `balance.sh` | Simulates `balance` for a G-address (`--send no`). |
| `contractBalance.sh` | Same, for a C-address (contract) holder. |

## Public surface

The deploy and invoke scripts line up exactly with the contract signatures documented in `docs/modules/soroban-contracts.md`:

| Script | Contract entrypoint it targets |
|---|---|
| `scripts/deploy/soroswap_deploy_simple.sh:1` | `SoroswapSimple::__constructor(router_address)` (`contracts/soroswap-simple/src/lib.rs:50`) |
| `scripts/deploy/soroswap_deploy_auth.sh:1` | `SoroswapAuth::__constructor(router_address)` (`contracts/soroswap-auth/src/lib.rs:60`) |
| `scripts/deploy/defindex_zap_deploy.sh:1` | `DeFindexSimple::__constructor(vault_address, router_address, underlying_asset)` (`contracts/defindex-zap/src/lib.rs:65`) |
| `scripts/soroswap_swap.sh:1` | `swap(caller, token_in, token_out, amount)` - identical in `soroswap-auth` (`contracts/soroswap-auth/src/lib.rs:96`) and `soroswap-simple` (`contracts/soroswap-simple/src/lib.rs:69`); which one the hardcoded `--id` points at is not determinable from source. |
| `scripts/defindex_deposit.sh:1` | `deposit(caller, token_in, amount)` (`contracts/defindex-zap/src/lib.rs:98`) |

## Dependencies

- The `stellar` CLI, installed separately. Nothing in this repo installs or pins it.
- A locally configured CLI identity named `me` - every script hardcodes `--source me` or `--source-account me`. Nothing in the repo creates it.
- `--network testnet` on the five invoke/fetch scripts. The three `scripts/deploy/*.sh` pass no `--network` at all.
- `make build` must have run first: the deploy scripts read `./target/wasm32v1-none/release/*.wasm`.

## Gotchas & invariants

- **Not executable, and no shebang.** All eight files are mode `644` with a single unterminated line. Run them as `bash scripts/<name>.sh` from the repo root, or paste the line. `./scripts/<name>.sh` will not work.
- **The deploy scripts pin no network.** `soroswap_deploy_simple.sh`, `soroswap_deploy_auth.sh` and `defindex_zap_deploy.sh` omit `--network`, so they deploy to whatever the `stellar` CLI has configured as its default (or `STELLAR_NETWORK`). Every other script passes `--network testnet` explicitly. Set the default to testnet before a live demo, or add the flag.
- **Paths are repo-root relative.** `./target/...` in the deploy scripts and `./contracts/wasms/...` in the fetch script assume the working directory is the repo root.
- **Hardcoded deployed contract IDs go stale.** `scripts/soroswap_swap.sh:1`, `scripts/defindex_deposit.sh:1`, `scripts/balance.sh:1`, `scripts/contractBalance.sh:1` and `scripts/fetch/fetch_defindex_vault_wasm.sh:1` all point at instances someone deployed previously, plus a hardcoded `G...` account. After a fresh deploy, these IDs must be replaced by hand.
- **`fetch_defindex_vault_wasm.sh` overwrites a committed binary.** It writes over `contracts/wasms/defindex_vault.wasm`, which `contracts/defindex-zap/src/defindex_vault.rs:1` imports at compile time. Running it changes the zapper's vault client interface; rebuild and re-check the `deposit` call afterwards.
- **The deploy scripts pass constructor args after `--`,** which is what makes `__constructor` run at deploy time. Dropping the `--` section leaves the contract's instance storage unset, and the `.unwrap()` in each storage getter will panic on the first call.
- README `README.md:189-192` claims `scripts/deploy/` also covers "Custom token implementations". No such script exists.

## Testing

No tests, and none are meaningful here. Verification is running the command against testnet and reading the CLI output.
