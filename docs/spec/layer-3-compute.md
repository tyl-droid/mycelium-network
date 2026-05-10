# Mycelium — Layer 3: Compute
## Technical Specification v0.1

*"Don't trust the machine. Verify the math."*

---

## Part I — The Concepts

### The Problem With Computation Today

When you use a web application, you trust the server completely. You cannot verify that the code running on the server is the code you were shown. You cannot verify that the computation was performed correctly. You cannot verify that your data wasn't read, copied, or altered in the process.

This trust is not earned. It is assumed — because there is no alternative.

The entire cloud computing industry is built on a foundation of blind faith: that Amazon, Google, Microsoft, and the application developers they host are behaving honestly, all the time, with all of your data.

They are not required to prove it. You are not able to verify it. The system is structurally unverifiable.

### Verifiable Computation — The Core Idea

Mycelium's compute layer is built on a simple but radical premise: **computation should be verifiable without being repeated**.

This means:
- A program runs once, on one machine
- It produces a result AND a cryptographic proof that the result is correct
- Anyone can verify the proof in milliseconds — without re-running the program
- The verifier learns nothing about the inputs (if privacy is required)

This is not theoretical. It is a mature field of cryptography called **Zero Knowledge Proofs** — specifically **zk-SNARKs** and **zk-STARKs** — currently deployed in production at scale in blockchain systems worldwide.

Mycelium extends this to general-purpose computation.

### What This Changes

On today's Web, you must trust every server your data touches. On Mycelium, **you verify instead of trust**. The distinction is profound:

- Smart contracts execute exactly as written — no admin can change the outcome
- Applications can prove they processed your data without storing it
- Credentials can be verified without revealing the credential
- Votes can be counted without revealing who voted for what
- Computation can be outsourced without trusting the party doing the computing

---

## Part II — The Technical Specification

### 3.1 Execution Environment — WebAssembly

All Mycelium computation runs in **WebAssembly (WASM)** — a binary instruction format designed for safe, sandboxed, deterministic execution.

Why WASM:
- **Deterministic** — identical inputs always produce identical outputs, on any hardware
- **Sandboxed** — no access to host system resources unless explicitly granted
- **Universal** — compiles from Rust, C, C++, Go, AssemblyScript, and more
- **Fast** — near-native performance, verified by formal semantics
- **Portable** — runs identically on any node in the network

```
Execution model:
  Input:   WASM bytecode (CID) + input data (CID) + execution parameters
  Output:  result data (CID) + execution receipt + optional ZK proof
  
Execution receipt:
  {
    "program": "CID of WASM bytecode",
    "input": "CID of input data",
    "output": "CID of output data",
    "executor": "did:mycel:node...",
    "timestamp": "2026-05-01T12:00:00Z",
    "gasUsed": 1847392,
    "signature": "..."
  }
```

### 3.2 The Mycelium Virtual Machine (MVM)

The MVM is a WASM runtime extended with Mycelium-specific capabilities:

```
MVM host functions (available to all programs):
  mycel_read(cid)           → fetch content-addressed data
  mycel_write(data)         → store data, returns CID
  mycel_verify_sig(did, msg, sig) → verify a DID signature
  mycel_time()              → network consensus timestamp
  mycel_random()            → verifiable random number (VRF-based)
  mycel_emit(event)         → emit observable event

MVM constraints:
  Max memory:    256MB per execution (configurable)
  Max gas:       10^9 operations per execution
  Max time:      30 seconds wall clock
  No I/O:        No direct network or file system access
  No side effects outside host functions
```

Programs are pure functions over content-addressed data. This makes them deterministic, cacheable, and verifiable.

### 3.3 Proof System — zk-STARKs

For computations requiring verifiable correctness without trust, Mycelium uses **zk-STARKs (Zero Knowledge Scalable Transparent Arguments of Knowledge)**.

Why zk-STARKs over zk-SNARKs:
- **Transparent** — no trusted setup ceremony required (SNARKs require one)
- **Post-quantum secure** — based on hash functions, not elliptic curves
- **Scalable** — proof verification is O(log² n), extremely fast
- **Open** — no toxic waste, no ceremony, no secret parameters

```
ZK proof generation:
  Input:   WASM program + private inputs + public inputs
  Output:  public outputs + STARK proof
  
  Proof size:    ~100KB (constant regardless of computation size)
  Verify time:   < 10ms
  Prove time:    proportional to computation complexity
  
Privacy guarantee:
  Verifier learns: (1) the program ran correctly, (2) the public outputs
  Verifier does NOT learn: private inputs, intermediate state
```

**Example use cases:**
```
Age verification:
  Private input:  birthdate
  Public input:   current date, minimum age threshold
  Public output:  boolean (is_old_enough)
  Proof:          "I ran this computation correctly"
  → Verify age without revealing birthdate

Credit check:
  Private input:  full financial history
  Public input:   credit threshold
  Public output:  boolean (creditworthy)
  → Prove creditworthiness without revealing finances

Vote counting:
  Private inputs: encrypted votes
  Public input:   election parameters
  Public output:  final tally
  → Count votes without revealing individual votes
```

### 3.4 Smart Contracts

Mycelium smart contracts are **WASM programs stored at a CID** with a persistent state root.

```
Contract structure:
  code:     CID of WASM bytecode (immutable)
  state:    CID of current state IPLD tree (mutable, updated by execution)
  owner:    DID of deployer
  governance: rules for upgrades and parameter changes

Contract invocation:
  {
    "contract": "CID of contract code",
    "method": "transfer",
    "inputs": { "to": "did:mycel:...", "amount": 100 },
    "caller": "did:mycel:caller...",
    "signature": "...",
    "gasLimit": 500000
  }

State transitions:
  New state = contract(current_state, inputs)
  New state CID published to DHT
  Execution receipt + optional ZK proof attached
  All state history preserved (content-addressed, immutable)
```

### 3.5 Distributed Execution Network

Computation is performed by **Executor Nodes** — network participants who run the MVM and accept computation tasks in exchange for network tokens.

```
Executor selection:
  1. Client broadcasts computation request with gas price bid
  2. Eligible executors respond with capability attestation
  3. Client selects executor(s) based on price, reputation, latency
  4. For high-value computations: multiple executors run in parallel
     Result accepted when K-of-N agree (default 2-of-3)

Dispute resolution:
  If executors disagree:
    → Bisection game identifies first diverging step
    → Network adjudicates single step (cheap)
    → Dishonest executor slashed (loses staked tokens)
    
This is the Optimistic Rollup pattern, proven in production.
```

### 3.6 Confidential Compute

For computations requiring both verifiability and data privacy, Mycelium supports **Trusted Execution Environments (TEEs)** as an optional layer:

```
TEE options:
  Intel TDX  — hardware-isolated execution with remote attestation
  AMD SEV    — encrypted memory, attestable execution

TEE + ZK combination:
  1. Data encrypted to TEE's public key
  2. TEE decrypts, computes, produces result + ZK proof
  3. Result encrypted to requester's public key
  4. ZK proof verifiable by anyone without seeing data
  5. TEE attestation proves correct hardware was used

Limitation: TEEs require trusting hardware manufacturers
Use only when ZK alone is insufficient for performance reasons
Always provide a ZK-only fallback path
```

### 3.7 Gas and Metering

All MVM execution is metered in **gas** — a unit of computational work.

```
Gas pricing:
  Base operations:   1 gas per WASM instruction
  Memory allocation: 1 gas per 64 bytes
  Storage read:      1000 gas per KB
  Storage write:     10000 gas per KB
  ZK proof gen:      variable (proportional to circuit size)
  
Gas markets:
  Executors set minimum gas prices
  Clients bid gas price per task
  Network adjusts base fee based on demand (EIP-1559 style)
  Unused gas refunded
  
Anti-spam:
  Minimum gas fee burns a small amount of network token
  Makes spam economically irrational
  Does not prevent legitimate low-cost computation
```

---

## Part III — What This Enables

- **Trustless applications** — users verify computation, not developers
- **Privacy-preserving services** — prove things about data without revealing data
- **Unstoppable contracts** — agreements that execute automatically with no intermediary
- **Decentralized AI** — models run verifiably on distributed hardware, results provable
- **Autonomous agents** — software agents that operate on behalf of users with cryptographic accountability
- **Cross-network bridges** — verify state from other networks without trusting oracles

---

## Open Questions (v0.1)

1. **ZK proving time** — current ZK proof generation for complex programs is slow (seconds to minutes). What is the acceptable latency threshold for Mycelium applications?
2. **Gas token design** — should the gas token be the same as the network incentive token, or separate?
3. **Upgradeable contracts** — how do we allow contract upgrades while preserving user trust in deployed code?
4. **AI workloads** — neural network inference doesn't map cleanly to current ZK circuits. What is the roadmap for verifiable AI?

---

*Mycelium Compute Spec v0.1 — May 2026*
