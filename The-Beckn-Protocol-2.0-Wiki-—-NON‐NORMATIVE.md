> This wiki is a non-normative companion to the [`protocol-specifications-v2`](https://github.com/beckn/protocol-specifications-v2) repository. It provides orientation, summaries, and navigational guides to help contributors and implementers find what they need.
> **All normative authority resides in the repository itself** — in the RFCs under `docs/`, the OpenAPI contract at `api/v2.0.0/beckn.yaml`, and the schemas under `schemas/`. When in doubt, the codebase wins.

---
## What is Beckn Protocol v2?

Beckn Protocol v2 is an AI-ready, sector-agnostic, interoperability standard designed to be one of the core building blocks to creating an _**Internet of Value**_. Unlike most platforms today, it enables the programmable exchange of value directly between consumers and providers (businesses), without relying on central intermediaries for discovery, routing, and trust. 

These participating nodes, (a.k.a, Network Participants or NPs), representing consumers and businesses (providers) respectively, implement Beckn Protocol to, perform the four fundamental value-exchange flows namely, **Discovery**, **Contracting**, **Fulfillment**, and **Post-fulfillment**. 

<i> <h3> But are these four flows sufficient? </h3> </i>

To perform value-exchange transactions at global scale, the four flows mentioned above are necessary, but not sufficient. NPs also need to mutually establish and maintain _trust_ throughout the exchange. Establishing trust requires identifiability, addressability, discoverability, verifiability and auditability of various components of the transaction at various times. Therefore, these NPs are also tethered to a secure, decentralized, utility-grade, on-chain infrastructure, operated by the creating a foundational web of trust. operated by the Networks for Humanity Foundation, eventually creating a global digital fabric of nodes, These NPs also communicate with a few other nodes 
2. Mutually establish trust Apart from the NPs communicating with each other, they also other with other secure, decentralized, value-exchange utility services for platform . The internetworked nodes network participants weaves global digital fabric for value-exchange through independently operated networked platforms. It defines how a **Consumer Node**, a **Provider Node**, a **Discovery Service**, and the **NFH Fabric** (Fabric Registry + Cataloging Service) communicate to enable discovery, transaction, fulfillment, and post-fulfillment workflows across any domain.

The Beckn 1.0 and 2.0 protocols are governed by the [Networks for Humanity Foundation (NFH)](networksforhumanity.org) and published under CC-BY-NC-SA 4.0 International license

## History
> Add historical context here
> Mention the problems Beckn 1.0 doesn't solve

Beckn Protocol 1.0 has officially reached its EOS (end-of-support) stage. 

## Implementations
TBD

## Specification Components
TBD

## Genesis Authors
TBD

## Current Maintainers
TBD

## Notable Contributors
TBD

## Contributing

All contributions start from the Fabric support channel, and may not always end up as a protocol change. The stages are:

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