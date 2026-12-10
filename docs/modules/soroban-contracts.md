# Soroban Contracts

**Source:** `contracts/`

## Purpose

Three teaching contracts, ordered as a ramp through Soroban's authorization model: `soroswap-simple` (passthrough, the caller's signature covers the router), `soroswap-auth` (takes custody first, so it must authorize the router's transfer itself), and `defindex-zap` (swap then vault deposit, back to the no-extra-auth pattern). The contrast between the first two is the point; the module-level doc comments in each `lib.rs` are the workshop narrative.

## Gotchas & invariants

- **Why `soroswap-auth` needs `authorize_as_current_contract`.** After it pulls `token_in` into its own custody, the caller's signature no longer covers the router's internal `transfer`. The `SubContractInvocation` entry must name the token contract, `"transfer"`, and exactly the args the router will use (`from = caller`, `to = pair`, `amount`); any mismatch and authorization still fails.
- **`soroswap-auth` takes custody but never sweeps.** Output goes straight to `caller`; any residue stays in the contract, and there is no withdraw function.
- **`defindex-zap` never holds tokens.** The swap sends the underlying asset to `caller`, then the vault `deposit` pulls from `caller` with `invest = false`. That round trip is why it needs no auth entry; routing tokens through the contract would require one.
- **No slippage protection and no deadline, on purpose.** Every router call passes `0` as the minimum out and `u64::MAX` as the deadline, and the vault deposit passes `0` as `amounts_min`. Demo code only; the inline comments say so.
- **Storage getters `.unwrap()`.** Safe only because `__constructor` sets instance storage at deploy time; a contract deployed without constructor args panics on first call.
- **The error enums are copy-pasted and mostly dead.** Each crate defines the same variants, but only `NegativeNotAllowed` (from `check_nonnegative_amount`) is ever returned. Don't read the others as real failure modes.
- **`contractimport!` paths resolve from the crate root, not from `src/`.** `"../wasms/..."` lands on `contracts/wasms/`. Moving the importing file without fixing the path breaks the build.
- **`contracts/wasms/soroswap_pair.optimized.wasm` is imported by nothing.** There is no pair client.
- **`contracts/wasms` is excluded from the workspace;** every other `contracts/*` directory is a member.
- **Crate and struct names differ in the zapper.** The struct is `DeFindexSimple` but the package is `defindex-zap`, so the artifact is `defindex_zap.wasm`, which is what the deploy script expects.
- **The OpenZeppelin `stellar-*` workspace dependencies in the root `Cargo.toml` are unused.** No crate depends on them; each crate declares only `soroban-sdk`.

## Contracts with other modules

- Constructor arguments (router, vault, underlying asset) come from `scripts/deploy/*.sh`; entrypoint args from the invoke scripts. Changing a signature breaks them (see `cli-scripts.md`).
- The router and vault clients are generated from the WASM blobs in `contracts/wasms/`. Replacing a blob (for example via the fetch script) changes the generated client.

## Testing

No tests: no `#[cfg(test)]` and no `tests/` directories, so `make test` passes trivially. Build with `make build` (`wasm32v1-none`, toolchain pinned in `rust-toolchain.toml`); output lands in `target/wasm32v1-none/release/`, where the deploy scripts read it.
