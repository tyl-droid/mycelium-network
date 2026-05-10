# Mycelium — Layer 0: Physical Network
## Technical Specification v0.1

*"The network is everywhere because everyone is the network."*

---

## Part I — The Concepts

### The Problem With Physical Infrastructure Today

The internet runs on cables, data centers, and radio towers owned by a small number of telecommunications corporations and governments. This infrastructure is the foundation of all digital communication — and it is completely centralized.

The consequences are not theoretical:
- Governments disconnect entire populations with a phone call to an ISP
- Corporations throttle, surveil, and monetize every packet you send
- Three billion people remain unconnected because access is unprofitable to provide
- Natural disasters or targeted attacks can isolate entire regions
- The "open" internet runs on infrastructure designed for surveillance and control

The Web's openness at the application layer means nothing if the physical layer can be switched off.

### A Network That Owns Itself

Mycelium's physical layer is a **global incentivized mesh** — a network where:

- Every device is a potential node
- Every node earns for the traffic it carries
- No single entity owns the infrastructure
- The network expands automatically wherever there are participants
- Censorship requires physically destroying every device — which is impossible at scale

The mesh is not a utopian fantasy. LoRa, WiFi, Bluetooth mesh, and 5G small cells already exist. What has been missing is the **economic layer** — the incentive for ordinary people to run nodes and carry traffic. Mycelium provides that layer.

### The Incentive Inversion

Today, you pay a corporation for internet access. The corporation profits. You get connectivity.

On Mycelium, **you are paid for providing connectivity**. You run a node. You carry traffic for your neighbors. The network pays you in proportion to the value you contribute. You get connectivity as a side effect of providing it.

This inverts the economics of internet access. The network becomes a commons that pays its contributors rather than a service that extracts from its customers.

---

## Part II — The Technical Specification

### 0.1 Network Topology

Mycelium physical nodes operate in three tiers:

```
Tier 1 — Backbone Nodes
  Hardware:     Dedicated servers or high-end machines
  Connectivity: Multiple high-bandwidth fiber connections
  Role:         Long-distance routing, DHT anchoring, high-throughput relay
  Reward:       Highest tier — rewarded for bandwidth and uptime
  Example:      A server in a data center running 24/7

Tier 2 — Relay Nodes  
  Hardware:     Raspberry Pi class or better
  Connectivity: Home broadband, 4G/5G, fixed wireless
  Role:         Regional routing, local DHT participation, last-mile relay
  Reward:       Mid tier — rewarded for uptime and local coverage
  Example:      A device plugged into home router, always on

Tier 3 — Edge Nodes
  Hardware:     Smartphone, laptop, IoT device
  Connectivity: WiFi, Bluetooth, LoRa, intermittent
  Role:         Local mesh extension, opportunistic routing, coverage gaps
  Reward:       Base tier — rewarded for data carried while online
  Example:      Your phone, participating when on WiFi or charging
```

### 0.2 Transport Protocols

Mycelium operates over multiple physical transports simultaneously, choosing the best available path:

```
Transport stack (priority order):

1. TCP/IP (existing internet)
   Use: Primary backbone transport
   Latency: 1–100ms
   Bandwidth: Up to link speed
   Coverage: 4B+ existing internet users

2. UDP/QUIC
   Use: Low-latency, multiplexed streams over IP
   Latency: < 50ms
   Bandwidth: Near line rate
   Coverage: Same as TCP/IP

3. WiFi Mesh (802.11s)
   Use: Local area mesh without infrastructure
   Range: 100–300m per hop, multi-hop capable
   Latency: 5–20ms per hop
   Bandwidth: 10–100 Mbps
   Coverage: Urban density areas

4. Bluetooth Mesh (BT 5.x)
   Use: Ultra-short range, very low power
   Range: 10–100m per hop
   Latency: 10–50ms
   Bandwidth: 1–2 Mbps
   Coverage: Indoor, dense environments

5. LoRa / LoRaWAN
   Use: Long-range, low-bandwidth, low-power
   Range: 2–15km per hop (line of sight)
   Latency: 1–5 seconds
   Bandwidth: 0.3–50 Kbps
   Coverage: Rural, remote, disaster scenarios
   Note: Identity and small data only at this tier

6. Satellite (Starlink / future open alternatives)
   Use: Remote areas with no ground infrastructure
   Latency: 20–40ms (LEO)
   Bandwidth: 50–200 Mbps
   Coverage: Global
```

**Path selection algorithm:**
```
For each packet:
  1. Score available transports: latency × bandwidth × cost × reliability
  2. Select optimal transport for packet type
     (large data → WiFi/IP, small urgent → BT/LoRa, remote → satellite)
  3. Fall back automatically on path failure
  4. Multi-path: split large transfers across multiple transports
```

### 0.3 Routing Protocol

Mycelium routing is based on **Babel** — a loop-free distance-vector routing protocol designed for mesh networks — extended with Mycelium-specific incentive hooks.

```
Routing table entry:
  {
    "destination": "NodeID",
    "nextHop": "NodeID",
    "metric": 847,          // composite: latency + loss + cost
    "feasibilityDistance": 712,
    "routeExpiry": 300,     // seconds
    "earnedPerPacket": 0.0001  // token micropayment per packet routed
  }

Route announcement:
  Nodes broadcast capabilities and pricing every 30 seconds
  Routes propagate with exponential backoff
  Stale routes expire automatically

Incentive integration:
  Each packet carries a micropayment commitment
  Payment settled in batch every 60 seconds
  Non-paying packets deprioritized (not dropped — Mycelium is not pay-to-speak)
  Free tier: 1MB/day per node, no payment required
```

### 0.4 Node Identity and Reputation

Every physical node has a **Node DID** — a Mycelium identity for the node itself (separate from its operator's identity).

```
Node DID document includes:
  - Node public key
  - Operator DID (optional, for accountability)
  - Capabilities: { transports, bandwidth, uptime_history, location_hint }
  - Reputation score: composite of uptime, correct routing, honest metering
  - Stake: tokens locked as collateral for honest behavior

Reputation scoring:
  Uptime:          % of committed hours actually online
  Routing honesty: % of packets correctly routed (verified by receipts)
  Metering honesty: Bandwidth reported vs. independently measured
  History length:   Longer history = higher trust weight
  
  Score = weighted_average(uptime, routing, metering) × log(history_days)
  New nodes: start at minimum reputation, earn trust over time
```

### 0.5 Bandwidth Metering and Proof

The critical challenge for incentivized routing: **how do you prove you carried traffic without a trusted third party?**

Mycelium uses **probabilistic auditing with cryptographic receipts**:

```
Per-packet receipt system:
  1. Sender generates packet with embedded payment nonce
  2. Each relay node signs a receipt: { packet_hash, relay_DID, timestamp }
  3. Receipts form a chain: sender → relay1 → relay2 → destination
  4. Destination returns signed delivery confirmation to sender
  5. Sender submits receipt chain to settlement contract

Probabilistic auditing:
  Not every packet is audited (too expensive)
  Random 1% of packets trigger full audit
  Full audit: verify complete receipt chain on-chain
  Cheating detection: if caught, slash entire stake
  Expected value of cheating: negative (risk >> reward)

Metering disputes:
  If sender claims non-delivery, relay claims delivery:
    → Both submit receipts
    → Network compares: cryptographic evidence determines winner
    → Loser's stake partially slashed
```

### 0.6 Incentive Token Economics

The physical network is sustained by the **Mycelium Network Token (MNT)** — earned by nodes for carrying traffic and spent by users for connectivity.

```
Token flow:

  Users/applications → pay MNT for bandwidth
        ↓
  Routing nodes → earn MNT for packets carried
        ↓
  Node operators → convert MNT to value (exchange, services, goods)

Token issuance:
  Base issuance: fixed schedule, decays over time (like Bitcoin)
  Coverage bonus: extra tokens for nodes in underserved areas
  Uptime bonus: extra tokens for high-reliability nodes
  
Price discovery:
  Bandwidth market: nodes set ask prices, senders set bid prices
  Automatic matching via distributed order book
  Base fee burns small amount per packet (anti-spam, deflationary pressure)

Free tier:
  Every node provides 1MB/day free routing to all other nodes
  Ensures network remains functional for zero-balance users
  Prevents pure pay-to-access dynamics
  Emergency override: crisis mode disables all fees during declared emergencies
```

### 0.7 Coverage Expansion Incentives

Standard market incentives underserve rural and low-income areas because the revenue doesn't justify the cost. Mycelium corrects this with **coverage bounties**:

```
Coverage bounty system:
  1. Network governance identifies underserved areas (no nodes within 10km)
  2. Governance votes to allocate bounty pool for that area
  3. First node to establish reliable coverage in the area claims bounty
  4. Bounty vests over 12 months (node must maintain coverage)
  5. Additional nodes in same area share ongoing coverage subsidy

Coverage measurement:
  GPS coordinates + RF signal reports from mobile nodes passing through
  Independent verification by multiple passing nodes
  Governance can audit via satellite imagery + signal reports

Target: 90% of Earth's land surface covered within 10 years
Current internet coverage: ~60% of land surface, ~55% of population
```

### 0.8 Network Resilience

Mycelium is designed to survive adversarial conditions:

```
Adversarial scenarios and responses:

Scenario: Government orders ISPs to block Mycelium
Response: Traffic steganography — Mycelium packets indistinguishable
          from HTTPS traffic at the IP layer

Scenario: Government seizes backbone nodes in a region
Response: Automatic re-routing through remaining nodes + LoRa fallback
          Local mesh continues operating independently

Scenario: Internet infrastructure destroyed (disaster, war)
Response: LoRa mesh + WiFi mesh sustain local communication
          Satellite nodes reconnect region to global network
          Store-and-forward mode: messages queue until connectivity restores

Scenario: Large-scale Sybil attack (fake nodes)
Response: Stake requirement + reputation history makes Sybil attacks
          economically prohibitive at scale

Scenario: Eclipse attack (surround a node with malicious peers)
Response: Cryptographic routing receipts expose malicious routing
          Peer diversity requirements in routing table construction
```

### 0.9 Hardware Reference Designs

To lower the barrier to node participation, Mycelium maintains open hardware reference designs:

```
Reference Design 1 — Urban Relay Node (~$50)
  SoC:        Raspberry Pi Zero 2W or equivalent
  Storage:    32GB microSD
  WiFi:       Built-in 802.11n + USB WiFi adapter (mesh)
  Power:      5W USB-C
  Enclosure:  3D-printable weatherproof case
  Setup time: < 30 minutes from unboxing

Reference Design 2 — Rural LoRa Node (~$30)
  SoC:        ESP32 or equivalent
  Radio:      LoRa SX1276 module
  Antenna:    Simple dipole (DIY-buildable)
  Power:      Solar panel + LiPo battery (off-grid capable)
  Enclosure:  Weatherproof ABS box
  Setup time: < 2 hours including antenna installation

Reference Design 3 — Backbone Node (~$200)
  SoC:        ARM server board or repurposed x86
  Storage:    1TB SSD
  Network:    Gigabit ethernet + WiFi 6
  Power:      25–50W
  Hosting:    Home, office, or colocation
  Setup time: < 1 hour
```

All designs are fully open source, manufacturable locally, and use only commoditized components available globally.

---

## Part III — What This Enables

- **Unstoppable connectivity** — no single entity can shut down the network
- **Universal access** — economic incentives drive coverage to every corner of Earth
- **User-owned infrastructure** — the network belongs to its participants, not corporations
- **Resilient communication** — survives disasters, conflicts, and authoritarian shutdown attempts
- **Economic inclusion** — running a node is a source of income, not just a cost

---

## Open Questions (v0.1)

1. **Token launch** — how do we bootstrap the token economy without creating a speculative bubble that attracts bad actors before the network is useful?
2. **Regulatory compliance** — how do node operators handle legal requirements around traffic they carry but cannot read?
3. **Radio spectrum** — LoRa operates in unlicensed spectrum globally, but regulations vary. What is the legal strategy for regions with restrictive spectrum policy?
4. **Hardware supply chain** — how do we ensure reference hardware remains manufacturable in regions with import restrictions?
5. **Power consumption** — LoRa nodes can run on solar indefinitely. WiFi mesh nodes require consistent power. What is the energy strategy for areas with unreliable electricity?

---

*Mycelium Physical Network Spec v0.1 — May 2026*
