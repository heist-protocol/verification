# Heist Protocol — Custody & Solvency Specification

This document outlines the externally verifiable accounting invariants enforced on-chain by `heist_launchpad` (`21UoXxy9R5im8jZUuC1qjWrnV6pt7TmYBmggBA2Mq7bu`) and `heist_genesis` (`F6qh1aZXfuZ4euvAY3BN3uPxUurGKLwFMABHQ4ez8xg1`).

---

## 1. Pre-Graduation Flat-Price Curve Solvency

- **100% Real USDC Backing:** Every curve entry deposits native Circle `USDC` directly into program-derived PDA token accounts.
- **Deterministic Pre-Graduation Exit:** Prior to curve graduation, every circulating curve token (including knocked-out / unseated Meme Royale contenders that choose to exit rather than convert `1:1` into the room winner) remains backed `1:1` by real escrowed `USDC` net of explicit protocol curve fees (`1.25%` entry / `1.25%` exit on Launchpad curves).
- **Meme Royale 12-Slot Assimilation:** All 12 arena slots share a single unified `USDC` curve reserve (`$27,500` target). When a contender slot is bought out (`> 110%` of the seated slot's `USDC`), `100%` of prior voters' tokens and `2W` Vault shares remain intact and automatically map `1:1` to the graduating room winner unless voluntarily refunded pre-graduation.

---

## 2. Virtual Reserve Parity (`VRP`) AMM Floor Guarantee

At graduation, net curve `USDC` splits deterministically between two isolated PDA vaults:

1. **Real AMM Liquidity Seed (`USDC` LP Vault):** Paired with Virtual Reserve Parity (`VRP`) depth (`55%` Real `USDC` + `45%` Virtual Parity on Launchpad pools) so the opening AMM spot price equals `1.00x` graduation price with full-cap liquidity depth (`$5,000–$20,000` on Solo Curves; `$25,000` on Meme Royale).
2. **`2W` Escrow Vault (`100%` Real `USDC`):** Held in a separate PDA token account exclusively for `SBK` Vault key holders (`$13,406.25` real `USDC` on a graduated Meme Royale room).

### Why the AMM Pool Cannot Go Insolvent

All AMM swaps execute via checked `u128` constant-product arithmetic:

$$k = T_{\text{pool}} \times (R_{\text{real}} + R_{\text{virtual}})$$

- `R_virtual` acts strictly as an immutable pricing offset and can never be withdrawn.
- Even under a **worst-case 100% sell-off** in which every circulating token from the curve is sold back into the AMM with zero opposing buy volume, the maximum cumulative `USDC` extractable along the invariant curve is strictly bounded below `R_real`, preserving a permanent positive **real `USDC` solvency floor (`>= 5%` of LP Cap)** inside the AMM vault.

---

## 3. `2W` Escrow Vault & Fee Schedule (`6.0x` 10s Hold OR `72h`)

### Unlock Conditions (Two-Way Trigger)
The `2W` Escrow Vault unlocks permanently once **either** condition is satisfied on-chain:

1. **Price + Hold Trigger (`6.0x` for `10s`):** Post-graduation AMM spot price reaches `>= 6.0x` the graduation price (`trigger_timestamp` recorded) and remains `>= 6.0x` on a subsequent crank/swap at least **`10 seconds`** later (`Clock::get()?.unix_timestamp >= trigger_timestamp + 10`), blocking single-block flash-loan or sandwich manipulation.
2. **Time Trigger (`72h`):** `259,200 seconds` (`72 hours`) elapse after `graduation_timestamp`.

### Pro-Rata Vault Boost Mechanics
Each holder's claimable `USDC` from the `2W` Vault is calculated over **surviving** `SBK` shares:

$$\text{Payout}_{\text{user}} = \text{Vault}_{\text{USDC}} \times \frac{\text{SBK}_{\text{user}}}{\text{SBK}_{\text{total\_surviving}}}$$

When any holder sells or transfers graduated tokens **before** `escrow_unlocked == true`, their proportional `SBK` shares are permanently burned (`SBK_total_surviving` decreases while `Vault_USDC` stays untouched), increasing the real `USDC` claim per surviving token without minting inflation.

### Swap Fee Schedule
- **Launchpad Graduated AMM Pools (Solo & Meme Royale):** `0.90%` (`90 bps`) swap fee.
- **`$HEIST` Genesis Pool:** `3.00%` (`300 bps`) pre-trigger swap fee prior to `2W` unlock, stepping down automatically on-chain to **`0.50%` (`50 bps`)** once the `6.0x` (`10s` hold) or `72h` trigger completes.
