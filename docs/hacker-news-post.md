# Hacker News Post
## Copy this exactly into: news.ycombinator.com/submit

---

TITLE:
I wrote a complete protocol spec for a network designed to replace the Web — feedback welcome

---

TEXT (paste into the URL field as a text post, or use the "text" option):

I've spent time writing a full technical specification for what I'm calling Mycelium — a six-layer protocol stack designed from first principles to replace the Web rather than patch it.

The core argument: the Web failed not because of bad actors but because of bad incentive design. Identity as an afterthought. Data as a server asset. Economics as a platform toll. You can't fix those with regulation or better apps. You need a new network.

The six layers:
- Layer 0: Incentivized mesh network (every device a node, every node earns)
- Layer 1: Self-sovereign identity (Ed25519 DIDs, social recovery, no central issuer)
- Layer 2: Content-addressed data (BLAKE3 + Kademlia DHT, user-owned, mandatory portability)
- Layer 3: Verifiable compute (WASM + zk-STARKs, trustless execution)
- Layer 4: Native economics (payment channels, creator policies, quadratic public goods funding)
- Layer 5: Agent-first interface (personal AI agent, user-controlled information diet, no dark patterns)

Each layer has a full spec with cryptographic primitives, pseudocode, performance targets, and open questions.

The full specs and whitepaper are at: github.com/mycelium-network
The landing page is at: mycelium.network

I know the cold start problem is real. I know every previous attempt at this has failed (Urbit, early IPFS, etc.). I've tried to design those failure modes out explicitly — but I'm sure I've missed things.

Specific questions I'd love feedback on:
1. Is the layer separation right, or are there coupling problems I'm not seeing?
2. The identity layer uses Ed25519 + W3C DIDs. What are the arguments for a different cryptographic foundation?
3. The economic layer has a free tier guarantee as an immutable governance constraint. Is this enforceable without a central authority?
4. The biggest open question: how do you bootstrap a mesh network token economy without creating a speculative bubble that attracts bad actors before the network is useful?

I'm not looking for investors. I'm looking for the people who've been thinking about these problems and want to build something serious.

---

TAGS TO ADD: protocol, decentralization, p2p, cryptography, web
