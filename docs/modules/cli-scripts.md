# CLI Scripts

**Source:** `scripts/`

## Purpose

One-line `stellar` CLI snippets used live in the workshop to deploy the Rust contracts, call them, and read balances. They are copy-paste commands kept in files so the presenter does not retype contract IDs, not real scripts.

## Gotchas & invariants

- **Not executable, no shebang, no arguments.** Run them as `bash scripts/<name>.sh` from the repo root, or paste the line. `./scripts/<name>.sh` does not work.
- **Paths are repo-root relative.** The deploy scripts read `./target/wasm32v1-none/release/*.wasm` (so `make build` must run first) and the fetch script writes `./contracts/wasms/`.
- **The deploy scripts pin no network.** The three `scripts/deploy/*.sh` omit `--network`, so they deploy to the `stellar` CLI's default network; every other script passes `--network testnet`. Set the default to testnet before a demo, or add the flag.
- **Every script needs a CLI identity named `me`** (`--source me` / `--source-account me`). Nothing in the repo creates it, and nothing installs or pins the `stellar` CLI.
- **Hardcoded contract IDs and accounts go stale.** The invoke, balance and fetch scripts point at previously deployed instances and a fixed `G...` account. After a fresh deploy, replace them by hand.
- **Constructor args go after `--`.** That section is what runs `__constructor` at deploy time. Drop it and the contract's instance storage stays empty, so the `.unwrap()` in its storage getters panics on the first call.
- **`soroswap_swap.sh` fits both swap contracts.** `soroswap-simple` and `soroswap-auth` expose the same `swap(caller, token_in, token_out, amount)`; which one the hardcoded `--id` targets can't be told from the repo.

## Contracts with other modules

- The deploy and invoke arguments must match the contract signatures in `contracts/` (see `soroban-contracts.md`). Renaming a constructor or entrypoint parameter breaks the matching script.
- `fetch/fetch_defindex_vault_wasm.sh` overwrites the committed `contracts/wasms/defindex_vault.wasm`, which the zapper imports at compile time. Running it can change the vault client interface; rebuild and re-check the zapper's `deposit` call afterwards.

## Testing

No tests. Verify by running the command against testnet and reading the CLI output.
