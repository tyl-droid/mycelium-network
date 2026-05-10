---
title: "Mycelium: A New Network for Humanity"
subtitle: "Whitepaper v0.1 — May 2026"
---

# Mycelium
## A New Network for Humanity

**Whitepaper v0.1 — May 2026**

*"The network beneath everything."*

---

Mycelium is the open protocol for a new kind of network — one built on ownership, freedom, truth, and equality. Like the fungal threads that silently connect and sustain entire forests, Mycelium is invisible infrastructure that feeds everyone who uses it, controlled by no one, killable by no one, and belonging to all of humanity.

---

# Part I: The Case for a New Network

## 1.1 Preamble

In 1989, Tim Berners-Lee proposed a system for sharing information between researchers. It became the World Wide Web — the most transformative communication technology in human history.

But the Web was never designed for what it became. It was built for documents, not people. For sharing, not owning. For openness, not trust. And the forces that colonized it — corporations, surveillance states, broken economic incentives — turned it into something its creator never intended: a system that extracts from people rather than empowers them.

We are not here to fix the Web.

We are here to replace it.

## 1.2 The Problem

### The Web is owned by no one — and exploited by everyone

The World Wide Web was designed without identity, without ownership, and without economic logic. This was not a flaw — it was a feature. Openness enabled explosive growth.

But that openness created a vacuum. And into that vacuum rushed the most powerful corporations in human history, who filled it with:

- **Surveillance** — your behavior, your relationships, your beliefs, your body — monetized without your consent
- **Centralization** — five companies now control the infrastructure, identity, and attention of four billion people
- **Extraction** — you create the value; platforms capture it
- **Fragility** — a single data center failure takes down half the internet
- **Manipulation** — algorithms optimized not for truth or wellbeing, but for engagement and addiction
- **Exclusion** — three billion people remain offline because access is controlled by profit-seeking entities

The Web did not fail because people are bad. It failed because the incentives were wrong from the start.

### The enemy is not a company. It is a system.

We do not build this to defeat Google or Meta or Amazon. We build it because the entire system — Big Tech, surveillance states, broken economic incentives — is misaligned with human flourishing.

The enemy is any entity that controls what others can say or see. Any system that profits from human attention without human consent. Any infrastructure that can be switched off by a government or corporation. Any network where the rules are set by the powerful and imposed on the powerless.

## 1.3 The Four Principles

These four principles are the constitution of the new network. They are not goals. They are constraints. Any design decision that violates them is rejected — no matter how convenient, profitable, or popular it might be.

### Ownership

Every person owns their identity, their data, and their relationships — absolutely and irrevocably. No platform can hold your data hostage. No company can delete your identity. No government can revoke your presence on the network. You are sovereign over your digital self.

### Freedom

No one — no corporation, no government, no majority — can silence a voice on this network. Censorship is architecturally impossible, not just prohibited by policy. Freedom here is not a permission granted by authorities. It is a property of the system itself.

### Truth

Information on this network is verifiable. You can know who said something, when they said it, and whether it has been altered. You cannot forge history. You cannot impersonate. Truth is not enforced by moderators — it is guaranteed by cryptography.

### Equality

Every human being on Earth has equal access to this network. Not equal access subject to ability to pay. Not equal access subject to government approval. Equal access as a matter of design. The network reaches the unconnected. It works without reliable power. It works without a smartphone. It works for everyone or it works for no one.

## 1.4 The Architecture Overview

Mycelium is built in six independent layers. Each layer is open, replaceable, and owned by no one. No single layer can be controlled without controlling all others — which is architecturally impossible by design.

| Layer | Name | What It Solves |
|-------|------|----------------|
| 0 | Physical | Infrastructure owned by corporations and governments |
| 1 | Identity | Identity owned and revocable by platforms |
| 2 | Data | Data held hostage by applications |
| 3 | Compute | Computation that cannot be verified or trusted |
| 4 | Economic | Value extracted by platforms instead of flowing to creators |
| 5 | Interface | Interfaces designed to manipulate rather than serve |

---

# Part II: The Technical Specification

## Layer 0: Physical Network

*"The network is everywhere because everyone is the network."*

### The Problem

The internet runs on cables, data centers, and radio towers owned by a small number of telecommunications corporations and governments. This infrastructure is completely centralized. Governments disconnect entire populations with a phone call. Corporations throttle and surveil every packet. Three billion people remain unconnected because access is unprofitable to provide.

### Architecture: The Global Incentivized Mesh

Mycelium's physical layer is a global incentivized mesh — a network where every device is a potential node, every node earns for the traffic it carries, and no single entity owns the infrastructure.

**Three node tiers:**

**Tier 1 — Backbone Nodes:** Dedicated servers with high-bandwidth fiber connections. Highest reward tier for bandwidth and uptime.

**Tier 2 — Relay Nodes:** Raspberry Pi class devices on home broadband or 4G/5G. Mid-tier rewards for uptime and local coverage.

**Tier 3 — Edge Nodes:** Smartphones, laptops, IoT devices. Base rewards for data carried while online.

**Six transport layers:**

Mycelium operates over multiple physical transports simultaneously, choosing the best available path:

1. **TCP/IP** — primary backbone, covers 4B+ existing users
2. **UDP/QUIC** — low-latency multiplexed streams
3. **WiFi Mesh (802.11s)** — local area mesh, 100–300m range per hop
4. **Bluetooth Mesh (BT 5.x)** — ultra-short range, very low power
5. **LoRa/LoRaWAN** — 2–15km range, low bandwidth, works off-grid
6. **Satellite** — global coverage including remote areas

### Incentive Economics

The physical network is sustained by the Mycelium Network Token (MNT). Users pay MNT for bandwidth; routing nodes earn MNT for packets carried. Coverage bounties provide extra rewards for nodes in underserved areas — creating economic incentive to expand coverage precisely where it is most needed.

**Free tier guarantee:** Every node provides 1MB/day free routing to all other nodes. The network remains functional for zero-balance users. This is immutable — it cannot be changed by governance.

### Resilience Design

| Threat | Response |
|--------|----------|
| Government orders ISPs to block Mycelium | Traffic steganography — packets indistinguishable from HTTPS |
| Government seizes backbone nodes | Automatic re-routing + LoRa fallback; local mesh operates independently |
| Internet infrastructure destroyed | LoRa + WiFi mesh sustain local communication; satellite reconnects region |
| Large-scale Sybil attack | Stake requirement + reputation history makes attacks economically prohibitive |

### Open Hardware Reference Designs

All designs are fully open source and use only commoditized components:

- **Urban Relay Node (~$50):** Raspberry Pi Zero 2W, 32GB microSD, dual WiFi, 5W USB-C
- **Rural LoRa Node (~$30):** ESP32, LoRa SX1276 module, solar + LiPo battery
- **Backbone Node (~$200):** ARM server board, 1TB SSD, Gigabit ethernet + WiFi 6

---

## Layer 1: Identity

*"You are not a username. You are not an email address. You are a key."*

### The Problem

On the Web, your identity is always borrowed. Google owns your Gmail login. Apple owns your Apple ID. Meta owns your Facebook account. Every service you use is a landlord, and you are a tenant. They can evict you at any time, for any reason, with no recourse. This is not an accident. It is the business model.

### Self-Sovereign Identity

Every Mycelium identity is a key pair — two mathematically linked numbers:

- A **private key** — known only to you, never shared, never transmitted
- A **public key** — shared freely; this is your address

When you want to prove you are who you say you are, you sign a message with your private key. Anyone can verify that signature using your public key — without you ever revealing your private key. No password. No server. No company in the middle. Pure mathematics.

### Cryptographic Foundation: Ed25519

Mycelium identities are built on Ed25519 — chosen for speed, 128-bit security, 32-byte compactness, and deterministic signing that eliminates a major class of implementation vulnerabilities.

```
Private Key:  32 bytes — generated from cryptographically secure random source
Public Key:   32 bytes — derived deterministically from private key
Signature:    64 bytes
```

### DID Format

```
did:mycel:<base58-encoded-public-key>
Example: did:mycel:7MgPQxVzMkHjNpLqRsWbYcFtDvXnEaKuGiOmSjTy
```

DID Documents are stored on the Mycelium DHT and are self-certifying — the public key in the DID is itself the verification key. No trusted third party required.

Resolution targets: <200ms cold, <1ms cached. Minimum 20-node redundancy per document.

### Authentication: No Passwords

```
Application → User:   "Sign this nonce: a3f9c2..."
User (device):        Signs nonce with private key
User → Application:   DID + signature
Application:          Resolves DID → verifies signature
Result:               Authenticated. No server involved.
```

### Verifiable Credentials

Reputation is portable. Others issue signed attestations — "verified journalist," "completed credential," "community voucher" — stored in your identity document, not a platform's database. You carry them everywhere.

Using Zero Knowledge Proofs, you can prove you hold a credential ("I am over 18") without revealing the credential itself.

### Key Recovery: Social Recovery + Shamir's Secret Sharing

Lost keys are the biggest UX failure in self-sovereign identity. Mycelium solves this without any company:

1. User nominates 3–7 guardians (trusted Mycelium identities)
2. Private key is split into N shares — any K of N reconstruct it (default 3-of-5)
3. Each guardian receives one encrypted share
4. Recovery: contact K guardians, reconstruct key

No support ticket. No "forgot password" email. Pure cryptographic recovery through social trust.

### Privacy Architecture

- **Pseudonymous by default** — DID is public; real identity is not
- **Anonymous when needed** — ephemeral DIDs rotated regularly
- **Verified when chosen** — attach credentials to prove real-world attributes
- **Unlimited sub-identities** — professional, personal, anonymous contexts, all unlinkable

---

## Layer 2: Data

*"You don't visit data. Data belongs to you."*

### The Problem

On the Web, your data lives on servers you do not own, in formats you cannot control, governed by terms of service you did not negotiate. Platforms can delete, alter, or hold hostage anything you've created. You cannot move data between services without losing structure or history.

### Content Addressing: Data Located by What It Is

Mycelium locates data by its content, not its location. Every piece of data has a unique fingerprint — a BLAKE3 cryptographic hash of its contents. You request data by fingerprint. The network finds whoever has it and delivers it. If the data changes, the fingerprint changes. You always get exactly what you asked for.

```
Content ID (CID) = BLAKE3(content) → 32 bytes → base58-encoded
```

This means: data cannot be silently altered; duplicate data automatically deduplicates across the network; data is permanent as long as anyone has it; no single point of failure.

### Storage: Kademlia DHT

Data is stored across the Mycelium network using a Kademlia DHT — the same algorithm powering BitTorrent and IPFS, proven at scale across billions of nodes.

- Replication factor: 20 nodes per CID
- Retrieval latency: <100ms warm, <500ms cold
- Write propagation: <10 seconds network-wide

### Access Control

All access control is cryptographic — no ACL servers, no permission databases, no admin overrides:

- **Public data:** Plaintext, anyone with the CID can retrieve and verify
- **Private (single recipient):** Encrypted with recipient's X25519 public key
- **Private (group):** Random symmetric key encrypted separately for each member
- **Capability tokens:** Signed grants with specific permissions, expiry, and revocation

### Mutable Data

CIDs are immutable — perfect for permanent data. For mutable references (profiles, feeds, updating documents), Mycelium uses IPNS extended with DID integration:

```
mycel://did:mycel:7MgPQ.../profile
mycel://did:mycel:7MgPQ.../posts/latest
```

The owner signs pointer records; higher sequence numbers win conflict resolution.

### Mandatory Portability

Every Mycelium application must implement the Portability Protocol. Users can export all their data as a signed CAR (Content-Addressed Archive) at any time. Applications must accept imports from other Mycelium applications. This is not optional — it is a protocol-level requirement. Any application that refuses is not a Mycelium application.

---

## Layer 3: Compute

*"Don't trust the machine. Verify the math."*

### The Problem

When you use a web application, you trust the server completely. You cannot verify that the code running on the server is the code you were shown. You cannot verify that computation was performed correctly. The entire cloud computing industry is built on blind faith that cannot be verified.

### Verifiable Computation

Mycelium's compute layer makes computation verifiable without repeating it:

1. A program runs once, on one machine
2. It produces a result AND a cryptographic proof the result is correct
3. Anyone verifies the proof in milliseconds — without re-running the program
4. The verifier learns nothing about private inputs

### Execution Environment: WebAssembly

All Mycelium computation runs in WebAssembly (WASM) — deterministic, sandboxed, universal, near-native performance, formally verified semantics.

The Mycelium Virtual Machine (MVM) extends WASM with protocol-native host functions:

```
mycel_read(cid)              → fetch content-addressed data
mycel_write(data)            → store data, returns CID
mycel_verify_sig(did,msg,sig) → verify a DID signature
mycel_time()                 → network consensus timestamp
mycel_random()               → verifiable random number (VRF-based)
mycel_emit(event)            → emit observable event
```

### Proof System: zk-STARKs

For computations requiring verifiable correctness without trust, Mycelium uses zk-STARKs (Zero Knowledge Scalable Transparent Arguments of Knowledge):

- **Transparent** — no trusted setup ceremony required
- **Post-quantum secure** — based on hash functions, not elliptic curves
- **Scalable** — proof verification is O(log² n), extremely fast

Proof size: ~100KB constant. Verification time: <10ms.

**Example applications:**

| Use Case | Private Input | Public Output |
|----------|--------------|---------------|
| Age verification | Birthdate | Boolean: is_old_enough |
| Credit check | Financial history | Boolean: creditworthy |
| Vote counting | Encrypted votes | Final tally |

### Smart Contracts

Mycelium smart contracts are WASM programs stored at a CID with a persistent state root. Contracts execute deterministically; state transitions produce new CIDs; all history is preserved and immutable. Dispute resolution uses a bisection game — dishonest executors lose their staked tokens.

---

## Layer 4: Economic

*"The network pays its builders. The creators keep their value. The extractors have nowhere to hide."*

### The Problem

The Web created the largest wealth transfer in human history — from creators, users, and communities to platforms. You write the posts; Facebook keeps the ad revenue. You make the videos; YouTube takes 45%. You generate the data; Google sells it. This is not a bug. It is the entire business model.

### The Mycelium Network Token (MNT)

MNT is the native economic unit of the network — a utility token with one purpose: denominating and settling value exchange.

```
Supply:       Capped at 1,000,000,000 MNT
Divisibility: 10^18 base units (enables micropayments)
Issuance:     Scheduled over 20 years, decaying curve

Genesis allocation:
  40% — Node rewards (earned over 20 years)
  20% — Ecosystem fund (grants, developer incentives)
  15% — Founding contributors (4-year vest, 1-year cliff)
  15% — Protocol treasury (governed by token holders)
  10% — Initial liquidity
```

### Payment Channels: Instant Micropayments

On-chain settlement for every packet is impractical. Mycelium uses payment channels:

- Alice locks MNT in a smart contract with Bob
- Each payment is a signed state update, settled off-chain and instantly
- Either party closes the channel by submitting the latest signed state
- Networks of channels (Lightning-style) route payments across the network

### Creator Economics

Every piece of content can embed an economic policy — rules governing how value flows when it is consumed, shared, or built upon:

```json
{
  "type": "streaming",
  "rate": "0.0001 MNT/minute",
  "freeTier": "60 seconds",
  "splitRecipients": [
    { "creator": 85% },
    { "collaborator": 10% },
    { "protocol": 5% }
  ],
  "derivativePolicy": {
    "allowed": true,
    "royalty": "10% of derivative revenue"
  }
}
```

Payments flow directly to creators in real time. No platform intermediary. No 45% cut.

### Attention Markets

Your attention is currently sold without your consent. Mycelium inverts this: users publish an attention policy — opt-in advertising categories, minimum bid, data constraints. Advertisers bid for attention. Payment flows directly to the user. Zero behavioral data leaves the device without explicit consent.

### Public Goods Funding: Quadratic Funding

Protocol development, documentation, research, and education generate no direct revenue but make the network valuable. Mycelium funds them via Quadratic Funding:

- Community members donate to projects they value
- Protocol treasury matches donations quadratically — small donations from many people beat large donations from few
- Funding is proportional to number of supporters, not wealth

### Governance

Mycelium is governed by its participants — not by a company, a foundation, or a core team.

- **Token-weighted voting** for protocol parameter changes
- **Node supermajority veto** — any change requires >2/3 of active nodes to not veto
- **7-day time-lock** on all governance decisions
- **Immutable core** — four things can never be changed by any vote: the four founding principles, the maximum token supply, the free tier guarantee, the portability requirement

### Anti-Extraction Rules (Protocol-Enforced)

1. Identity is free to create and maintain — no one can charge for DID resolution
2. Data export is mandatory and free — applications cannot hold data hostage
3. Applications cannot insert themselves between creator and payment
4. No behavioral data collection without explicit opt-in
5. No single entity may control >10% of network routing capacity
6. No single entity may hold >5% of voting power

---

## Layer 5: Interface

*"The browser was built for documents. We are building for minds."*

### The Problem

The browser is 35 years old. It was designed to display academic documents with hyperlinks. Every design decision in today's interfaces — the infinite scroll, the notification badge, the algorithmic feed, the like button — was made to maximize engagement metrics, not human flourishing. The interface layer of the Web is not neutral. It is a machine for capturing and monetizing attention.

### Three Founding Principles

**Agent-first, not app-first.** You have one persistent AI agent that acts on your behalf across the entire network. You don't manage apps — your agent manages them for you.

**Language and context, not URLs and clicks.** You say what you want. The network delivers it. The concept of "visiting a website" becomes as archaic as dialing a phone number from memory.

**The interface serves you, not the platform.** There is no algorithmic feed. There is no engagement optimization. The interface is a tool you wield.

### The Mycelium Client

Open source, auditable, available on every platform. No telemetry. No analytics. No reporting to any server. Source code is public and forkable.

- **Desktop:** Linux, macOS, Windows (Rust + Tauri)
- **Mobile:** iOS, Android (Rust core + native UI)
- **Browser:** Progressive Web App (WASM core)
- **Embedded:** Lightweight Rust binary for constrained devices

### The Personal AI Agent (PAA)

Every user has a Personal AI Agent — a persistent, private AI that acts exclusively on their behalf:

- **Local model (3–7B parameters):** Runs on-device, handles routine tasks, processes sensitive data without network calls, works offline
- **Network model:** Larger model accessed via Mycelium compute layer, ZK-protected by default
- **Agent memory:** Stored in user's sovereign data store, encrypted to user's key, persistent across devices, fully readable and editable by user

Agent capabilities: communication, information synthesis, creation, commerce, automation, and advocacy — representing user preferences to other agents and services.

### Agent Communication Protocol (ACP)

Agents communicate using a structured protocol that includes explicit privacy constraints:

```json
{
  "intent": "book_table",
  "parameters": { "date": "...", "budget_max": "50 MNT" },
  "constraints": {
    "data_retention": "none",
    "purpose_limitation": "booking_only",
    "payment_authorization": "50 MNT max"
  }
}
```

All agent interactions are cryptographically signed, privacy-constrained by the requester, auditable by the user, and compensated automatically via payment channels.

### The Information Diet

The algorithmic feed is replaced by a user-controlled information diet — a set of rules the user defines and owns:

- Sources with weights and filters
- Minimum reading time thresholds (no hot takes)
- Source requirements (no unsourced claims)
- Diversity bonuses (content that challenges views gets boosted)
- Daily time limits enforced by the client, not requestable by apps
- User-chosen and auditable open-source algorithm

### Context Switching

Users have multiple contexts — professional, personal, pseudonymous, anonymous. One tap to switch. No data crosses context boundaries without explicit permission. Impossible for any service to link contexts without user consent.

### Prohibited Interface Patterns

Any application violating these patterns is delisted:

**Attention manipulation:** infinite scroll without limits, variable reward loops, notification spam, artificially inflated metrics.

**Consent violations:** pre-checked boxes, dark pattern opt-outs, consent bundling, moving targets.

**Economic manipulation:** hidden fees, subscription traps, artificial scarcity, behavioral price discrimination.

### Accessibility: Universal by Design

- Full screen reader support
- Keyboard navigation for all functions
- High contrast, large text, dyslexia-friendly modes
- Available in all UN official languages at launch
- Lite client: <10MB install, works on 512MB RAM, <0.5W average power
- Text-only mode: <1KB/page, works on 2G connections

---

# Part III: The Path Forward

## 3.1 The Cold Start Problem

Every network faces the same challenge: it has no value until it has users, and it has no users until it has value.

We solve this by being so undeniably better for a specific group of people that they cannot imagine going back. The first million users will come from those who have the most to gain:

- Creators who are currently exploited by platform economics
- Dissidents and journalists who cannot operate freely under current infrastructure
- Developers who want to build without asking permission
- The three billion people currently excluded from the digital economy

We do not need to convince everyone. We need to convince the people who need this most. They will convince everyone else.

## 3.2 The Five Founding Tribes

### Tribe 1 — The Deplatformed (200 people)

Journalists, activists, artists, and community organizers who have been banned, demonetized, or throttled by platforms for content that was legal and legitimate. They don't need to be convinced the problem is real. They lived it.

**Reach them through:** Substack, Nostr, Locals.com, Committee to Protect Journalists, EFF network.

**The story:** *"They deleted your account. They kept your audience. They kept your data. We are building the network where that is mathematically impossible."*

### Tribe 2 — The Builders (300 people)

Ex-Google, ex-Meta, ex-Twitter engineers who know exactly how the surveillance machine works because they built parts of it. They are waiting for a project serious enough to deserve their best work.

**Reach them through:** Hacker News, IPFS/Ethereum/Nostr developer communities, IETF working groups, academic cryptography (IACR).

**The story:** *"You've spent your career making surveillance capitalism more efficient. Here are six open technical problems that, if solved, make a censorship-proof, user-owned internet possible."*

### Tribe 3 — The Economically Excluded (200 people)

Developers and entrepreneurs in Nigeria, India, Argentina, Iran, and Indonesia — locked out of the global digital economy by payment infrastructure, geographic restrictions, and government internet controls.

**Reach them through:** Andela alumni network, Nigerian crypto communities (#1 crypto adoption per capita globally), Latin America Bitcoin communities, Access Now network.

**The story:** *"The global internet was built for the West and tolerates you. Mycelium is built for everyone and cannot exclude you."*

### Tribe 4 — The Academics (150 people)

Researchers in distributed systems, cryptography, and internet governance who have spent careers studying why the Web went wrong. Many have published papers that describe the exact problems Mycelium solves.

**Reach them through:** MIT CSAIL, Stanford InfoLab, Oxford Internet Institute, Berkman Klein Center, USENIX Security, IEEE S&P.

**The story:** *"You've published the theory. Here is the implementation. The hardest problems are left unsolved on purpose — because we want you to solve them."*

### Tribe 5 — The Principled Investors (150 people)

Not venture capitalists optimizing for 10x returns. Investors who have demonstrated, through their actual behavior, that they care about long-term infrastructure and technological sovereignty.

**Reach them through:** Protocol Labs investors, Omidyar Network, Open Society Foundations, Mozilla Foundation, Shuttleworth Foundation.

**The story:** *"Every previous attempt at this failed because of bad incentive design or founders who sold out. We have designed those failure modes out of the protocol itself. We are not asking you to trust us — we are asking you to verify the code."*

## 3.3 The Recruitment Sequence

Order matters. Each tribe unlocks the next.

| Months | Tribe | Why This Order |
|--------|-------|----------------|
| 1–2 | Builders | Technical credibility is the foundation. Without engineers, specs are just words. |
| 2–3 | Academics | Academic validation gives credibility to builders and investors. |
| 3–4 | Deplatformed Creators | They have audiences. When they tell their story about Mycelium, it reaches millions. |
| 4–5 | Economically Excluded | They stress-test the system in conditions the West never encounters. |
| 5–6 | Principled Investors | Approach after you have builders, researchers, creators, and global nodes. |

## 3.4 The Five Phases

**Phase 1 — The Vision:** This document. The idea that spreads on its own because it is true and necessary.

**Phase 2 — The Protocol:** A technical specification for each layer. Open, forkable, owned by no one.

**Phase 3 — The Prototype:** A working implementation that demonstrates what the Web literally cannot do. Something a developer can run in ten minutes and immediately understand why this changes everything. The identity layer is the right place to start.

**Phase 4 — The Movement:** A founding community of researchers, builders, and advocates. A governance structure. A name that becomes a rallying point.

**Phase 5 — The Ecosystem:** Applications, tools, businesses, and institutions built on the new network. A self-sustaining economy that rewards participation and punishes extraction.

## 3.5 The First 100 Days

**Week 1:** Publish founding document. Post specs to Hacker News. Open GitHub repository. Register mycelium.network.

**Weeks 2–3:** Email 50 targeted researchers whose papers we cite. Post to relevant communities. Reach out personally to 10 ex-Big Tech engineers.

**Week 4:** Launch mycelium.network landing page. First community call, open to anyone, recorded and published.

**Month 2:** Submit to USENIX or IEEE S&P. First 10 founding contributors committed. Translated versions in Portuguese, Spanish, Swahili.

**Month 3:** First working prototype of identity layer on GitHub. "Build with us" post. First regional community call in Africa/Latin America.

**Month 4–6:** First grant application. First external contributor commits to codebase. First node running outside founding team. 1,000 people who know what Mycelium is and want it to exist.

---

# Part IV: Open Questions

These questions are unresolved. They are not weaknesses — they are invitations. The community that forms around Mycelium will answer them.

**Identity Layer**
- How do we make key rotation simple enough for non-technical users?
- How does a new user with no existing Mycelium contacts find initial guardians?
- Should Mycelium support human-readable names (e.g., @alice.mycel)? How do we prevent squatting without centralization?

**Data Layer**
- How do we price storage to prevent spam while keeping access free for legitimate users?
- How do we handle legitimate deletion requests (GDPR, abuse content) in an immutable system?
- How do we enable discovery of public content without a centralized search index?

**Compute Layer**
- What is the acceptable latency threshold for ZK proof generation in user-facing applications?
- What is the roadmap for verifiable AI inference?

**Economic Layer**
- How do we distribute initial tokens fairly without enabling speculative capture by early insiders?
- Should Mycelium have a native stablecoin? Algorithmic or collateralized?

**Interface Layer**
- How does a user verify their AI agent is acting in their interest?
- How do communities set and enforce their own content standards without creating censorship infrastructure?
- What does zero-to-Mycelium look like in under 2 minutes?

**Physical Layer**
- How do we bootstrap the token economy without creating a speculative bubble?
- What is the legal strategy for regions with restrictive radio spectrum policy?

---

# Part V: An Invitation

We are not building this for profit. We are not building it for power. We are building it because the alternative — allowing the current trajectory to continue — is not acceptable.

The Web was the greatest equalizing force in human history. And then it was captured.

We are building what comes next. Something designed, from the first principle to the last protocol, around the simple idea that networks exist to serve people — all people — not the other way around.

If you believe this is necessary, you are already part of it.

The network grows when you participate.

---

*This document is a living draft. It belongs to no one. It can be forked, improved, criticized, and extended by anyone. That is the point.*

*Mycelium Whitepaper v0.1 — May 2026*

*"The network beneath everything."*
