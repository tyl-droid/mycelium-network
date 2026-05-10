# Mycelium — Layer 4: Economic
## Technical Specification v0.1

*"The network pays its builders. The creators keep their value. The extractors have nowhere to hide."*

---

## Part I — The Concepts

### The Problem With Web Economics Today

The Web created the largest wealth transfer in human history — from creators, users, and communities to platforms.

You write the posts. Facebook keeps the ad revenue.
You make the videos. YouTube takes 45%.
You build the audience. Twitter owns the relationship.
You generate the data. Google sells it.

This is not a bug. It is the entire business model. Platforms insert themselves between creators and audiences, extract maximum value, and use network lock-in to make leaving impossible.

The result: a handful of companies have accumulated more wealth and power than most nation-states, built entirely on value created by billions of people who received almost nothing in return.

### Value Should Flow to Its Source

Mycelium's economic layer is built on one principle: **value flows to whoever creates it**.

- If you run a node, you earn for the connectivity you provide
- If you create content, you earn when it is consumed
- If you build an application, you earn when it creates value
- If you contribute to the protocol, you earn as the protocol grows
- If you are a user, you own your attention and can choose to monetize it

No platform extracts a rent for existing in the middle. The protocol facilitates exchange. It does not tax it.

### Native Money — Not an Add-On

On the Web, payments are an afterthought. You need a bank account, a payment processor, a merchant agreement, and you pay 2–3% to Visa for the privilege of moving numbers between databases.

On Mycelium, **money is a native protocol primitive** — as fundamental as data or identity. Payments are instant, global, final, and cost fractions of a cent. There is no payment processor. There is no merchant account. There is no geographic restriction. Value moves as freely as information.

---

## Part II — The Technical Specification

### 4.1 The Mycelium Network Token (MNT)

MNT is the native economic unit of the Mycelium network. It is not a speculative asset. It is a utility token with a precisely defined role: **denominating and settling value exchange within the network**.

```
Token properties:
  Name:         Mycelium Network Token
  Symbol:       MNT
  Type:         Utility token, not a security
  Divisibility: 10^18 base units (like ETH — enables micropayments)
  Supply:       Capped at 1,000,000,000 MNT (1 billion)
  Issuance:     Scheduled emissions over 20 years, decaying curve

Issuance schedule:
  Year 1–4:    50% of supply (network bootstrapping)
  Year 5–8:    25% of supply
  Year 9–12:   12.5% of supply
  Year 13–20:  12.5% of supply (tail emissions)
  
  Rationale: Front-load incentives to bootstrap the network.
             Tail emissions ensure perpetual node incentives.

Allocation at genesis:
  40% — Node rewards (earned over 20 years by network participants)
  20% — Ecosystem fund (grants, developer incentives, public goods)
  15% — Founding contributors (4-year vest, 1-year cliff)
  15% — Protocol treasury (governed by token holders)
  10% — Initial liquidity and exchange listings
```

### 4.2 Payment Channels — Instant Micropayments

On-chain settlement for every packet, every content view, or every API call is impractical — too slow, too expensive. Mycelium uses **payment channels** for real-time micropayments.

```
Payment channel lifecycle:

  Open:
    Alice locks 100 MNT in a smart contract with Bob
    Contract records: { alice: DID, bob: DID, balance_alice: 100, balance_bob: 0 }

  Transact (off-chain, instant):
    Each payment = signed state update
    Alice pays Bob 0.001 MNT:
      new_state = { balance_alice: 99.999, balance_bob: 0.001, nonce: 1 }
      alice_signature = sign(new_state, alice_private_key)
    Bob accepts: both hold latest signed state
    1000 micropayments = 1000 state updates, zero on-chain transactions

  Close:
    Either party submits latest signed state to contract
    Contract pays out balances, releases locked funds
    Dispute window: 24 hours (Bob can submit higher-nonce state if Alice cheats)

Channel networks (routing payments):
    Alice → Bob → Carol (Alice pays Carol via Bob)
    Hashed Timelock Contracts (HTLCs) ensure atomicity
    Payment either completes fully or reverts fully — no stuck funds
    Same architecture as Lightning Network, proven at scale
```

### 4.3 Creator Economics

Every piece of content on Mycelium can have an **economic policy** — a set of rules governing how value flows when it is consumed, shared, or built upon.

```
Content economic policy (embedded in content metadata):

  {
    "contentCID": "Qm...",
    "creator": "did:mycel:creator...",
    "policy": {
      "type": "streaming",            // pay-per-view, streaming, subscription, free
      "rate": "0.0001 MNT/minute",    // rate for streaming content
      "freeTier": "60 seconds",       // first 60s free
      "splitRecipients": [
        { "did": "did:mycel:creator...",     "share": 0.85 },
        { "did": "did:mycel:collaborator...", "share": 0.10 },
        { "did": "did:mycel:protocol...",     "share": 0.05 }
      ],
      "derivativePolicy": {
        "allowed": true,
        "royalty": 0.10,              // 10% of derivative revenue back to original
        "attribution": "required"
      }
    }
  }

Payment flow:
  1. User requests content
  2. Client reads economic policy from content metadata
  3. Client opens/uses payment channel to content node
  4. Streaming payments flow as content is consumed
  5. Smart contract splits payments per policy in real time
  6. Creator receives payments directly — no platform intermediary

Platform economics:
  Applications built on Mycelium may charge for their services
  They may NOT insert themselves between creator and audience
  The protocol enforces creator payment policies at the data layer
  Platforms compete on UX, curation, and discovery — not on extraction
```

### 4.4 Attention Markets

Your attention is currently sold by platforms without your consent or compensation. Mycelium inverts this.

```
Opt-in attention economy:

  User publishes an attention policy in their DID document:
  {
    "attentionPolicy": {
      "advertisingOptIn": false,        // default: off
      "researchOptIn": true,
      "researchRate": "1 MNT/hour",
      "dataCategories": ["technology", "science"],  // topics I'll engage with for pay
      "minimumBid": "0.5 MNT/hour"
    }
  }

  Advertisers/researchers bid for attention via a decentralized auction:
    1. Advertiser specifies: target criteria, bid, content
    2. Users matching criteria receive bid offers
    3. User accepts or rejects — no dark patterns, no defaults
    4. Payment flows directly to user upon verified engagement
    5. Zero data leaves user's device without explicit consent

  Privacy guarantee:
    Targeting criteria matched locally (on-device)
    Advertiser learns: "my ad was shown to someone matching these criteria"
    Advertiser does NOT learn: who they are, where they are, what else they do
```

### 4.5 Decentralized Exchange (DEX)

MNT must be exchangeable for other currencies — fiat, other tokens, goods, services. Mycelium includes a native **Automated Market Maker (AMM)** DEX.

```
AMM design (Uniswap v3 style, constant product):

  Liquidity pools: MNT/stablecoin, MNT/BTC, MNT/ETH
  
  Pricing formula:  x × y = k
    x = MNT reserves, y = paired asset reserves, k = constant
  
  Liquidity providers:
    Deposit token pairs into pools
    Earn 0.3% of all trades in their pool
    Receive LP tokens representing pool share
    
  Price oracle:
    Time-weighted average price (TWAP) over 30 minutes
    Manipulation-resistant (requires sustained capital)
    Used by all on-chain contracts needing price data

Fiat on/off ramps:
  P2P marketplace: users trade MNT for local currency directly
  Escrow contract: holds MNT until fiat payment confirmed by both parties
  Dispute resolution: community arbiters with staked reputation
  No KYC at protocol level: compliance handled at application layer
```

### 4.6 Public Goods Funding

Some of the most valuable things in any network — core protocol development, documentation, research, education — generate no direct revenue. The Web has no mechanism to fund them. Mycelium does.

```
Quadratic Funding (QF) for public goods:

  Mechanism (Gitcoin-proven):
    1. Community members donate to projects they value
    2. Protocol treasury matches donations quadratically:
       matching = (√contribution1 + √contribution2 + ...)²
    3. Small donations from many people beat large donations from few
    4. Result: funding proportional to number of supporters, not wealth

  Funded categories:
    - Core protocol development
    - Reference implementations
    - Security audits
    - Developer tooling and documentation
    - Education and onboarding
    - Coverage expansion in underserved regions
    - Research

  Funding rounds:
    Quarterly, governed by token holders
    Treasury allocation: 5% of annual token issuance
    Minimum round size: 1,000,000 MNT
```

### 4.7 Governance

Mycelium is governed by its participants — not by a company, a foundation, or a core team.

```
Governance structure:

  Token-weighted voting (base layer):
    1 MNT = 1 vote on protocol parameter changes
    Quadratic voting available for community decisions
    
  Veto by node supermajority:
    Any change requires > 2/3 of active nodes to not veto
    Prevents token-wealthy minority from overriding infrastructure operators
    
  Time-locked execution:
    All governance decisions have 7-day delay before execution
    Allows community to exit or prepare before changes take effect
    
  Immutable core:
    Four items can NEVER be changed by governance:
    1. The four founding principles (Ownership, Freedom, Truth, Equality)
    2. The maximum token supply (1 billion MNT)
    3. The free tier guarantee (1MB/day for all nodes)
    4. The portability requirement (all apps must support data export)

Proposal types:
  Parameter change:   Requires 10,000 MNT stake + simple majority
  Protocol upgrade:   Requires 100,000 MNT stake + 2/3 supermajority + node approval
  Treasury spend:     Requires 50,000 MNT stake + simple majority + 14-day delay
  Emergency action:   Requires 5-of-9 emergency council signatures (council elected annually)
```

### 4.8 Anti-Extraction Mechanisms

The economic layer is explicitly designed to prevent the extractive dynamics that captured the Web.

```
Structural anti-extraction rules (protocol-enforced):

  1. No rent-seeking on identity
     Identity is free to create and maintain
     No one can charge for DID resolution
     
  2. No data hostage
     Applications cannot charge for data export
     Portability is mandatory and free
     
  3. No payment intermediaries
     Applications cannot insert themselves between creator and payment
     Creator economic policies are enforced by the protocol, not the app
     
  4. No attention harvesting without consent
     No application may collect behavioral data without explicit opt-in
     Violation: application delisted from official discovery layer
     
  5. No monopoly on routing
     No single entity may control > 10% of network routing capacity
     Enforced by node diversity requirements in routing protocol
     
  6. No governance capture
     No single entity may hold > 5% of voting power
     Delegated voting with automatic fragmentation above threshold
```

---

## Part III — What This Enables

- **Creator sovereignty** — make a living from your work without platform permission
- **Universal financial access** — anyone with a Mycelium node has access to global financial infrastructure
- **Micropayment everything** — pay for exactly what you use, earn for exactly what you provide
- **Self-sustaining public goods** — the things that make the network valuable get funded
- **Democratic governance** — the network evolves by consensus, not by corporate decision
- **Economic inclusion** — running a node in a developing economy is a real income source

---

## Open Questions (v0.1)

1. **Token launch mechanics** — how do we distribute initial tokens fairly without enabling speculative capture by early insiders?
2. **Stablecoin integration** — should Mycelium have a native stablecoin, and if so, algorithmic or collateralized?
3. **Cross-chain bridges** — how do we interoperate with Ethereum, Bitcoin, and other networks without introducing centralization?
4. **Sybil resistance in governance** — one-person-one-vote is better than one-token-one-vote but harder to implement. What is the right balance?
5. **Creator onboarding** — how do we make the economic layer simple enough for a creator with no crypto experience to earn their first MNT?

---

*Mycelium Economic Spec v0.1 — May 2026*
