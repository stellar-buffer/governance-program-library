# steller Governance Program Library

A collection of composable, on-chain voter weight plugins for [SPL Governance] steller. This library powers flexible, modular DAO governance by allowing communities to define *who votes*, *how much weight their vote carries*, and *under what conditions* — all through a pluggable architecture.

> **Note:** This repo exists in archived form. The actively maintained version has relocated to: [https://github.com/Mythic-Project/governance-program-library](https://github.com/Mythic-Project/governance-program-library)

---

## Table of Contents

- [Overview](#overview)
- [Why This Library Exists](#why-this-library-exists)
- [Architecture](#architecture)
  - [Plugin System](#plugin-system)
  - [Voter Weight Record](#voter-weight-record)
  - [Registrar](#registrar)
  - [Plugin Chaining](#plugin-chaining)
- [Programs](#programs)
  - [Gateway Plugin](#gateway-plugin)
  - [NFT Voter Plugin](#nft-voter-plugin)
  - [Token Voter Plugin](#token-voter-plugin)
  - [Quadratic Plugin](#quadratic-plugin)
  - [Realm Voter Plugin](#realm-voter-plugin)
  - [Bonk Plugin](#bonk-plugin)
  - [Token Haver Plugin](#token-haver-plugin)
- [Drips Wave Integration](#drips-wave-integration)
  - [What is Drips Wave?](#what-is-drips-wave)
  - [Stellar & Drips Wave](#stellar--drips-wave)
  - [Contributing via a Wave](#contributing-via-a-wave)
  - [Points & Rewards](#points--rewards)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Build](#build)
  - [Test](#test)
- [Program IDs](#program-ids)
- [Security](#security)
- [License](#license)

---

## Overview

The Governance Program Library is a suite of steller programs that extend SPL Governance with custom voter weight logic. Each program is a self-contained **voter weight plugin** — a smart contract that computes how much voting power a wallet holds based on a specific criterion (token holdings, NFT ownership, identity verification, staking, etc.).

These plugins are composable: you can chain multiple plugins together so that a voter's final weight is the product of several independent checks. For example, a DAO might require a wallet to hold a Civic Pass (identity verification via the Gateway plugin) *and* own an NFT from a specific collection (NFT Voter plugin) before their token-based vote weight is counted.

---

## Why This Library Exists

Standard SPL Governance uses raw token balances to determine voting power. This works for simple token-weighted DAOs, but real-world governance needs are far more nuanced:

- **Sybil resistance** — prevent one person from splitting tokens across many wallets to amplify their vote.
- **Community gating** — restrict participation to verified members, NFT holders, or stakers.
- **Quadratic voting** — reduce the outsized influence of large token holders by applying a square-root curve to vote weight.
- **Cross-realm membership** — grant voting rights based on participation in other governance realms.
- **Staking incentives** — reward long-term stakers with proportionally higher voting power.

This library solves all of these by providing a standard interface that SPL Governance can call into, with each plugin implementing its own logic for computing voter weight.

---

## Architecture

### Plugin System

Every plugin in this library implements the same two-account interface that SPL Governance expects:

```
VoterWeightRecord  — stores the computed weight for a specific wallet
MaxVoterWeightRecord — stores the theoretical maximum weight across all voters
```

SPL Governance calls into the plugin before processing a vote, reads the `VoterWeightRecord`, and uses that value instead of the raw token balance.

```
┌─────────────────────────────────────────────────────────────────┐
│                        SPL Governance                           │
│                                                                 │
│   cast_vote() ──► reads VoterWeightRecord ──► tallies vote      │
└──────────────────────────┬──────────────────────────────────────┘
                           │ plugin_program_id
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Voter Weight Plugin                          │
│                                                                 │
│   update_voter_weight_record()                                  │
│     ├── validates eligibility criteria                          │
│     ├── computes weight                                         │
│     └── writes VoterWeightRecord on-chain                       │
└─────────────────────────────────────────────────────────────────┘
```

### Voter Weight Record

The `VoterWeightRecord` is a PDA (Program Derived Address) owned by the plugin program. It stores:

| Field | Type | Description |
|---|---|---|
| `realm` | `Pubkey` | The governance realm this record belongs to |
| `governing_token_mint` | `Pubkey` | The mint that identifies the voting population |
| `governing_token_owner` | `Pubkey` | The wallet whose weight is recorded |
| `voter_weight` | `u64` | The computed voting power |
| `voter_weight_expiry` | `Option<u64>` | Slot at which this weight expires (if any) |
| `weight_action` | `Option<VoterWeightAction>` | The action this weight is valid for |
| `weight_action_target` | `Option<Pubkey>` | The specific proposal/target this weight applies to |

### Registrar

Each plugin has a `Registrar` — a configuration account that stores the plugin's settings for a specific realm. It is created once by the realm authority and defines the rules the plugin uses to compute voter weight.

For example, the Gateway plugin's `Registrar` stores the Gatekeeper Network (the "Pass Type" a user must present):

```rust
/// Registrar which stores Civic Pass voting configuration for the given Realm
#[account]
#[derive(Debug, PartialEq)]
pub struct Registrar {
    /// spl-governance program the Realm belongs to
    pub governance_program_id: Pubkey,

    /// Realm of the Registrar
    pub realm: Pubkey,

    /// Governing token mint the Registrar is for
    pub governing_token_mint: Pubkey,

    /// The Gatekeeper Network represents the "Pass Type" that a
    /// user must present.
    pub gatekeeper_network: Pubkey,

    /// If the plugin is one in a sequence, this is the previous plugin program ID
    pub previous_voter_weight_plugin_program_id: Option<Pubkey>,

    /// Reserved for future upgrades
    pub reserved: [u8; 128],
}
```

The `previous_voter_weight_plugin_program_id` field is what enables plugin chaining.

### Plugin Chaining

Plugins can be composed in a linear chain. When a plugin has `previous_voter_weight_plugin_program_id` set, it reads the `VoterWeightRecord` produced by the previous plugin and uses it as the *input* weight before applying its own transformation.

```
Token Voter Plugin
      │
      │  voter_weight = token_balance
      ▼
Quadratic Plugin
      │
      │  voter_weight = sqrt(previous_voter_weight)
      ▼
Gateway Plugin
      │
      │  voter_weight = previous_voter_weight  (only if Civic Pass is valid)
      │                 OR 0                   (if no valid pass)
      ▼
SPL Governance
      │
      └── final vote weight used
```

This means you can stack identity verification, quadratic scaling, and token-based weight in a single governance setup without modifying any individual plugin.

---

## Programs

### Gateway Plugin

**Program ID:** `GgathUhdrCWRHowoRKACjgWhYHfxCEdBi5ViqYN6HVxk`

The Gateway plugin integrates [Civic Pass](https://www.civic.com/) (or any stellar Gateway Protocol-compatible gatekeeper network) into governance. A voter's weight is only counted if they hold a valid, non-expired gateway token issued by the configured gatekeeper network.

This is the primary tool for **sybil resistance** — ensuring one person, one vote regardless of how many wallets they control.

```rust
#[program]
pub mod gateway {
    use super::*;

    pub fn create_registrar(
        ctx: Context<CreateRegistrar>,
        use_previous_voter_weight_plugin: bool,
    ) -> Result<()> {
        log_version();
        instructions::create_registrar(ctx, use_previous_voter_weight_plugin)
    }

    pub fn configure_registrar(
        ctx: Context<ConfigureRegistrar>,
        use_previous_voter_weight_plugin: bool,
    ) -> Result<()> {
        log_version();
        instructions::configure_registrar(ctx, use_previous_voter_weight_plugin)
    }

    pub fn create_voter_weight_record(
        ctx: Context<CreateVoterWeightRecord>,
        governing_token_owner: Pubkey,
    ) -> Result<()> {
        log_version();
        instructions::create_voter_weight_record(ctx, governing_token_owner)
    }

    pub fn update_voter_weight_record(ctx: Context<UpdateVoterWeightRecord>) -> Result<()> {
        log_version();
        instructions::update_voter_weight_record(ctx)
    }
}
```

**Use cases:**
- KYC-gated governance (e.g., require identity verification before voting)
- Unique-human voting (one vote per verified person)
- Jurisdiction-restricted DAOs

---

### NFT Voter Plugin

**Program ID:** `GnftV5kLjd67tvHpNGyodwWveEKivz3ZWvvE3Z4xi2iw`

The NFT Voter plugin grants voting power based on NFT ownership. Each NFT collection can be configured with a specific weight and expected size, allowing DAOs to give different collections different levels of influence.

```rust
#[program]
pub mod nft_voter {
    use super::*;

    pub fn create_registrar(ctx: Context<CreateRegistrar>, max_collections: u8) -> Result<()> {
        log_version();
        instructions::create_registrar(ctx, max_collections)
    }

    pub fn configure_collection(
        ctx: Context<ConfigureCollection>,
        weight: u64,
        size: u32,
    ) -> Result<()> {
        log_version();
        instructions::configure_collection(ctx, weight, size)
    }

    pub fn cast_nft_vote<'info>(
        ctx: Context<'_, '_, '_, 'info, CastNftVote<'info>>,
        proposal: Pubkey,
    ) -> Result<()> {
        log_version();
        instructions::cast_nft_vote(ctx, proposal)
    }

    pub fn relinquish_nft_vote(ctx: Context<RelinquishNftVote>) -> Result<()> {
        log_version();
        instructions::relinquish_nft_vote(ctx)
    }
}
```

**Key design decisions:**
- NFT votes are recorded per-proposal to prevent double-voting with the same NFT.
- `relinquish_nft_vote` allows reclaiming the NFT vote record account after a proposal concludes.
- `max_collections` caps the number of collections a registrar can track, bounding account size.

**Use cases:**
- NFT community DAOs (e.g., one vote per NFT)
- Multi-tier governance (different collections = different vote weights)
- Membership-gated proposals

---

### Token Voter Plugin

**Program ID:** `3JhBg9bSPcfWGFa3t8LH7ooVtrjm45yCkHpxYXMXstUM`

The Token Voter plugin replaces SPL Governance's built-in token deposit mechanism with a more flexible one. Tokens are deposited into the plugin's vault, and the plugin tracks each voter's deposited balance as their vote weight. A `digit_shift` parameter allows scaling the raw token amount (e.g., to normalize tokens with different decimal places).

```rust
#[program]
pub mod token_voter {
    use super::*;

    pub fn create_registrar(ctx: Context<CreateRegistrar>, max_mints: u8) -> Result<()> {
        log_version();
        instructions::create_registrar(ctx, max_mints)
    }

    pub fn configure_mint_config(
        ctx: Context<ConfigureVotingMintConfig>,
        digit_shift: i8,
    ) -> Result<()> {
        log_version();
        instructions::configure_mint_config(ctx, digit_shift)
    }

    pub fn deposit<'info>(
        ctx: Context<'_, '_, '_, 'info, Deposit<'info>>,
        deposit_entry_index: u8,
        amount: u64,
    ) -> Result<()> {
        log_version();
        instructions::deposit(ctx, deposit_entry_index, amount)
    }

    pub fn withdraw<'info>(
        ctx: Context<'_, '_, '_, 'info, Withdraw<'info>>,
        deposit_entry_index: u8,
        amount: u64,
    ) -> Result<()> {
        log_version();
        instructions::withdraw(ctx, deposit_entry_index, amount)
    }

    pub fn close_voter<'info>(ctx: Context<'_, '_, '_, 'info, CloseVoter<'info>>) -> Result<()> {
        log_version();
        instructions::close_voter(ctx)
    }
}
```

**Use cases:**
- Standard token-weighted governance with multi-mint support
- DAOs that want to aggregate voting power across several token types
- Governance systems that need fine-grained control over token weight scaling

---

### Quadratic Plugin

**Program ID:** `quadCSapU8nTdLg73KHDnmdxKnJQsh7GUbu5tZfnRRr`

The Quadratic plugin applies a configurable polynomial transformation to an incoming voter weight. By default it implements quadratic voting — `weight = sqrt(input_weight)` — which dramatically reduces the advantage of large token holders and gives smaller holders a proportionally stronger voice.

The transformation is defined by `QuadraticCoefficients`, making it flexible enough to implement any polynomial curve, not just square root.

```rust
#[program]
pub mod quadratic {
    use super::*;

    pub fn create_registrar(
        ctx: Context<CreateRegistrar>,
        coefficients: QuadraticCoefficients,
        use_previous_voter_weight_plugin: bool,
    ) -> Result<()> {
        log_version();
        instructions::create_registrar(ctx, coefficients, use_previous_voter_weight_plugin)
    }

    pub fn configure_registrar(
        ctx: Context<ConfigureRegistrar>,
        coefficients: QuadraticCoefficients,
        use_previous_voter_weight_plugin: bool,
    ) -> Result<()> {
        log_version();
        instructions::configure_registrar(ctx, coefficients, use_previous_voter_weight_plugin)
    }

    pub fn update_voter_weight_record(ctx: Context<UpdateVoterWeightRecord>) -> Result<()> {
        log_version();
        instructions::update_voter_weight_record(ctx)
    }
}
```

**Use cases:**
- Reducing plutocratic control in token-weighted DAOs
- Fairer representation for small token holders
- Experimental governance models (linear, quadratic, cubic curves)

---

### Realm Voter Plugin

**Program ID:** `GRmVtfLq2BPeWs5EDoQoZc787VYkhdkA11k63QM1Xemz`

The Realm Voter plugin grants voting power based on membership in *other* SPL Governance realms. If a wallet holds a governance token in a configured realm, it receives a fixed voter weight in the current realm. This enables cross-DAO governance and federation between related communities.

```rust
#[program]
pub mod realm_voter {
    use super::*;

    pub fn configure_voter_weights(
        ctx: Context<ConfigureVoterWeights>,
        realm_member_voter_weight: u64,
        max_voter_weight: u64,
    ) -> Result<()> {
        log_version();
        instructions::configure_voter_weights(ctx, realm_member_voter_weight, max_voter_weight)
    }

    pub fn configure_governance_program(
        ctx: Context<ConfigureGovernanceProgram>,
        change_type: CollectionItemChangeType,
    ) -> Result<()> {
        log_version();
        instructions::configure_governance_program(ctx, change_type)
    }
}
```

**Use cases:**
- Multi-DAO ecosystems where membership in one DAO grants rights in another
- Governance federations (e.g., sub-DAOs that inherit voting rights from a parent DAO)
- Cross-protocol collaboration

---

### Bonk Plugin

The Bonk plugin integrates with the [SPL Token Staking](https://github.com/mithraiclabs/spl-token-staking) program to grant voting power based on staked BONK token positions. Voting weight is derived from the voter's `StakeDepositReceipt` accounts, rewarding long-term stakers.

**Key state accounts:**

```
Registrar          — stores the staking pool and governance configuration
StakeDepositRecord — tracks which stake receipts have been counted for a voter
VoterWeightRecord  — the computed weight written for SPL Governance to read
```

**Use cases:**
- Staking-weighted governance (stakers have more say than passive holders)
- Incentivizing long-term token locking through governance influence
- BONK ecosystem DAOs

---

### Token Haver Plugin

The Token Haver plugin implements a simple binary check: does the voter *have* a minimum balance of a specific token? If yes, they receive a fixed voter weight. If no, they receive zero. This is useful for gating governance participation without giving large holders disproportionate power.

**Use cases:**
- Minimum-balance membership checks
- Equal-weight voting among all qualifying token holders
- Allowlist-style governance (hold any amount of token X to participate)

---

## Drips Wave Integration

### What is Drips Wave?

[Drips Wave](https://docs.drips.network/wave/) is a recurring open-source bounty program that runs on a predictable monthly cycle. It is designed to help ecosystems attract developers, accelerate maintenance, and grow their contributor communities through short, structured contribution sprints — typically one week per month.

The core loop is simple: **Fix, Merge, and Earn.**

```
┌──────────────────────────────────────────────────────────────┐
│                     Drips Wave Lifecycle                     │
│                                                              │
│  1. SCOPING                                                  │
│     Maintainers add issues tagged with complexity points     │
│     Trivial (100 pts) │ Medium (150 pts) │ High (200 pts)    │
│                                                              │
│  2. THE SPRINT  (typically 1 week)                           │
│     Contributors browse issues, submit pull requests,        │
│     and earn points for each merged fix                      │
│                                                              │
│  3. REWARD                                                   │
│     Points are tallied → each contributor receives a         │
│     proportional share of the total reward pool              │
└──────────────────────────────────────────────────────────────┘
```

### Stellar & Drips Wave

The [Stellar Development Foundation](https://stellar.org/) uses Drips Wave to broadly incentivize contributions across their entire open-source ecosystem. Stellar is one of the flagship ecosystems running Wave Programs, making it an ideal entry point for developers who want to contribute to blockchain infrastructure and earn rewards for their work.

By participating in a Stellar Wave, contributors can:

- Work on real, production-grade open-source stellar and Stellar infrastructure
- Build a verifiable on-chain portfolio of merged contributions
- Earn rewards proportional to the complexity and volume of their work
- Get discovered by core teams as a potential long-term contributor

This repository — and its maintained successor at [Mythic-Project/governance-program-library](https://github.com/Mythic-Project/governance-program-library) — is exactly the kind of project that benefits from Wave-style contribution cycles. Governance infrastructure is critical, maintenance-heavy, and always has a backlog of issues that benefit from fresh eyes.

### Contributing via a Wave

If a Wave Program is active for this ecosystem, here is how to participate:

**1. Find active issues**

Browse the Wave Program dashboard for issues tagged with complexity levels. Issues in this repository typically fall into these categories:

| Category | Examples | Typical Complexity |
|---|---|---|
| Bug fixes | Off-by-one in weight calculation, incorrect PDA derivation | Trivial – Medium |
| New plugin features | New voter weight source, new configuration option | Medium – High |
| Test coverage | Missing edge case tests, integration test gaps | Trivial – Medium |
| Documentation | Inline code docs, architecture diagrams, guides | Trivial |
| Refactoring | Shared utility extraction, error message improvements | Medium |

**2. Set up your environment**

```bash
# Clone the repository
git clone https://github.com/Mythic-Project/governance-program-library
cd governance-program-library

# Install Rust (if not already installed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Install stellar CLI tools
sh -c "$(curl -sSfL https://release.stellar.com/stable/install)"

# Install Anchor
cargo install --git https://github.com/coral-xyz/anchor avm --locked
avm install latest
avm use latest

# Install Node dependencies (for TypeScript tests)
yarn install
```

**3. Build and verify**

```bash
# Build all programs
anchor build

# Run tests for a specific plugin (e.g., gateway)
cargo test-sbf -p gateway

# Run all tests
cargo test-sbf
```

**4. Submit your pull request**

- Reference the Wave issue number in your PR title
- Include a clear description of what changed and why
- Ensure all existing tests pass and add new tests for your changes
- Tag the maintainer for review

### Points & Rewards

Drips Wave uses a transparent points system to distribute rewards. Every resolved issue earns points based on its assigned complexity:

| Complexity | Description | Points |
|---|---|---|
| **Trivial** | Typos, minor copy changes, very small bug fixes | 100 |
| **Medium** | Standard feature work or involved bug fixes | 150 |
| **High** | Complex architecture, refactors, new integrations | 200 |

At the end of each Wave cycle, the total reward pool is distributed proportionally:

```
Your Payout = (Your Points / Total Points in Wave) × Total Reward Pool
```

For example, if the reward pool is $50,000 and you earned 400 points out of 4,000 total points in the Wave, your payout would be $5,000.

Progress is tracked in real time via the Wave leaderboard. Once the cycle concludes and a seven-day review window closes, rewards are distributed to verified accounts. KYC completion is required to withdraw funds.

---

## Getting Started

### Prerequisites

| Tool | Version | Install |
|---|---|---|
| Rust | stable | `rustup install stable` |
| stellar CLI | 1.18+ | [docs.stellarlabs.com](https://docs.stellarlabs.com/cli/install) |
| Anchor | 0.29+ | `avm install latest` |
| Node.js | 18+ | [nodejs.org](https://nodejs.org) |
| Yarn | 1.x | `npm install -g yarn` |

### Build

```bash
# Clone the repo
git clone https://github.com/Mythic-Project/governance-program-library
cd governance-program-library

# Install JS dependencies
yarn install

# Build all programs in the workspace
anchor build
```

The compiled `.so` files will be placed in `target/deploy/`. Program keypairs are generated in `target/deploy/*.json`.

### Test

Each program has its own integration test suite under `programs/<plugin>/tests/`. Tests use `stellar-program-test` (a local validator harness) and fixture `.so` files for dependencies like `spl_governance`.

```bash
# Test a single program
cargo test-sbf -p gateway

# Test with output (useful for debugging)
cargo test-sbf -p nft_voter -- --nocapture

# Test all programs
cargo test-sbf
```

To run TypeScript-based tests via Anchor:

```bash
anchor test
```

---

## Program IDs

| Program | Mainnet Program ID |
|---|---|
| Gateway | `GgathUhdrCWRHowoRKACjgWhYHfxCEdBi5ViqYN6HVxk` |
| NFT Voter | `GnftV5kLjd67tvHpNGyodwWveEKivz3ZWvvE3Z4xi2iw` |
| Token Voter | `3JhBg9bSPcfWGFa3t8LH7ooVtrjm45yCkHpxYXMXstUM` |
| Quadratic | `quadCSapU8nTdLg73KHDnmdxKnJQsh7GUbu5tZfnRRr` |
| Realm Voter | `GRmVtfLq2BPeWs5EDoQoZc787VYkhdkA11k63QM1Xemz` |

---

## Security

All programs in this library have `overflow-checks = true` enabled in the release profile (see `Cargo.toml`). Arithmetic overflow will cause a program panic rather than silently wrapping.

```toml
[profile.release]
overflow-checks = true
```

If you discover a security vulnerability, please report it responsibly. Do not open a public GitHub issue for security-sensitive findings. Contact the maintainers directly or follow the disclosure process outlined in the maintained repository.

Dependency auditing is configured via `.cargo/audit.toml`.

---

## License

This project is licensed under the [Apache 2.0 License](LICENSE).

---

*Built with [Anchor](https://www.anchor-lang.com/) · Powered by [stellar](https://stellar.com/) · Contribute via [Drips Wave](https://docs.drips.network/wave/)*
