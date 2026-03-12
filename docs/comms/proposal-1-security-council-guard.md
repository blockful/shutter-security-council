

# [SECURITY] Implement Security Council Guard and Timelock Period

---

## Summary

Install a guard module on Azorius enabling a designated security council to veto malicious proposals before execution. Changes timelock period from 0 to 2 days. This is an emergency security measure in response to identified governance vulnerabilities.

---

## Motivation

Our security research has identified a critical governance vulnerability in 0x36 DAO that requires immediate protective action. The current market valuation of SHU, and the configuration of quorum and proposal permissions on Shutter 0x36, allow for any address with **$100k worth of SHU** to create any amount of proposals and individually approve them unless defense votes to reject each proposal, while the attacker only needs to vote 1 of them to approve, and could take control of the whole treasury with that. 

A security council guard provides:
- **Emergency veto capability** for malicious proposals
- **Protection during vulnerability disclosure and mitigation**
- **Last line of defense** against governance attacks
- **Standard practice** in high-value DAOs (ENS, Arbitrum…)

A timelock of **2 days** allows for the security council to have time to respond to vetoing a proposal after its approval, giving the council more time to act in case of an emergency.

**This proposal establishes the security foundation that will allow safe disclosure, open discussions, and implementation of future protections.**

---

## Technical Implementation

**Deploy and configure security measures:**

- Deploy security council guard module on 0x36's Azorius instance
- Install guard via `setGuard()` function on the Azorius module
- Configure guard with security council multisig address
- Set timelock (`timelockPeriod`) from **0 to 2 days (172800 seconds)**

---

## Security Council Composition

We propose an **8-member council** of trusted, active delegates:

1. **0xffFA76e332cA7afaae3931cb5d513B7fd681C4CF** (@alexeth) - 2.7M VP
2. **0xe52C39327FF7576bAEc3DBFeF0787bd62dB6d726** (@spencer_tg) - 2.7M VP
3. **0xDffDb9BeeA2aB3151BcBcf37a01EE8726F22ed94** (@d0z3y) - 2.1M VP
4. **0x61C2dAE896f93e5f0f10425914CE7868eE8A0e44** (@miohtama) - 4.8M VP
5. **0x06c2c4dB3776D500636DE63e4F109386dCBa6Ae2** (@czepluch) - 8.5M VP
6. **0x1F3D3A7A9c548bE39539b39D7400302753E20591** (@zeugh) - 2.2M VP
7. **TBD** (@LoringHarkness or equivalent from Shutter Foundation)

**Combined voting power:** ~23M SHU

---

## Multisig Configuration

- **Threshold:** 5-of-8 (balance of security and responsiveness)
- **Implementation:** Gnosis Safe
- **Chain:** Ethereum mainnet (Shutter 0x36 operates on mainnet)

---

## Veto Authority

The security council can veto any proposal before execution if it:

- Threatens treasury security
- Contains malicious calldata
- Violates DAO objectives or bylaws
- Is identified as spam or governance attack
- Requires deeper community discussion

---

## Timeline

- **Proposal posted:** ASAP
- **Voting period:** 4 days (standard 0x36 period)
- **Execution:** Immediately upon approval
- **Full disclosure:** After this proposal passes and executes

---

## Why This Sequence

Standard responsible disclosure practice requires:

1. Identify vulnerability
2. Coordinate with affected parties
3. **Implement fix**
4. **Disclose publicly only after fix is deployed**

Disclosing before mitigation would increase exploit risk. We're asking the community to trust this small group of delegates to:

- Act in DAO's best interest
- Be transparent about security council actions
- Support transition to long-term governance improvements

---

## Audit Status

The guard implementation will undergo security review before deployment. We're working with **[TBD - Trail of Bits / OpenZeppelin / other]** for formal audit.

---

## Risks and Mitigations

### Risk: Security council becomes too powerful

**Mitigation:** Council is accountable to governance. Community can remove guard via governance proposal. Transparent communication of all veto actions.

### Risk: Council unavailable or unresponsive

**Mitigation:** 8 members provide redundancy. 5-of-8 threshold ensures responsiveness while preventing single-point-of-failure.

### Risk: Council members compromised

**Mitigation:** Selected for reputation and alignment. Multisig threshold prevents single attacker from acting alone.

---

## Long-Term Considerations

This security council is a **temporary emergency measure**. Post-mitigation, the community will:

- Evaluate alternative security mechanisms (additional rate limiting, higher proposal thresholds, etc.)
- Consider path to remove or adjust security council as other governance parameters are hardened
- Implement comprehensive governance upgrade to restore fuller decentralization with security

**The goal is not permanent centralization.** It's establishing a security foundation while we work with the community on long-term improvements.

---

## Next Steps

With this proposal in place, we can:

1. Safely disclose the full technical details of the vulnerability
2. Have open community discussion about long-term governance improvements
3. Implement additional protections through subsequent proposals
4. Gradually phase out emergency measures as DAO hardens

---

## Why Now

**Governance vulnerabilities don't wait.** The economic incentive exists today. Every day without protection is a day of risk.

We understand this centralizes proposal execution temporarily. We're asking the community to accept **short-term centralization to prevent permanent loss.**

---

## Voting Instructions

- **Vote YES** to approve emergency security council implementation
- **Vote NO** if you believe the risk doesn't warrant this measure

---

## Links

- **Forum discussion:** [link]
- **Full technical disclosure (post-execution):** [link]
- **Security Council multisig:** [link once deployed]

---

## Questions

Happy to address questions in this forum thread or on Discord. Some technical details will be withheld until after the mitigation is in place (standard responsible disclosure practice).

**Thank you for your attention to Shutter DAO's security and governance integrity.**

---

**Proposed by:** @zeugh (Anticapture / blockful)  
**Research collaboration:** Anticapture team  
**Security advisory:** [EF / Brainbot / others if applicable]

**Vote on Decent:** [link]  
**Timeline:** Full disclosure March 14+

🛡️

---

*[TONE: Professional, responsible, reassuring. No panic. No technical exploit details.]*
