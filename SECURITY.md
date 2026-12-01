# Security Policy & Domain Verification

## Canonical Domains & Socials

Heist Protocol operates **exclusively** on the following properties:

- **Application:** `https://heist-protocol.com`
- **Security Manifest:** `https://heist-protocol.com/.well-known/security.txt`
- **Official X:** `https://x.com/heist_protocol`
- **Verification Repository:** `https://github.com/heist-protocol/verification`

**Zero-Telegram Policy:** Heist Protocol has **no official Telegram channel** and team members will never initiate unsolicited DMs or request seed phrases, private keys, or wallet signatures outside `https://heist-protocol.com`.

---

## Token-2022 Transfer Hook Scope

Graduated tokens use the standard SPL Token-2022 `TransferHook` extension (`2H2kLBCHk6PxykQtFwULod2HneaB1Pa6jsC58NT9XkX6` and `GBXuBgkX7G8YveZrbzgqGtBFG8UtZ7TsYJbdgyPfFEpp`) strictly to:

1. Prevent Sybil wallet-splitting exploits against `2W` Escrow Vault share accounting prior to Vault unlock.
2. Automatically burn/forfeit pro-rata `2W` Vault keys (`SBK` ledger shares) when a holder sells or transfers underlying tokens prior to the `6.0x` (`10s` hold) or `72h` unlock trigger, redistributing forfeited USDC Vault backing to remaining eligible holders.

Once `escrow_unlocked == true` on-chain (`6.0x` sustained `10s` OR `72h` elapsed), the transfer hook acts as a pure pass-through (`Ok(())`) and never restricts standard SPL Token-2022 transfers. The transfer hook **cannot** seize tokens, redirect balances, or block post-unlock trading.

---

## Reporting a Vulnerability

Report suspected smart contract or infrastructure vulnerabilities privately via:

1. **GitHub Private Security Advisory:** [Open a Private Advisory](https://github.com/heist-protocol/verification/security/advisories/new)
2. **Official X Direct Message:** [@heist_protocol](https://x.com/heist_protocol)

Please do not disclose suspected vulnerabilities publicly until a patch or mitigation has been verified.
