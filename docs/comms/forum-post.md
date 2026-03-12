# PHASE 2 COMMUNICATION: FORUM POST

---

**Post on:** forum.shutter.network (or appropriate governance forum)  
**Timing:** March 12, 2026 (afternoon, AFTER Proposal 1 is posted and delegates contacted)

---

## Title

**[SECURITY] Emergency Governance Hardening - Proposal 1 of 2**

**Category:** Governance / Security

---

## Summary

Security researchers (blockful) have identified a critical governance vulnerability in 0x36 DAO requiring immediate protective action. We're implementing a **2-proposal mitigation sequence**, starting with a Security Council Guard + Timelock (Proposal 1, now voting).

---

## What's Happening

### Proposal 1 (voting now): Security Council Guard + Timelock

- Installs veto capability on Azorius (emergency brake)
- **Adds 2-day timelock period** (currently 0 days)
- 8-delegate council, **5-of-8 threshold**
- Emergency protection while we complete mitigation

### Proposal 2 (coming soon): Proposer Role + Threshold Adjustment

- Creates designated "Proposer" role via Hats Protocol
- Raises proposal threshold from 1 SHU to 1B SHU (total supply)
- Same 8 delegates can propose regardless of holdings
- Prevents unauthorized proposal creation

---

## Why This Approach

We're following **responsible disclosure best practices:**

1. **Install emergency protection** (Proposal 1 - guard + timelock)
2. Coordinate with key delegates
3. **Complete structural fixes** (Proposal 2 - proposer gating)
4. **Full technical disclosure** after mitigation

This sequencing protects the DAO while maintaining transparency. The guard provides immediate veto capability, while the 2-day timelock gives the security council time to respond to any malicious proposals.

---

## The Vulnerability (High-Level)

The current governance configuration allows for:

- **Low barrier to attack:** ~$100k worth of SHU can reach quorum
- **Proposal spam capability:** 1 SHU threshold = unlimited proposals
- **Asymmetric defense:** Attacker needs ONE proposal to pass, defenders must vote NO on thousands
- **Treasury at risk:** ~$3M in stablecoins

We've validated this attack vector in controlled simulations. **The risk is real and immediate.**

Full technical details will be disclosed after mitigation is complete (March 15+).

---

## Security Council Members

Proposal 1 designates 8 trusted delegates:

- **0xffFA76e332cA7afaae3931cb5d513B7fd681C4CF** (@alexeth) - 2.7M VP
- **0xe52C39327FF7576bAEc3DBFeF0787bd62dB6d726** (@spencer_tg) - 2.7M VP
- **0xDffDb9BeeA2aB3151BcBcf37a01EE8726F22ed94** (@d0z3y) - 2.1M VP
- **0x61C2dAE896f93e5f0f10425914CE7868eE8A0e44** (@miohtama) - 4.8M VP
- **0x06c2c4dB3776D500636DE63e4F109386dCBa6Ae2** (@czepluch) - 8.5M VP
- **0x1F3D3A7A9c548bE39539b39D7400302753E20591** (@zeugh) - 2.2M VP
- **TBD** (Loring)

These delegates were selected for:
- Consistent governance participation
- Alignment with Shutter's mission
- Ecosystem reputation
- Geographic/expertise diversity //

---

## Timeline

- **March 12 (now):** Proposal 1 voting begins, this forum post
- **March 12-13:** Proposal 2 posted (after Proposal 1 passes)
- **March 15:** All proposals execute (if approved)
- **March 15+:** Full technical disclosure, open community discussion

---

## What Comes Next

After emergency mitigation:

- **Full technical disclosure** of vulnerability details
- Community discussion on long-term governance improvements
- Parameter tuning (quorum, thresholds, timeouts)
- Evaluation of security council's ongoing role
- Gradual transition to more decentralized governance with security built-in

**This is temporary centralization to prevent permanent loss.**

---

## Why Trust This Process

**External consultation:**
- Ethereum Foundation researchers (Vitalik, Hsiao-Wei, Frederik)
- Brainbot / Shutter core team (Loring Harkness)
- Independent security auditors

**Transparent next steps:**
- All proposals on Decent (public voting)
- Full disclosure March 15+
- Community governance on long-term solutions

**Track record:**
- blockful / Anticapture: governance security research across 30+ DAOs
- Responsible disclosure practice
- No financial incentive (research contribution)

---

## Links

- **Proposal 1 on Decent:** [link]
- **Security Council multisig:** [link once deployed]
- **blockful / Anticapture:** https://anticapture.com
- **Research framework:** https://blockful.gitbook.io/anticapture

---

## Questions?

- **Security contact:** zeugh@blockful.io
- **This thread** for general questions
- **Technical details:** coming March 15+

---

## How to Help

1. **Review Proposal 1** on Decent
2. **Vote YES** if you support emergency protection
3. **Stay tuned** for Proposal 2 (coming soon)
4. **Join post-mitigation discussion** on long-term improvements

**Thank you for your attention to Shutter DAO security. 🛡️**

---

*[NOTE: Keep this post measured and professional. No panic language. High-level vulnerability description only - full technical disclosure after mitigation.]*
