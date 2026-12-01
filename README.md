# Heist Protocol — Official On-Chain Verification Hub

Official program registry, public Anchor IDLs, and solvency specifications for **Heist Protocol** on Solana.

- **Web Application:** [https://heist-protocol.com](https://heist-protocol.com)
- **Official X:** [https://x.com/heist_protocol](https://x.com/heist_protocol)
- **Security Manifest:** [https://heist-protocol.com/.well-known/security.txt](https://heist-protocol.com/.well-known/security.txt)

> **⚠️ ANTI-PHISHING NOTICE — NO TELEGRAM:**
> Heist Protocol **does not** operate a Telegram group, Telegram bot, or DM support channel. Any Telegram channel claiming affiliation with `heist` or `$HEIST` is counterfeit.

---

## Verified Solana Program IDs

| Program | Program ID | Role |
| :--- | :--- | :--- |
| **Heist Launchpad** | `21UoXxy9R5im8jZUuC1qjWrnV6pt7TmYBmggBA2Mq7bu` | Flat-price USDC Solo Curves, 12-Slot Meme Royale Arena, `2W` Escrow Vaults, and VRP AMM pools |
| **Launchpad Transfer Hook** | `2H2kLBCHk6PxykQtFwULod2HneaB1Pa6jsC58NT9XkX6` | Token-2022 transfer hook enforcing non-Sybil `2W` Vault share accounting prior to unlock |
| **`$HEIST` Genesis VRP** | `F6qh1aZXfuZ4euvAY3BN3uPxUurGKLwFMABHQ4ez8xg1` | `$HEIST` Genesis curve, `2W` Escrow Vault, reserve timelocks, and VRP AMM pool |
| **Genesis Transfer Hook** | `GBXuBgkX7G8YveZrbzgqGtBFG8UtZ7TsYJbdgyPfFEpp` | Token-2022 transfer hook protecting `$HEIST` Genesis Vault share integrity prior to unlock |

- **Protocol Fee Treasury:** `DBJyX9su2YkipXRcFYWrp1N3vre6piUm56byyVMR34G4`
- **Quote Asset:** Native Circle `USDC` (`6` decimals)

---

## Repository Contents

- [`/idl`](./idl) — Public Anchor IDL schemas allowing wallets (Phantom, Backpack, Solflare) and explorers to decode every instruction and account layout in human-readable form.
- [`/docs/solvency-math.md`](./docs/solvency-math.md) — Public verification of `100%` real-USDC Vault custody, Virtual Reserve Parity (`VRP`) AMM floor solvency, and the `6.0x` (`10s` hold) / `72h` unlock rules.
- [`SECURITY.md`](./SECURITY.md) — Official domain bindings, Token-2022 authority guarantees, and vulnerability disclosure policy.

---

## Core On-Chain Guarantees

1. **No Mint / Freeze Rug Vector:** Graduated Launchpad and Genesis Token-2022 mints revoke arbitrary minting and freeze authorities; token supply is deterministic (`1,000,000,000` fixed supply).
2. **No Admin Drain Function:** Neither `heist_launchpad` nor `heist_genesis` contains an admin withdrawal instruction capable of extracting user curve deposits, AMM liquidity reserves, or `2W` Escrow Vault USDC.
3. **Deterministic `2W` Vault Unlock (`6.0x` 10s Hold OR `72h`):** Post-graduation `2W` Escrow Vaults unlock strictly when on-chain spot price sustains `>= 6.0x` graduation price across a continuous `10-second` hold window, OR `72 hours` (`259,200 seconds`) elapse post-graduation—whichever occurs first.
