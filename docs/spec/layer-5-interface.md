# Mycelium — Layer 5: Interface
## Technical Specification v0.1

*"The browser was built for documents. We are building for minds."*

---

## Part I — The Concepts

### The Problem With Interfaces Today

The browser is 35 years old. It was designed to display academic documents with hyperlinks. Everything built on top of it — apps, social networks, e-commerce, communication — is a workaround for a fundamentally document-centric metaphor.

We navigate to information. We scroll through feeds optimized for addiction. We manage dozens of apps that don't talk to each other. We repeat ourselves constantly because nothing remembers. We are buried under notifications, dark patterns, and interfaces designed to serve the platform's goals — not ours.

The interface layer of the Web is not neutral. It is a machine for capturing and monetizing attention. Every design decision — the infinite scroll, the notification badge, the algorithmic feed, the like button — was made to maximize engagement metrics, not human flourishing.

### A New Paradigm

Mycelium's interface layer is built on three principles that invert the current model:

**1. Agent-first, not app-first**
You have one persistent AI agent that acts on your behalf across the entire network. You don't manage apps — your agent manages them for you. You express intent; your agent executes it.

**2. You navigate the network through language and context, not URLs and clicks**
The primary interface is conversational and contextual. You say what you want. The network delivers it. The concept of "visiting a website" becomes as archaic as dialing a phone number from memory.

**3. The interface serves you, not the platform**
There is no algorithmic feed. There is no engagement optimization. The interface is a tool you wield — not an environment that manipulates you.

### What Changes

| Today | Mycelium |
|-------|----------|
| Dozens of apps | One agent, many capabilities |
| Navigate to content | Content finds you by preference |
| Passwords and logins | Cryptographic identity, one key |
| Platform owns your feed | You define your information diet |
| Dark patterns everywhere | Interface is open source, auditable |
| Notifications own your attention | You decide what reaches you |
| Search = Google | Search = query your sovereign data + network |
| Copy-paste between apps | Everything interoperates natively |

---

## Part II — The Technical Specification

### 5.1 The Mycelium Client

The Mycelium Client is the reference implementation of the interface layer — an open source, auditable application available on every platform.

```
Client responsibilities:
  - Manage user's private keys (never leave the device)
  - Resolve DIDs and content CIDs
  - Run the personal AI agent (local model + network model)
  - Render the universal content layer
  - Manage payment channels
  - Sync data across user's devices
  - Provide the extensibility API for third-party interfaces

Client platforms:
  Desktop:  Linux, macOS, Windows (Rust + Tauri)
  Mobile:   iOS, Android (Rust core + native UI)
  Browser:  Progressive Web App (WASM core)
  Embedded: Lightweight Rust binary for constrained devices
  CLI:      Full-featured command line interface

Core principle:
  The client is a tool owned by the user.
  It has no telemetry. No analytics. No reporting to any server.
  Its source code is public, auditable, and forkable.
  Users may replace any component.
```

### 5.2 The Personal AI Agent

Every Mycelium user has a **Personal AI Agent (PAA)** — a persistent, private AI system that acts exclusively on their behalf.

```
Agent architecture:

  Local model:
    Small language model (3–7B parameters) running on-device
    Handles: intent parsing, routine tasks, private reasoning
    Privacy: processes sensitive data without network calls
    Always available: works offline

  Network model:
    Larger model accessed via Mycelium compute layer
    Handles: complex reasoning, creative tasks, knowledge retrieval
    Privacy: requests are zero-knowledge by default
    Payment: micropayment per inference via payment channels

  Agent memory:
    Stored in user's sovereign data store (Layer 2)
    Encrypted to user's key — agent provider cannot read it
    Persistent across devices via DHT sync
    User can read, edit, delete any memory at any time

Agent capabilities:
  Communication:    read/send messages, summarize, draft responses
  Information:      search network, synthesize, fact-check
  Creation:         write, code, design, compose
  Commerce:         purchase, negotiate, manage subscriptions
  Automation:       define workflows, execute tasks, monitor conditions
  Advocacy:         represent user preferences to other agents and services
```

### 5.3 Agent Communication Protocol (ACP)

Agents communicate with each other and with services using a structured protocol — enabling a network of agents to coordinate on behalf of their users.

```
ACP message format:
  {
    "version": "1.0",
    "from": "did:mycel:agent:alice...",
    "to": "did:mycel:agent:service...",
    "intent": "book_table",
    "parameters": {
      "date": "2026-06-15",
      "time": "19:00",
      "party_size": 2,
      "preferences": ["outdoor", "quiet"],
      "budget_max": "50 MNT"
    },
    "constraints": {
      "data_retention": "none",       // service may not store this request
      "purpose_limitation": "booking_only",
      "payment_authorization": "50 MNT max"
    },
    "signature": "..."
  }

Response:
  {
    "status": "confirmed",
    "confirmation": { "reservation_id": "...", "details": {...} },
    "payment_received": "45 MNT",
    "data_commitment": "no_retention",
    "signature": "..."
  }

Agent interactions are:
  - Cryptographically signed (non-repudiable)
  - Privacy-constrained by requester (enforced by protocol)
  - Auditable by the user (full log stored in their data store)
  - Compensated automatically via payment channels
```

### 5.4 Universal Content Renderer

Mycelium content is rendered by a **Universal Content Renderer** — an open standard for content display that any interface can implement.

```
Content types and rendering:

  Text/Article:     Rendered as clean reading view
                    No ads, no popups, no cookie banners
                    Estimated read time, source verification displayed
                    
  Media:            Streaming via payment channel
                    Quality adapts to connection + user preference
                    Creator attribution always visible
                    
  Interactive:      WASM-based interactive content
                    Sandboxed — cannot access device resources without permission
                    Verified code — source code CID published with content
                    
  Data/Charts:      Interactive visualizations
                    Underlying data always accessible and exportable
                    
  Spatial/3D:       WebGPU-rendered 3D content
                    Shared spaces navigable by multiple users
                    
  Agent-executable: Content that includes machine-readable actions
                    User's agent can act on content directly
                    Example: "Buy this" → agent handles negotiation, payment, delivery

Rendering principles:
  - No content may inject tracking code
  - No content may request device permissions without explicit user action
  - All content is rendered in a privacy sandbox by default
  - Creator-defined styling is respected but cannot override user accessibility settings
```

### 5.5 The Information Diet

The algorithmic feed is the most destructive interface design in human history. Mycelium replaces it with a **user-controlled information diet**.

```
Information diet definition (user-owned, stored in their data):
  {
    "sources": [
      { "did": "did:mycel:author...", "weight": 1.0, "filter": "all" },
      { "topic": "climate science", "weight": 0.8, "sources": "peer_reviewed_only" },
      { "community": "did:mycel:community...", "weight": 0.6 }
    ],
    "filters": {
      "minReadingTime": "2 minutes",    // no hot takes
      "requireSources": true,           // no unsourced claims
      "diversityBonus": 0.3,            // boost content that challenges my views
      "recencyDecay": "48 hours"        // prefer recent but not breaking
    },
    "limits": {
      "dailyTimeLimit": "90 minutes",
      "topicCaps": { "politics": "20 minutes", "news": "30 minutes" },
      "notificationWindow": ["09:00", "18:00"]
    },
    "algorithm": "open_source_CID"      // user chooses and audits their own algorithm
  }

Key properties:
  - No platform controls what you see
  - Your attention limits are enforced by YOUR client, not requestable by apps
  - Algorithm is open source and user-replaceable
  - Diversity is rewarded, not filtered out
  - Time limits are real — client stops showing content when limit is reached
```

### 5.6 Identity and Context Switching

Users have multiple contexts — professional, personal, pseudonymous, anonymous. The interface makes switching seamless.

```
Context profiles (linked to sub-DIDs from Identity Layer):

  Profile: "Professional"
    DID:        did:mycel:alice-work...
    Credentials: journalist credential, press pass
    Visibility:  public name + organization
    Payments:    professional wallet

  Profile: "Personal"  
    DID:        did:mycel:alice-personal...
    Credentials: none shared publicly
    Visibility:  first name only
    Payments:    personal wallet

  Profile: "Anonymous"
    DID:        did:mycel:ephemeral... (rotated regularly)
    Credentials: none
    Visibility:  no identifying information
    Payments:    anonymous wallet (ZK mixer)

Context switching:
  - One tap/click to switch context
  - No data crosses context boundaries unless user explicitly allows
  - Impossible for any service to link contexts without user consent
  - Emergency "lockdown" mode: all contexts go dark instantly
```

### 5.7 Extensibility and Third-Party Interfaces

The Mycelium interface is a platform, not a product. Third parties can build entirely different interfaces on top of the same underlying network.

```
Extension API:
  Any application may:
    - Read user's public data (with user's DID-based consent)
    - Request access to private data (user approves per-app, revocable)
    - Submit signed content on user's behalf (with user authorization)
    - Open payment channels on user's behalf (within user-set limits)
    - Register as a rendering plugin for specific content types

  No application may:
    - Access private keys (ever — keys never leave the secure enclave)
    - Override user's attention limits or notification settings
    - Collect behavioral data without explicit opt-in
    - Prevent data export

Interface marketplace:
  Third-party interfaces published to Mycelium network as signed WASM
  Users choose and install interfaces the same way they choose content
  Interfaces are auditable — source code CID published with every release
  Malicious interfaces can be flagged by community and blocked by user's client

Example third-party interfaces:
  - Spatial/VR interface for 3D content and social spaces
  - Minimalist reading-only interface for distraction-free consumption
  - Professional dashboard for journalists and researchers
  - Creative tools interface for artists and writers
  - Developer interface with full protocol access
```

### 5.8 Accessibility and Universality

The interface layer must work for every human being on Earth.

```
Accessibility requirements (mandatory for all Mycelium interfaces):
  - Full screen reader support (ARIA + semantic markup)
  - Keyboard navigation for all functions
  - High contrast and large text modes
  - Motor accessibility: all functions accessible with minimal input
  - Cognitive accessibility: simplified mode available
  - Dyslexia-friendly font option
  - All media: captions, transcripts, audio descriptions

Language and localization:
  - Interface available in all UN official languages at launch
  - Community translation protocol for all other languages
  - Right-to-left layout support
  - Cultural date/number/currency formatting

Low-resource environments:
  - Lite client: < 10MB install, works on 512MB RAM devices
  - Text-only mode: < 1KB/page, works on 2G connections
  - Offline mode: all local data accessible without connectivity
  - Solar-compatible: lite client runs on < 0.5W average power
```

### 5.9 The End of Dark Patterns

Mycelium's interface specification explicitly prohibits techniques designed to manipulate users against their interests.

```
Prohibited interface patterns (any app violating these is delisted):

  Attention manipulation:
    ✗ Infinite scroll without user-set limits
    ✗ Variable reward loops (slot machine mechanics)
    ✗ Notification spam (more than user-configured frequency)
    ✗ Artificially inflated engagement metrics

  Consent violations:
    ✗ Pre-checked consent boxes
    ✗ Dark pattern opt-outs (buried in settings, multi-step)
    ✗ Consent bundling (accept all or use nothing)
    ✗ Moving targets (consent UI that changes position)

  Economic manipulation:
    ✗ Hidden fees revealed at checkout
    ✗ Subscription traps (easy subscribe, hard cancel)
    ✗ Artificial scarcity / fake urgency
    ✗ Price discrimination based on behavioral data

  Identity manipulation:
    ✗ Fake social proof
    ✗ Impersonation (cryptographically impossible anyway)
    ✗ Manufactured consensus

Enforcement:
  Users report violations → community review → audit of app's WASM code
  Confirmed violations → app loses access to official discovery layer
  Repeat violations → DID of app developer flagged network-wide
```

---

## Part III — What This Enables

- **One identity, one agent, infinite applications** — the complexity of dozens of apps collapses into one coherent experience
- **Attention sovereignty** — you decide what reaches you and when, backed by cryptographic enforcement
- **Accessible by design** — not accessibility as an afterthought but as a core constraint
- **Auditable interfaces** — every interface is open source; dark patterns are detectable and prosecutable
- **Agent economy** — software agents negotiate, transact, and act on your behalf with cryptographic accountability
- **Truly personal computing** — the interface adapts to you, not the other way around

---

## Open Questions (v0.1)

1. **Agent trust** — how does a user verify that their local AI agent is actually acting in their interest and hasn't been compromised?
2. **Content moderation** — with no central platform, how do communities set and enforce their own standards without creating censorship infrastructure?
3. **Onboarding** — the first experience must be simpler than creating a Google account. What does zero-to-Mycelium look like in under 2 minutes?
4. **Interoperability with the old Web** — how does the Mycelium client handle legacy HTTP content during the transition period?
5. **AI alignment in agents** — as agents become more capable and autonomous, how do we ensure they remain aligned with user intent rather than drifting toward other objectives?

---

*Mycelium Interface Spec v0.1 — May 2026*
