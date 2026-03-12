# PROPOSAL 2: PROPOSER ROLE & THRESHOLD ADJUSTMENT

---

## Title

**[Security] Implement Proposer Role and Raise Proposal Threshold**

---

## Summary

This proposal implements two coordinated governance hardening measures:

1. **Proposer Role:** Create a designated "Proposer" role via Hats Protocol, allowing trusted delegates to submit proposals independent of token holdings

2. **Threshold Adjustment:** Raise the proposal threshold from 1 SHU to 1,000,000,000 SHU (total supply), ensuring only designated proposers can create proposals

These measures work together to close the governance vulnerability while maintaining proposal functionality.

---

## Motivation

As disclosed in Proposal 1, the current governance configuration allows any address with 1 SHU to create unlimited proposals without accountability. This creates vulnerability to proposal spam attacks.

**The core vulnerability:**
- Any address can create proposals without accountability
- No rate limiting on proposal creation
- Economic incentive for spam attacks (treasury value >> quorum accumulation cost)
- Asymmetric defense: attacker needs ONE proposal to pass, defenders must vote NO on thousands

With Security Council Guard (Proposal 1) providing emergency protection, we can now safely implement structural hardening.

**Why both measures together:**

The Proposer role and threshold raise are **interdependent**:
- **Threshold alone** (without Proposer role) would lock out ALL proposals (no one can hold total supply)
- **Proposer role alone** (without threshold raise) wouldn't prevent unauthorized addresses from proposing
- **Together** they create a secure gate: only designated proposers can create proposals, unauthorized addresses cannot

---

## Specification

### Part 1: Proposer Role (Hats Protocol)

#### Technical Implementation:

- Integrate Decent with Hats Protocol
- Create "Proposer" hat for 0x36 DAO
- Assign hat to designated delegates (see list below)
- Configure governance module to accept proposals from hat-wearers

#### Designated Proposers:

Same **8 delegates** as Security Council for consistency:

1. **0xffFA76e332cA7afaae3931cb5d513B7fd681C4CF** (@alexeth) - 2.7M VP
2. **0xe52C39327FF7576bAEc3DBFeF0787bd62dB6d726** (@spencer_tg) - 2.7M VP
3. **0xDffDb9BeeA2aB3151BcBcf37a01EE8726F22ed94** (@d0z3y) - 2.1M VP
4. **0x61C2dAE896f93e5f0f10425914CE7868eE8A0e44** (@miohtama) - 4.8M VP
5. **0x06c2c4dB3776D500636DE63e4F109386dCBa6Ae2** (@czepluch) - 8.5M VP
6. **0x1F3D3A7A9c548bE39539b39D7400302753E20591** (@zeugh) - 2.2M VP
7. **TBD** (@LoringHarkness or equivalent from Shutter Foundation)
8. **TBD** (Additional trusted delegate)

**Combined voting power:** ~23M+ SHU

#### Delegate Selection Criteria:

- Consistent governance participation (>6 months)
- Alignment with Shutter mission
- Ecosystem reputation
- Geographic/expertise diversity

---

### Part 2: Threshold Adjustment

#### Parameter Change:

- **Current proposal threshold:** 1 SHU
- **New proposal threshold:** 1,000,000,000 SHU (total supply)

#### Effect:

- Only addresses holding total supply can propose via standard mechanism **(impossible)**
- **Proposer role (Part 1)** allows designated delegates to bypass this threshold
- Effectively gates proposal creation to accountable parties only

#### Implementation:

Update Azorius module parameter:  
`proposalThreshold = 1000000000000000000000000000` (1B SHU in wei)

#### Why Total Supply?

Setting threshold to total supply ensures **no single entity can accumulate enough tokens** to bypass the gate. Only the governance-designated Proposer role can create proposals.

This isn't about making proposals expensive. It's about making **unauthorized proposals impossible** while maintaining **authorized proposal capability**.

---

## Timeline

- **Proposal posted:** March 12-13 (after Proposal 1 passes)
- **Voting period:** 4 days (standard 0x36 period)
- **Execution:** Immediately upon approval
- **Requires:** Proposal 1 (Security Council Guard) to be passed first

---

## How This Completes Mitigation

**The identified attack vector:**
1. Accumulate ~$100k in SHU (reach quorum)
2. Spam thousands of malicious proposals
3. Drain ~$3M treasury through governance fatigue

**How the full mitigation stops it:**

- **Proposal 1 (Guard + Timelock):** Council can veto malicious proposals + 2-day window to respond
- **Proposal 2 Part 1 (Proposer Role):** Only trusted delegates can propose
- **Proposal 2 Part 2 (Threshold):** Unauthorized addresses physically cannot create proposals

**Result:** Attack is neutralized. Can't spam proposals if you can't create them.

---

## Risks and Mitigations

### Risk: Centralization of proposal creation

**Mitigation:** This is a temporary measure. Long-term improvements will decentralize proposal creation with appropriate guardrails. Community can always adjust the proposer list via governance.

### Risk: Delegate availability/responsiveness

**Mitigation:** Eight delegates ensure redundancy. Community can add or remove proposers through governance if responsiveness becomes an issue.

### Risk: Threshold is too extreme

**Mitigation:** It's designed to be extreme - the point is to make unauthorized proposals impossible. Authorized proposals remain possible through Proposer role. After vulnerability mitigation, community can adjust parameters if needed.

### Risk: Proposer role becomes permanent power concentration

**Mitigation:** The role can be removed or expanded through future governance proposals. This is explicitly temporary security hardening, not permanent governance design.

### Risk: If Proposer role fails, threshold would lock out all proposals

**Mitigation:** Both measures are in the same proposal - they execute atomically (both succeed or both fail). The Proposer role will be functional before the threshold raises.

---

## Dependencies

### This proposal depends on:

**Proposal 1 (Security Council Guard)** - Emergency veto capability must be in place before structural hardening

**Execution order matters.** Guard first (emergency protection), then Proposer role + Threshold together (locks the gate).

---

## Long-Term Considerations

This proposal is part of emergency mitigation. Post-mitigation, the community will:

- **Evaluate optimal proposal threshold** (lower than total supply, higher than 1 SHU)
- **Implement rate limiting mechanisms**
- **Explore reputation-weighted thresholds**
- **Consider time-based or stake-based proposal gating**
- **Gradually expand or adjust the Proposer role** as governance parameters harden

**The goal:** Find a sustainable threshold that:
- Prevents spam attacks
- Allows community participation
- Maintains decentralization
- Doesn't require permanent Proposer role

This will be part of the long-term governance discussion after vulnerability disclosure (March 15+).

---

## Next Steps

With both proposals in place:

1. ✅ Security Council can veto attacks + 2-day timelock (Proposal 1)
2. ✅ Only designated proposers can create proposals (Proposal 2 Part 1)
3. ✅ High threshold prevents unauthorized bypass (Proposal 2 Part 2)

**DAO is protected.** We can safely disclose full vulnerability details and begin open community discussion on long-term governance upgrades.

---

## Why Now

The vulnerability is active. Every day without protection is a day of risk.

We understand this centralizes proposal creation temporarily. We're asking the community to accept **short-term centralization to prevent permanent loss.**

**This is step 2 of 2** in emergency mitigation. Once both proposals execute, we can safely disclose full technical details (attack simulations, profit calculations, etc.) and begin open community discussion.

---

## Voting Instructions

- **Vote YES** to implement Proposer role and raise threshold (complete mitigation)
- **Vote NO** if you believe the risk doesn't warrant these restrictions

---

## Links

- **Proposal 1 (Security Council Guard + Timelock):** [link]
- **Forum discussion:** [link]
- **Hats Protocol:** https://hatsprotocol.xyz
- **Full technical disclosure (post-execution):** [link - March 15+]

---

## Questions

Happy to address questions in the forum thread or on Discord. Full technical disclosure will be shared after both proposals execute (March 15+).

**Thank you for your continued attention to Shutter DAO's security.**

---

**Proposed by:** @zeugh (Anticapture / blockful)  
**Research collaboration:** Anticapture team  
**Security advisory:** [EF / Brainbot / others if applicable]

**Vote on Decent:** [link]  
**Timeline:** Post after Proposal 1 passes

🛡️

---

*[TONE: Professional, technical, clear that these two measures work together as one coordinated action. Emphasize atomic execution and interdependence.]*
