# Mycelium — Layer 2: Data
## Technical Specification v0.1

*"You don't visit data. Data belongs to you."*

---

## Part I — The Concepts

### The Problem With Data Today

On the Web, your data lives on servers you do not own, in formats you cannot control, governed by terms of service you did not negotiate. Every photo you upload, every message you send, every document you create — it becomes an asset on someone else's balance sheet.

This is not storage. It is colonization.

The consequences:
- Platforms can delete, alter, or hold hostage anything you've created
- You cannot move your data between services without losing structure, history, or relationships
- Your data is mined, sold, and weaponized without your meaningful consent
- A single company going bankrupt or making a policy change can erase years of your digital life

### Content Addressing — The Core Idea

On the Web, data is located by **where it lives** — a URL like `https://company.com/your-photo.jpg`. If the company moves the file, changes the URL, or shuts down, the data is gone. The address was never about the data — it was about the server.

Mycelium locates data by **what it is**. Every piece of data has a unique fingerprint — a cryptographic hash of its contents. You request data by its fingerprint. The network finds whoever has it and delivers it. If the data changes, the fingerprint changes. You always get exactly what you asked for.

This is called **content-addressed storage**, and it has profound implications:
- Data cannot be silently altered — any change produces a different address
- The same data stored by a million people has one canonical address — no duplication
- Data is permanent — as long as anyone in the network has it, it exists
- No single point of failure — data is replicated across many nodes automatically

### You Own Your Data

Every piece of data on Mycelium is **signed by its creator's DID**. This creates an unbreakable chain of ownership — anyone can verify who created something, when, and that it hasn't been altered. Ownership is not a database entry in a company's system. It is a mathematical fact.

Access control is enforced cryptographically. You encrypt data to specific public keys. Only holders of the corresponding private keys can read it. There is no admin override. There is no master key. There is no support ticket that unlocks your data for a government request.

---

## Part II — The Technical Specification

### 2.1 Content Addressing with BLAKE3

Mycelium uses **BLAKE3** as its hashing algorithm — the fastest cryptographic hash function available, with 256-bit security.

```
Content ID (CID) = BLAKE3(content) → 32 bytes → base58-encoded
Example CID: Qm7MgPxVzMkHjNpLqRsWbYcFtDvXnEaKuGiOmSjTy3f
```

All data on Mycelium — files, messages, DID documents, credentials, code — is referenced by CID. CIDs are permanent, global, and collision-resistant.

**Chunking for large files:**
```
File > 256KB → split into 256KB chunks → each chunk gets a CID
Root CID = BLAKE3(sorted list of chunk CIDs)
Retrieval: fetch root CID → get chunk list → fetch chunks in parallel
```

### 2.2 Data Structures — IPLD

All Mycelium data is encoded as **IPLD (InterPlanetary Linked Data)** — a universal data model that allows any data structure to be content-addressed and linked.

```
IPLD Node types:
  - Null, Boolean, Integer, Float, String, Bytes  (primitives)
  - List   [ CID, CID, CID, ... ]
  - Map    { "key": CID, "key": value, ... }
  - Link   CID  (pointer to another IPLD node)
```

This allows arbitrarily complex data structures — social graphs, document trees, version histories — to be represented as a directed acyclic graph (DAG) of content-addressed nodes. Any subtree can be retrieved independently. Any two nodes that share substructure automatically deduplicate.

**Example — a signed post:**
```json
{
  "type": "MyceliumPost",
  "author": "did:mycel:7MgPQ...",
  "created": "2026-05-01T12:00:00Z",
  "content": { "/": "QmContentCID..." },
  "replyTo": { "/": "QmParentCID..." },
  "signature": "z58DAdFfa9SkqZMVPxAQpic6..."
}
```

### 2.3 Storage Layer — Distributed Hash Table

Data is stored across the Mycelium network using a **Kademlia DHT** — the same algorithm powering BitTorrent and IPFS, proven at scale across billions of nodes.

```
Storage mechanics:
  - Each node stores data for CIDs "close" to its own node ID
  - Closeness = XOR distance in keyspace (Kademlia metric)
  - Replication factor: 20 nodes per CID (configurable)
  - Nodes announce what they store; routing table updated continuously

Retrieval:
  1. Client queries DHT for CID
  2. DHT routes through O(log N) hops to closest nodes
  3. Closest nodes return data or forward to nodes that have it
  4. Client verifies: BLAKE3(received_data) == requested_CID
  5. If mismatch: discard, try next node
```

Target performance:
```
Retrieval latency:    < 100ms (warm cache), < 500ms (cold DHT lookup)
Storage redundancy:   20x replication minimum
Write propagation:    < 10 seconds network-wide
Max object size:      Unlimited (via chunking)
```

### 2.4 Persistence and Pinning

Content-addressed storage is **lazy by default** — nodes cache data they've recently accessed but don't guarantee permanent storage. For persistence, data must be **pinned**.

```
Pinning options:

1. Self-pin — run your own node, pin your own data
   Cost: electricity + bandwidth
   Control: total

2. Cooperative pinning — pin each other's data in a trust group
   Cost: reciprocal storage contribution
   Control: collective

3. Incentivized pinning — pay nodes to pin your data
   Cost: Mycelium network tokens
   Control: market-based, verifiable via storage proofs

4. Public pinning — community-funded permanent storage for public interest data
   Cost: network commons fund
   Control: governance vote
```

**Storage proofs** — nodes must periodically prove they still hold pinned data using **Proof of Spacetime** (PoSt): a cryptographic challenge that cannot be answered without actually storing the data.

### 2.5 Access Control

Mycelium data access is governed entirely by cryptography — no ACL servers, no permission databases, no admin roles.

**Public data:**
```
Store plaintext. Anyone with the CID can retrieve and verify.
Suitable for: public posts, open source code, public documents
```

**Private data (single recipient):**
```
Encrypt content with recipient's X25519 public key (from their DID document)
Only recipient's private key can decrypt
Suitable for: private messages, personal files
```

**Private data (group):**
```
1. Generate random symmetric key K
2. Encrypt content with K (AES-256-GCM)
3. Encrypt K separately for each group member's public key
4. Store: { encryptedContent: CID, encryptedKeys: { did1: K_enc1, did2: K_enc2, ... } }
Suitable for: group chats, shared workspaces, family albums
```

**Capability-based access:**
```
Owner issues signed "capability token" granting specific access:
{
  "subject": "did:mycel:recipient...",
  "resource": "CID of data or namespace",
  "permissions": ["read", "write", "delegate"],
  "expiry": "2027-01-01T00:00:00Z",
  "issuer": "did:mycel:owner...",
  "signature": "..."
}
Tokens are revocable. Revocation list stored on DHT.
```

### 2.6 Mutable Data — The Name System

CIDs are immutable — perfect for permanent data, but applications need mutable references (profiles, feeds, documents that update).

Mycelium uses **IPNS (InterPlanetary Name System)** extended with DID integration:

```
Mutable pointer format:
  mycel://<DID>/<path>
  e.g.: mycel://did:mycel:7MgPQ.../profile
        mycel://did:mycel:7MgPQ.../posts/latest

Resolution:
  1. Fetch DID document for <DID>
  2. Look up <path> in DID document service endpoints
  3. Retrieve current CID from signed pointer record
  4. Fetch content at CID

Update:
  Owner signs new record: { path, cid, sequence, timestamp }
  Higher sequence number wins (conflict resolution)
  Record propagates through DHT
```

### 2.7 Data Portability

Every Mycelium application must implement the **Portability Protocol**:

```
Export:
  GET mycel://<DID>/export
  Returns: signed archive of all user data as IPLD DAG
  Format: CAR (Content-Addressed Archive) file
  Includes: all content, all metadata, all relationships, all credentials

Import:
  Applications must accept CAR archives from other Mycelium applications
  Duplicate CIDs automatically deduplicate
  Relationships preserved via IPLD links
```

This is not optional. Portability is a protocol-level requirement. Any application that refuses export or import is not a Mycelium application.

---

## Part III — What This Enables

- **True data ownership** — your files, messages, and content are mathematically yours
- **Permanent web** — content addressed data cannot be link-rotted or silently deleted
- **Zero-trust applications** — apps never need to be trusted with your data; they compute on encrypted inputs
- **Interoperability by default** — any app can read any public data; migration between apps is trivial
- **Offline-first** — content-addressed data works perfectly on intermittent or no connectivity; sync happens automatically when connectivity returns

---

## Open Questions (v0.1)

1. **Incentive calibration** — how do we price storage to prevent spam while keeping access free for legitimate users?
2. **Large media** — what is the strategy for video and audio at scale without recreating CDN centralization?
3. **Data deletion** — how do we handle legitimate deletion requests (GDPR, abuse content) in an immutable system?
4. **Search** — how do we enable discovery of public content without a centralized search index?

---

*Mycelium Data Spec v0.1 — May 2026*
