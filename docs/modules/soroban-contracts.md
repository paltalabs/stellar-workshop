# Soroban Contracts Module

> **Living document.** Read this before modifying the module. Update it in the same change whenever the module's behavior, endpoints, files, or dependencies change.

**Source:** `contracts/` · **Last verified:** 2026-09-06

## Purpose

Three teaching Soroban contracts, ordered as a difficulty ramp about Soroban's authorization model:

1. `soroswap-simple` - contract as passthrough. The user's own signature authorizes the router, so no extra auth work is needed.
2. `soroswap-auth` - contract takes custody first, which **breaks** that auth chain and forces an explicit `authorize_as_current_contract` entry.
3. `defindex-zap` - composes a Soroswap swap and a DeFindex vault deposit into one call, back in the no-extra-auth pattern.

The contrast between (1) and (2) is the point of the module; the long module-level doc comments in each `lib.rs` are the workshop narrative.

## Structure

Each crate has the same four files. All three are workspace members via `Cargo.toml:2` (`members = ["contracts/*"]`).

| File (per crate) | Purpose |
|---|---|
| `src/lib.rs` | Contract struct, `__constructor`, and the single public entrypoint. |
| `src/storage.rs` | Instance-storage getters/setters plus `extend_instance_ttl`. |
| `src/soroswap_router.rs` | `contractimport!` of the router WASM, aliased as `SoroswapRouterClient`. |
| `src/error.rs` | `#[contracterror]` enum. |

Extra: `contracts/defindex-zap/src/defindex_vault.rs` imports the vault WASM. `contracts/wasms/` holds the imported WASM blobs and is excluded from the workspace (`Cargo.toml:3`).

## Public surface

| Crate | Contract struct | Entrypoints |
|---|---|---|
| `soroswap-simple` | `SoroswapSimple` (`contracts/soroswap-simple/src/lib.rs:43`) | `__constructor(e, router_address)` (`:50`) · `swap(e, caller, token_in, token_out, amount) -> Result<i128, SoroswapError>` (`:69`) |
| `soroswap-auth` | `SoroswapAuth` (`contracts/soroswap-auth/src/lib.rs:53`) | `__constructor(e, router_address)` (`:60`) · `swap(e, caller, token_in, token_out, amount) -> Result<i128, SoroswapError>` (`:96`) |
| `defindex-zap` | `DeFindexSimple` (`contracts/defindex-zap/src/lib.rs:55`) | `__constructor(e, vault_address, router_address, underlying_asset)` (`:65`) · `deposit(e, caller, token_in, amount) -> Result<i128, DeFindexError>` (`:98`) |

## Key methods

- **`SoroswapSimple::swap`** (`contracts/soroswap-simple/src/lib.rs:69`) - `caller.require_auth()`, build a two-hop path, call `swap_exact_tokens_for_tokens` with `to = caller` (`:87-93`). The contract never touches tokens, so the caller's signature already covers the router's internal `transfer`.
- **`SoroswapAuth::swap`** (`contracts/soroswap-auth/src/lib.rs:96`) - the interesting one. It first pulls tokens in with `token_client.transfer(&caller, e.current_contract_address(), &amount)` (`:105`), looks up the pair with `router_pair_for` (`:112`), then builds an `InvokerContractAuthEntry::Contract(SubContractInvocation { ... })` naming the exact contract, `fn_name = "transfer"`, and exact args, and passes it to `e.authorize_as_current_contract` (`:136-146`). Without that entry the router's internal transfer fails: the caller authorized *this* contract, not the router. The args in the entry must match the router's actual call exactly (`from = caller`, `to = pair`, `amount`), or authorization still fails.
- **`DeFindexSimple::deposit`** (`contracts/defindex-zap/src/lib.rs:98`) - swap `token_in` to the stored `underlying_asset` with `to = caller` (`:118-124`), then call the vault's `deposit(amounts, amounts_min, caller, invest=false)` (`:134-139`). Tokens round-trip through the user's account, never the contract, which is why no auth entry is needed.
- **`check_nonnegative_amount(amount)`** - same body in all three crates, differing only in error type (`contracts/soroswap-simple/src/lib.rs:34` and `contracts/soroswap-auth/src/lib.rs:44` return `SoroswapError`; `contracts/defindex-zap/src/lib.rs:46` returns `DeFindexError`). The only error path any contract actually takes.

## Dependencies

- `soroban-sdk` `23.0.2` (`Cargo.toml:14-15`), declared per crate at `contracts/<crate>/Cargo.toml:10`.
- Soroswap Router WASM, imported by all three crates (`contracts/soroswap-simple/src/soroswap_router.rs:1` and the same line in the other two).
- DeFindex vault WASM, imported only by the zapper (`contracts/defindex-zap/src/defindex_vault.rs:1`); refreshed by `scripts/fetch/fetch_defindex_vault_wasm.sh`.
- Constructor arguments (router / vault / underlying asset addresses) come from the deploy scripts, not from code. See `docs/modules/cli-scripts.md`.

## Gotchas & invariants

- **No slippage protection and no deadline anywhere.** Every router call passes `&0` as `amount_out_min` and `&u64::MAX` as the deadline (`contracts/soroswap-simple/src/lib.rs:89,92`; `contracts/soroswap-auth/src/lib.rs:153,156`; `contracts/defindex-zap/src/lib.rs:120,123`). The vault deposit passes `&vec![&e, 0]` as `amounts_min` (`contracts/defindex-zap/src/lib.rs:136`). Demo code only; the inline comments say so.
- **`contractimport!` paths are crate-root relative.** `file = "../wasms/soroswap_router.optimized.wasm"` sits in `src/soroswap_router.rs` but resolves from `contracts/<crate>/`, landing on `contracts/wasms/`. Moving the file inside `src/` without changing the path breaks the build.
- **`contracts/wasms/soroswap_pair.optimized.wasm` is imported by nothing** (no `contractimport!` references it). It is a leftover asset; do not assume the pair client exists.
- **The crate name and the contract struct name disagree in `defindex-zap`.** The struct is `DeFindexSimple` (`contracts/defindex-zap/src/lib.rs:55`) while the package is `defindex-zap` (`contracts/defindex-zap/Cargo.toml:2`), so the build output is `defindex_zap.wasm` - which is what the deploy script expects.
- **The error enums are copy-pasted and almost entirely unused.** All three define the same seven variants (e.g. `contracts/soroswap-simple/src/error.rs:6-21`), but only `NegativeNotAllowed` is ever returned. `InsufficientProfit`, `SwapFailed`, `RepaymentFailed`, `Unauthorized` are dead. Do not read them as documentation of real failure modes.
- **Storage getters `.unwrap()`** (e.g. `contracts/soroswap-simple/src/storage.rs:30-34`). Safe only because `__constructor` runs at deploy time; a contract deployed without constructor args would panic on first call.
- **`soroswap-auth` takes custody but never sweeps.** It transfers `amount` in at `contracts/soroswap-auth/src/lib.rs:105`, and the router sends the output straight back to `caller` (`:155`). Any residue is stuck in the contract; there is no withdraw function.
- **The OpenZeppelin `stellar-*` workspace dependencies (`Cargo.toml:17-47`) are unused.** No crate lists them and no source file references them. The README's claim that the contracts use OpenZeppelin patterns is not true of the current code.

## Testing

No tests exist: there is no `#[cfg(test)]` block anywhere under `contracts/`, and no `tests/` directories. `make test` (`Makefile:6-7`) runs `cargo test` and passes trivially.

Build: `make build` → `cargo build --target wasm32v1-none --release` (`Makefile:9-10`). Toolchain is pinned to Rust `1.89.0` with the `wasm32v1-none` target (`rust-toolchain.toml:2-3`). Output lands in `target/wasm32v1-none/release/`, which is what the deploy scripts read.
