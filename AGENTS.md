# AGENTS.md

## Project
HispanaSol Reputation & Rewards on Solana using Anchor.

## Goal
Build an on-chain member reputation system with:
- initialize_config
- create_member
- update_points
- deactivate_member

## Architecture
- programs/hispanasol-reputation -> Solana program
- tests -> Anchor tests
- app -> frontend

## Rules
- Do not introduce token minting
- Keep MVP small
- Prefer clear, modular Rust code
- Use PDA for config and member
- Add/update tests with each instruction

## Commands
- anchor build
- anchor test