> This wiki is a non-normative companion to the [`protocol-specifications-v2`](https://github.com/beckn/protocol-specifications-v2) repository. It provides orientation, summaries, and navigational guides to help contributors and implementers find what they need.
> **All normative authority resides in the repository itself** — in the RFCs under `docs/`, the OpenAPI contract at `api/v2.0.0/beckn.yaml`, and the schemas under `schemas/`. When in doubt, the codebase wins.

---
## What is Beckn Protocol v2?

Beckn Protocol v2 is an AI agent-ready, sector-agnostic, interoperability standard designed to eventually realize an _**Internet of Value**_. Unlike most platforms in any sector, ranging from mobility, retail, logistics, health, manufacturing, finance, energy, to climate, it enables the programmable exchange of value directly between consumers and providers (businesses), without relying on central intermediaries for discovery, routing, and trust. 

These participating nodes, (a.k.a, Network Participants or NPs), representing consumers and businesses (providers) respectively, implement Beckn Protocol to, perform the four fundamental, peer-to-peer, value-exchange flows namely, **Discovery**, **Contracting**, **Fulfillment**, and **Post-fulfillment**. 

To perform value-exchange transactions at global scale, the four flows mentioned above are necessary, but not sufficient. NPs also need to mutually establish and maintain _trust_ throughout the exchange. Establishing trust requires identifiability, addressability, discoverability, verifiability and auditability of various components of the transaction at various times. Therefore, these NPs are also tethered to a secure, decentralized, utility-grade, on-chain infrastructure, creating a foundational web of trust. operated by the Networks for Humanity Foundation, eventually creating a global digital fabric of nodes, These NPs also communicate with a few other nodes 
2. Mutually establish trust Apart from the NPs communicating with each other, they also other with other secure, decentralized, value-exchange utility services for platform . The internetworked nodes network participants weaves global digital fabric for value-exchange through independently operated networked platforms. It defines how a **Consumer Node**, a **Provider Node**, a **Discovery Service**, and the **NFH Fabric** (Fabric Registry + Cataloging Service) communicate to enable discovery, transaction, fulfillment, and post-fulfillment workflows across any domain.

The protocol is governed by the [Networks for Humanity Foundation (NFH)](https://github.com/beckn) and published under CC-BY-NC-SA 4.0 International license

---

## Active projects implementing Beckn


## 

```
protocol-specifications-v2/     (draft branch)
├── api/
│   └── v2.0.0/
│       ├── beckn.yaml          ← Canonical OpenAPI 3.1.1 contract
│       └── README.md           ← API package overview and endpoint families
├── docs/                       ← RFCs and architecture documentation
│   ├── 00_Keyword_Definitions.md
│   ├── 02_Design_Philosophy.md ← NFH-001
│   ├── 03_The_Beckn_Protocol_Stack.md ← NFH-003
│   └── ...
├── ACKNOWLEDGEMENTS.md         ← Release-level contributor recognition
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── GOVERNANCE.md
├── LICENSE
└── README.md
```

## Maintainers

## Contributing

All contributions flow through the Fabric Working Group. The stages are:

**1. Raise a discussion or issue**
Open a [Discussion](https://github.com/beckn/protocol-specifications-v2/discussions) or [Issue](https://github.com/beckn/protocol-specifications-v2/issues) in this repository. The Fabric Working Group will acknowledge it and discuss whether it is a legitimate concern.

**2. Classification**
Once a thread is recognised as a legitimate fabric issue, the working group classifies it as either a **protocol spec issue** or a **fabric service issue**.

**3. RFC proposal (protocol issues only)**
If the issue is classified as a protocol issue, the community member must create a Request for Comments (RFC) proposal in the [Proposals discussion category](https://github.com/beckn/protocol-specifications-v2/discussions/categories/proposals).

**4. Pull Request to `draft`**
All proposals accepted by the working group must be submitted as a Pull Request against the `draft` branch. PRs are reviewed during the next Core Working Group session and evaluated against the design principles, domain-agnosticity, priority, urgency, and other criteria.

**5. Merge into `draft` → Protocol Draft status**
Accepted PRs are merged into `draft`. Documents merged into `draft` gain the status of **Protocol Drafts**.

**6. Stress testing**
Protocol Drafts are rigorously tested against diverse use cases, abstractions, and design principles. This process takes time — contributors are requested to be patient while it proceeds. Multiple follow-on issues may be raised during this phase, and the specification is updated accordingly.

**7. Merge into `main`**
Once the working group approves all associated issues and the draft is stable, changes are merged into `main`.