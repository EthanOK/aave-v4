# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Aave V4 is a decentralized lending/borrowing protocol using a **hub-and-spoke architecture**. The Hub is the central liquidity pool (single source of truth for asset accounting). Spokes are deployed per-chain and handle user-facing operations (supply, borrow, repay, withdraw, liquidate). Position Managers sit on top of Spokes for delegated position management with EIP-712 signature support.

Version: 0.5.11, Solidity 0.8.28, EVM target: cancun.

## Build & Test Commands

```bash
# Build (includes contract size report)
make build              # forge build --sizes

# Run full test suite
make test               # forge test -vvv

# Run a single test by contract name
forge test --match-contract TestContractName -vvv

# Run a single test by test function name
forge test --match-test testFunctionName -vvv

# Gas benchmarks (requires FOUNDRY_PROFILE=gas)
make gas-report         # FOUNDRY_PROFILE=gas forge test --mp 'tests/gas/**'

# Coverage
make coverage           # Full lcov pipeline

# Lint & format
npx prettier --write '**/*.sol'   # Format Solidity
npm run lint                      # Check formatting
npm run lint:fix                  # Auto-fix formatting
```

## Foundry Profiles

- **default**: 1,000 fuzz runs, seed `0x640`
- **pr**: 5,000 fuzz runs (used in CI for PRs)
- **ci**: 10,000 fuzz runs (used in CI for merges to main)
- **gas**: Isolated gas testing with snapshot checking
- **coverage**: Disables `via_ir`, 50 fuzz runs

Hub and Spoke contracts have separate compilation profiles with `via_ir = true` and different optimizer runs (Hub: 22,300; Spoke: 750). Tests compile with `via_ir = false`.

## Architecture

### Hub (`src/hub/`)

Central liquidity pool. Key files: `Hub.sol` (core logic), `HubStorage.sol` (storage layout), `HubConfigurator.sol` (admin config), `AssetInterestRateStrategy.sol` (kinked rate curves). Libraries in `Hub/libraries/`: `AssetLogic.sol`, `Premium.sol`, `SharesMath.sol`.

### Spoke (`src/spoke/`)

User-facing per-chain contracts. Key files: `Spoke.sol` (supply/borrow/repay/withdraw/liquidate), `TokenizationSpoke.sol` (ERC-4626 vault wrapper), `TreasurySpoke.sol` (fee receiver), `AaveOracle.sol` (oracle aggregation), `SpokeConfigurator.sol` (admin config). Libraries in `Spoke/libraries/`: `LiquidationLogic.sol`, `UserPositionUtils.sol`, `SpokeUtils.sol`.

### Position Manager (`src/position-manager/`)

Delegated position management. `PositionManagerBase.sol` is the base. Concrete managers: `GiverPositionManager.sol` (supply/collateral), `TakerPositionManager.sol` (borrow), `ConfigPositionManager.sol` (configuration). Gateways: `SignatureGateway.sol` (EIP-712 meta-tx), `NativeTokenGateway.sol` (ETH wrapping).

### Shared Libraries (`src/libraries/`, `src/utils/`, `src/access/`)

- Math: `WadRayMath.sol` (27/45 decimal fixed-point), `PercentageMath.sol` (basis points)
- Utilities: `Multicall.sol`, `Rescuable.sol`, `NoncesKeyed.sol`, `ExtSload.sol`, `IntentConsumer.sol`
- Access: `AccessManagerEnumerable.sol` (extends OpenZeppelin AccessManager)

### Key Accounting Concepts

- Hub enforces 4 invariants: borrowed shares == sum of Spoke debt shares; added assets >= sum of Spoke added assets; added shares == sum of Spoke added shares; supply share price and drawn index never decrease
- Risk Premiums: each asset has a Collateral Risk factor (0-100000 BPS) that adjusts borrowing costs based on collateral quality
- Two share types per asset: supply shares (aToken) and drawn shares (variable debt)

## Testing

Tests are in `tests/`, all Solidity (Foundry). The base test class is `tests/setup/Base.t.sol` which sets up a complete environment: 1 Hub, 3 Spokes, 1 TreasurySpoke, 6 test tokens (various decimals), named actors (alice, bob, carol, derl), and full role-based access control.

Test organization in `tests/contracts/` mirrors `src/`: `hub/`, `spoke/`, `position-manager/`, `tokenization-spoke/`, `treasury-spoke/`, `libraries/`, `access/`, `utils/`.

## Dependencies

Third-party contracts (OpenZeppelin, Solady, WETH9) are **vendored** into `src/dependencies/` rather than managed through package managers, to mitigate supply chain attacks. Do not add new npm/forge dependencies for Solidity contracts -- vendor them instead.

Foundry submodule dependencies (`forge-std`, `erc4626-tests`) are in `lib/`.

## Code Style

- Prettier with `prettier-plugin-solidity`: 100 char width, 2-space indent, single quotes, no bracket spacing
- Solhint extends `solhint:recommended`
- Pre-commit hook runs `npx lint-staged` on staged `.sol`, `.md`, `.py`, `.ts` files
- 2-space indentation, LF line endings, UTF-8

## Important Notes

- `src/dependencies/` is excluded from linting and Foundry's built-in linter
- Gas snapshot files in `snapshots/` are auto-generated and tracked in git
- `tests/misc/` contains non-Forge tests (Python math verification, Z3 symbolic proofs)
- The `docs/overview.md` file is a detailed 37KB architecture document worth reading for deep context

## Review Notes (`review/`)

Code-reading summaries and protocol review (Chinese/English mix):

- `review/hub-summary.md` — Hub accounting, spoke caps, premium, sweep/reclaim
- `review/spoke-summary.md` — Spoke reserves, HF, riskPremium, user flows, **user→Spoke→Hub call diagrams**
- `review/hub-fee-receiver-treasury-spoke.md` — feeReceiver ↔ TreasurySpoke binding
- `review/protocol-review-main.md` — `main` branch protocol review (findings + checklist)
