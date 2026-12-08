# Solana Constant-Product AMM

A Rust and Anchor implementation of a constant-product automated market maker. It supports atomic pool initialization, liquidity provision and withdrawal, bidirectional swaps, protocol fees, treasury collection, and LiteSVM integration tests.

This is a local development and security-hardening project. It has not been deployed to Devnet or Mainnet. The initialization redesign is a local exercise, rather than an upgrade to an operational deployment.

## Atomic initialization and the security rationale

The original design split `create_pool` and `add_initial_liquidity` across separate transactions. That left a committed state with initialized vaults but no reserves or LP-token supply. Tokens transferred directly to those vaults had no corresponding LP claim; a later initializer could receive an ownership claim over donated reserves.

`initialize_pool_with_liquidity` now creates the pool, vaults, LP mint and locked-LP account, transfers both initial deposits, and mints the initial LP supply in one instruction. Successful initialization establishes reserves and LP ownership together. Failure rolls back the transaction's state changes; network transaction fees are a separate concern.

The instruction enforces:

- Distinct token mints in canonical order.
- Pool and vault PDA seeds, token mints and token authorities.
- An unpaused protocol configuration and the expected treasury relationship.
- Empty initial vaults, nonzero deposits and sufficient provider balances.
- A minimum total LP supply, permanently locked minimum liquidity, and the provider's `min_lp_out` bound.
- The caller's execution `deadline`.

The vaults are dedicated token-account PDAs controlled by the pool. They are no longer the pool's associated token accounts. Account validation for swaps and later liquidity operations uses the vault addresses recorded in the pool, together with mint and authority checks.

The legacy `create_pool` and `add_initial_liquidity` entry points return `DeprecatedInstruction`. This prevents callers from continuing to use the old initialization route.

## Instructions

| Instruction | Purpose |
| --- | --- |
| `initialize_protocol` | Initialize protocol fees, treasury linkage and configuration. |
| `initialize_pool_with_liquidity` | Atomically create a funded pool and mint the initial LP supply, subject to deadline and minimum-output bounds. |
| `add_liquidity` | Deposit balanced liquidity and mint proportional LP shares. |
| `swap` | Exchange either token for the other, with minimum output, LP fees and treasury fees. |
| `remove_liquidity` | Burn LP shares and withdraw proportional reserves, with minimum outputs. |
| `create_pool`, `add_initial_liquidity` | Deprecated entry points that return an error. |
| `initialize_mint`, `mint_tokens` | Test utilities for deterministic local fixtures. |

Test-mint helpers are development utilities, not a production token-issuance interface.

## Pricing and ownership

The constant-product calculation is implemented directly in Rust with integer base units and checked, wider intermediate arithmetic. Swap output is based on the input after fees:

```text
effective_input = amount_in - total_swap_fee
amount_out = reserve_out * effective_input / (reserve_in + effective_input)
```

The treasury share is transferred to the protocol treasury; the LP share remains in the pool. Initial LP supply uses the integer square root of the deposit product. Later liquidity additions and withdrawals use proportional reserve and LP-supply calculations.

## Tests

The integration suite runs the compiled Solana program inside LiteSVM. Tests cover the core liquidity and swap flows, atomic initialization, canonical mint order, vault ownership, LP issuance, deadline rejection, minimum-LP-output rejection and rollback. Additional tests cover initialization of a vault PDA that was previously funded with lamports, and rejection of deprecated entry points.

Relevant regression tests:

- `programs/amm/tests/test_initialize_pool_with_liquidity.rs`
- `programs/amm/tests/test_create_pool.rs`
- `programs/amm/tests/test_add_initial_liquidity.rs`

For example, the minimum-LP-output failure case checks the expected error, unchanged provider token balances, and absence of the newly created pool, vaults, LP mint and locked-LP account. These assertions cover the tested paths; they are not a formal verification or security audit.

Build the program before running the tests because the LiteSVM fixtures embed `target/deploy/amm.so`:

```bash
anchor build
cargo test --locked
```

Use a compatible Rust, Solana SBF and Anchor toolchain. The local program address must match `declare_id!` and `Anchor.toml`; deployment key material is not committed.

## Scope and further work

The atomic initialization change is the current focus. Governance/admin controls, broader execution bounds, adversarial test coverage, and a deployment workflow remain areas for further work. In particular, this branch should not be described as an externally audited or production-operated AMM.

Originally built before the Turbin3 Q3 Builders cohort and used for the Week 3 AMM assignment, the project now also serves as an exercise in account validation, safe state transitions, and transaction-level rollback.
