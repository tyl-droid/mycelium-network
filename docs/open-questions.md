# Mycelium — Open Questions

> *"The hardest problems are listed openly. They are not weaknesses — they are invitations."*

These questions are unresolved across all six layers. If you have ideas, research, or partial solutions — open an issue, submit a PR, or start a discussion. The community that forms around Mycelium will answer them.

---

## How to Contribute

1. Pick a question that interests you
2. Open a GitHub issue with the question number (e.g. "OQ-L1-03: Namespace approach proposal")
3. Describe your approach, prior art, and trade-offs
4. We discuss, iterate, and eventually merge a resolution into the spec

---

## Layer 0 — Physical Network

**OQ-L0-01: Token bootstrap without speculation**
How do we bootstrap the MNT token economy without creating a speculative bubble that attracts bad actors before the network is useful? Prior art: Filecoin, Helium, World Mobile. What did they get right and wrong?

**OQ-L0-02: Regulatory compliance for relay nodes**
How do node operators handle legal requirements around traffic they carry but cannot read? Specifically: GDPR data residency, CSAM reporting obligations, lawful intercept requirements in authoritarian states. What is the legal architecture that protects operators?

**OQ-L0-03: Radio spectrum strategy**
LoRa operates in unlicensed spectrum globally, but regulations vary significantly by region. What is the legal and technical strategy for regions with restrictive spectrum policy? Can we work with regulators proactively, or must we design around them?

**OQ-L0-04: Hardware supply chain resilience**
How do we ensure reference hardware remains manufacturable in regions with import restrictions or component shortages? Should Mycelium maintain a supply chain program, or rely entirely on open designs and local manufacturing?

**OQ-L0-05: Energy strategy for off-grid nodes**
LoRa nodes can run on solar indefinitely. WiFi mesh nodes require consistent power. What is the energy strategy for areas with unreliable electricity grids?

---

## Layer 1 — Identity

**OQ-L1-01: Key rotation UX**
How do we make rotating a compromised key simple enough for non-technical users? The cryptography is straightforward; the UX is the hard part. What does "rotate my key" look like for someone who doesn't know what a key is?

**OQ-L1-02: Guardian discovery for new users**
How does a brand new user with no existing Mycelium contacts find initial guardians for social recovery? A user with no network cannot set up recovery — this is a critical onboarding blocker. Proposed approaches: institution guardians, geographic guardians, community guardians.

**OQ-L1-03: Human-readable namespace**
Should Mycelium support human-readable names (e.g. `@alice.mycel`) and if so, how do we prevent squatting and speculation without creating centralization? Prior art: ENS, Handshake, Unstoppable Domains. All have significant trade-offs.

**OQ-L1-04: Cross-protocol DID interoperability**
How deeply should we interoperate with existing DID methods (did:web, did:key, did:ion, did:plc)? Full interoperability enables easier onboarding but may inherit the security assumptions of weaker methods.

**OQ-L1-05: Post-quantum migration path**
What is the migration path when post-quantum algorithms (ML-DSA/CRYSTALS-Dilithium) become necessary? How do we coordinate a network-wide key upgrade without a central authority?

---

## Layer 2 — Data

**OQ-L2-01: Storage spam prevention**
How do we price storage to prevent spam while keeping access free for legitimate users? A pure market approach prices out the poor. A free tier invites spam. What is the right balance?

**OQ-L2-02: Large media at scale**
What is the strategy for video and audio at scale without recreating CDN centralization? Content-addressed chunking works technically, but economics may push toward concentration. How do we prevent a "Mycelium CDN" monopoly emerging?

**OQ-L2-03: Legitimate deletion in an immutable system**
How do we handle legitimate deletion requests — GDPR right to erasure, abuse content removal, court orders — in a system where content-addressed data is designed to persist? This is a genuine tension between immutability and legitimate human rights.

**OQ-L2-04: Decentralized search and discovery**
How do we enable discovery of public content without a centralized search index? Current approaches (DHT-based search, gossip protocols) are slow and incomplete. A good solution here is one of the most valuable unsolved problems in decentralized systems.

---

## Layer 3 — Compute

**OQ-L3-01: ZK proving time for user-facing applications**
Current ZK proof generation for complex programs takes seconds to minutes. What is the acceptable latency threshold for Mycelium applications? What optimizations (hardware acceleration, proof recursion, preprocessing) close the gap?

**OQ-L3-02: Gas token design**
Should the gas token for compute be the same as MNT (the network incentive token), or a separate token? A single token simplifies UX; a separate token provides more precise price discovery. What are the economic trade-offs?

**OQ-L3-03: Upgradeable smart contracts**
How do we allow contract upgrades while preserving user trust in deployed code? Users sign up knowing what code governs their agreements. If that code changes, their consent is arguably invalidated. What governance process makes upgrades legitimate?

**OQ-L3-04: Verifiable AI inference**
Neural network inference doesn't map cleanly to current ZK circuits — the computation graphs are too large. What is the roadmap for making AI model inference verifiable? Prior art: ZKML, Modulus Labs, Giza. What is the realistic timeline?

---

## Layer 4 — Economic

**OQ-L4-01: Fair initial token distribution**
How do we distribute initial MNT fairly without enabling speculative capture by early insiders or wealthy participants? Airdrops, work mining, proof-of-participation, retroactive distributions — each has failure modes. What combination works?

**OQ-L4-02: Native stablecoin design**
Should Mycelium have a native stablecoin, and if so, should it be algorithmic or collateralized? Algorithmic stablecoins have catastrophically failed (UST/Luna). Collateralized stablecoins require trusted collateral assets. Is there a third path?

**OQ-L4-03: Cross-chain bridge security**
How do we interoperate with Ethereum, Bitcoin, and other networks without introducing centralization through bridge validators? Bridge hacks have cost billions. What is the minimum-trust bridge architecture?

**OQ-L4-04: Sybil resistance in governance**
One-person-one-vote is fairer than one-token-one-vote but much harder to implement without a central identity issuer. What is the right balance? Proof-of-personhood approaches (Worldcoin, Proof of Humanity) all have significant trade-offs.

**OQ-L4-05: Creator onboarding without crypto experience**
How do we make the economic layer simple enough that a creator with no crypto experience earns their first MNT without knowing what a wallet or token is? The UX abstraction layer is as important as the protocol itself.

---

## Layer 5 — Interface

**OQ-L5-01: AI agent trust and verification**
How does a user verify that their local AI agent is actually acting in their interest and hasn't been compromised by a model update, prompt injection, or supply chain attack? The agent has access to everything — this is the highest-stakes trust problem in the interface layer.

**OQ-L5-02: Community content moderation without censorship infrastructure**
With no central platform, how do communities set and enforce their own content standards without creating the censorship infrastructure we are designing against? Reputation systems, community filters, and personal blocklists all have failure modes.

**OQ-L5-03: Zero-to-Mycelium in under 2 minutes**
The first experience must be simpler than creating a Google account. What does the complete onboarding flow look like — from first visit to functional identity, first contact, and first payment — in under 2 minutes, for a non-technical user?

**OQ-L5-04: Legacy Web interoperability**
How does the Mycelium client handle legacy HTTP content during the transition period (which may last 10–20 years)? A browser mode is obvious but creates security and privacy risks. What is the right architecture?

**OQ-L5-05: Agent alignment drift**
As personal AI agents become more capable and autonomous, how do we ensure they remain aligned with user intent rather than drifting toward other objectives — whether through model updates, reward hacking, or subtle misalignment? This is the long-term existential challenge of the interface layer.

---

## Cross-Layer Questions

**OQ-X-01: Governance bootstrapping**
How does Mycelium governance work before there are enough token holders and node operators to make it legitimate? The founding team necessarily makes early decisions. What is the credible commitment mechanism that prevents founder capture?

**OQ-X-02: Protocol ossification vs. adaptability**
Bitcoin's strength is that it barely changes. Ethereum's strength is that it can upgrade. Where does Mycelium sit on this spectrum, and how is that decision made? Too rigid and the protocol can't fix mistakes. Too flexible and governance becomes a attack surface.

**OQ-X-03: Jurisdiction and legal personhood**
What legal entity, if any, should Mycelium have? A Swiss foundation (Ethereum model)? A US nonprofit? No entity at all (Bitcoin model)? Each choice has major implications for funding, liability, and regulatory treatment.

**OQ-X-04: Relationship to existing decentralized infrastructure**
Should Mycelium build on top of existing protocols (IPFS for data, Ethereum for compute, Lightning for payments) or build fresh? Building on existing protocols is faster but inherits their assumptions and failure modes. What is the right integration strategy?

---

## How Resolutions Work

When a question is resolved:
1. The resolution is documented in the relevant layer spec
2. The question is marked resolved here with a link to the spec section
3. The contributor who proposed the resolution is credited

No question is ever deleted — resolved questions and their reasoning remain as permanent record.

---

*Mycelium Open Questions v0.1 — May 2026*
*"The network grows when you participate."*
