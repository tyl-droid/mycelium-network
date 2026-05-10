# The Web Was Captured. Here's What We're Building Instead.

*Published on Mirror / Substack — May 2026*

---

In 1989, Tim Berners-Lee wrote a nine-page proposal called "Information Management: A Proposal." His boss wrote "vague but exciting" in the margin and gave him permission to continue.

That document became the World Wide Web.

Thirty-seven years later, the Web is the most consequential communication infrastructure in human history. It has connected four billion people, democratized knowledge, enabled revolutions, and produced more human flourishing than almost any other technology ever built.

And it is broken in ways that cannot be patched.

---

## What Went Wrong

The Web was not designed to be captured. Tim Berners-Lee gave it away freely, deliberately, because he believed open infrastructure would serve humanity better than proprietary infrastructure.

He was right about openness. He was wrong about what openness creates when there are no countervailing forces.

What openness created, in the absence of any design for identity, data ownership, or economic fairness, was a vacuum. And into that vacuum rushed the most powerful corporations in human history — Google, Meta, Amazon, Apple, Microsoft — who understood, earlier than anyone else, that an open network with no native concept of ownership was a network where whoever controlled the chokepoints controlled everything.

The chokepoints are identity, data, and attention.

**Identity:** Your Google account, your Apple ID, your Facebook login. Your identity online is borrowed from corporations who can revoke it at any time, for any reason, with no recourse. You are a tenant. They are the landlord.

**Data:** Your photos, your messages, your documents, your social graph — living on servers owned by companies whose interests are not yours. They can delete it, alter it, hold it hostage, or sell it. You signed a terms of service that said so.

**Attention:** The algorithmic feed. Every major platform discovered the same thing: outrage is more engaging than truth, addiction is more profitable than wellbeing, and a human being's attention is worth more than a human being's flourishing. The entire business model of the modern Web is the monetization of your attention without your meaningful consent.

None of this is new. It has been diagnosed, documented, and decried for fifteen years. We have had privacy laws, antitrust investigations, congressional hearings, documentary films, and academic papers. We have had thousands of articles explaining exactly how the machine works.

The machine is still running.

It is still running because regulation cannot fix a structural problem. You cannot pass a law that changes the fundamental architecture of the Web. You cannot regulate your way to identity sovereignty, data ownership, or censorship-resistant communication. The architecture is the problem. The architecture is what has to change.

---

## Why We Can't Fix It

Every few years, someone builds a "better" version of some part of the Web.

A decentralized social network. A privacy-preserving browser. An encrypted messaging app. A creator economy platform that takes less than 45%.

They all face the same problem: the Web wins because everyone is already on it. Your audience is on YouTube. Your messages are on WhatsApp. Your professional identity is on LinkedIn. Your photos are on Instagram. To leave is to disappear.

This is called network lock-in, and it is not accidental. It is engineered. Every platform has invested billions of dollars in making it structurally painful to leave.

And even when a better alternative emerges, it eventually faces the same pressures. The infrastructure costs money. The money comes from investors. The investors want returns. The returns come from the same playbook: capture the identity, capture the data, monetize the attention. The cycle repeats.

You cannot fix the Web by building a better app on top of it. The foundation is the problem. You have to build a new foundation.

---

## What We're Building

We are building Mycelium.

The name comes from the fungal network that connects trees in a forest underground — sharing nutrients, signals, and resources across an entire ecosystem. It has no center. No single node controls it. Cut part of it, it regrows. It feeds everything above it while remaining invisible infrastructure.

Mycelium is a six-layer protocol stack designed from first principles to be the infrastructure the Web should have been. Not a better app. Not a decentralized Twitter. Not a privacy browser. A new network — from the physical layer to the interface layer — built around four principles that the Web abandoned:

**Ownership.** Every person owns their identity, their data, and their relationships — absolutely and irrevocably. No platform can hold your data hostage. No company can delete your identity. No government can revoke your presence on the network.

**Freedom.** No one — no corporation, no government, no majority — can silence a voice on this network. Censorship is architecturally impossible, not just prohibited by policy. Freedom is not a permission granted by authorities. It is a property of the system itself.

**Truth.** Information on this network is verifiable. You can know who said something, when they said it, and whether it has been altered. Truth is not enforced by moderators — it is guaranteed by cryptography.

**Equality.** Every human being on Earth has equal access to this network. Not equal access subject to ability to pay. Not equal access subject to government approval. Equal access as a matter of design.

These are not aspirational goals. They are architectural constraints. Every design decision is evaluated against them. Any decision that violates them is rejected — regardless of how convenient, profitable, or popular it might be.

---

## The Six Layers

The Web is a stack — DNS, TCP/IP, HTTP, HTML, JavaScript, browsers. Each layer built on the one below.

Mycelium is also a stack. But each layer is designed to honor the four principles.

**Layer 0 — Physical:** The internet runs on corporate infrastructure. Mycelium runs on a global incentivized mesh — every device is a node, every node earns for the traffic it carries, no single entity owns the infrastructure, no switch exists that can turn it off.

**Layer 1 — Identity:** On the Web, your identity is borrowed. On Mycelium, identity is a cryptographic key pair you generate yourself. No one issues it. No one can revoke it. It is portable across every application, forever.

**Layer 2 — Data:** On the Web, your data lives on servers you don't own. On Mycelium, data is content-addressed — located by what it is, not where it lives. Your data follows you, not the platform. Applications request access; they do not take possession.

**Layer 3 — Compute:** On the Web, computation is opaque — you trust servers you cannot verify. On Mycelium, computation is verifiable — any program can be proven to have run correctly, without trusting the machine that ran it.

**Layer 4 — Economic:** On the Web, value flows to platforms. On Mycelium, value flows to creators and participants. The protocol includes a native economic layer — micropayments, creator royalties, node incentives. The people who build the network own a piece of it.

**Layer 5 — Interface:** The browser is 35 years old. Pages and links are a metaphor from the age of paper documents. Mycelium has a new interface paradigm — agent-mediated, adaptive, designed to serve you rather than manipulate you.

The full technical specifications for each layer are published openly at [github.com/mycelium-network](https://github.com/mycelium-network).

---

## The Hard Part

I want to be honest about what we don't know.

We don't know exactly how to bootstrap a mesh network token economy without creating a speculative bubble that attracts bad actors before the network is useful. This has killed or corrupted every previous attempt at incentivized infrastructure.

We don't know how to make key recovery simple enough for a non-technical user without reintroducing a trusted third party.

We don't know how to build a decentralized search index that is fast enough to be useful.

We don't know how to handle legitimate deletion requests — GDPR, abuse content, court orders — in a system designed for data permanence.

These are listed openly in the repository as [open questions](https://github.com/mycelium-network/docs/open-questions.md). They are not things we are hiding. They are problems we are inviting the community to help solve.

---

## Who We're Looking For

This is not a startup looking for customers.

This is a protocol looking for builders.

We are looking for the developers who are brilliant and principled and increasingly disgusted with what they've spent their careers building. The researchers who have published papers describing exactly these problems and want to see their work implemented. The journalists and activists who have been deplatformed and understand viscerally why this matters. The developers in Lagos and Buenos Aires and Jakarta who are building on the most hostile possible terrain and for whom a network that cannot exclude them would change everything.

The first thousand people who build Mycelium will determine what it becomes. We want them to be people who have thought seriously about what went wrong and are ready to build seriously about what comes next.

If that is you, the whitepaper is at [mycelium.network](https://mycelium.network). The specs are on GitHub. The open questions are waiting.

---

## An Invitation

The Web was the greatest equalizing force in human history.

And then it was captured.

We are building what comes next. Something designed, from the first principle to the last protocol, around the simple idea that networks exist to serve people — all people — not the other way around.

If you believe this is necessary, you are already part of it.

The network grows when you participate.

---

*Mycelium v0.1 — May 2026*

*Whitepaper and full technical specs: [mycelium.network](https://mycelium.network)*

*GitHub: [github.com/mycelium-network](https://github.com/mycelium-network)*

*"The Web was built to share documents. We are building something to liberate people."*
