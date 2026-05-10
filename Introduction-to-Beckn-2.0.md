> **This is a non-normative wiki page.** It summarises concepts from the canonical RFCs and OpenAPI specification that live in the codebase. For normative authority, consult the source documents linked throughout.
>
> Derived from [NFH-001](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/02_Design_Philosophy.md) (Architecture, Design Philosophy and Principles) and [NFH-003](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md) (The Beckn Protocol Stack).

---

## 1. Overview

Beckn Protocol v2 is a multi-service value-exchange fabric spanning discovery, transaction, fulfillment, post-fulfillment, and infrastructure APIs. It is designed to run as a layered stack on top of a **Universal Value-Exchange Infrastructure Fabric (the NFH Fabric)**, enabling independently operated platforms to interoperate through shared protocol contracts.

The architecture has three overarching goals:

- Keep transport behavior **explicit and consistent** across all implementations.
- Preserve **semantic interoperability** across domains, regions, and use cases.
- Allow new actor roles and value-exchange patterns to emerge **without redesigning core structure**.

This is achieved through a catalog-first discovery model, asynchronous business workflows with synchronous acknowledgements, and generalized contract abstractions reusable across use cases.

---

## 2. Design Principles

> **RFC:** [NFH-001](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/02_Design_Philosophy.md)

The following principles govern all protocol evolution decisions.

| #   | Principle                       | Summary                                                                                                                                                         |
| --- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Decentralization**            | Protocol evolution enables decentralization. The further toward the edges of a value-exchange transaction, the more choice and agency should emerge.            |
| 2   | **Fabric-driven**               | Every protocol feature originates as a Fabric feature request. The community decides whether to implement it as a runtime Fabric feature or a protocol feature. |
| 3   | **Agent-first**                 | The protocol is first designed to be usable by AI Agents in trusted value-exchange transactions. Human-enablement is secondary but remains required.            |
| 4   | **Pragmatism**                  | Architecture decisions account for non-AI-native systems, current ecosystem tooling, and developer experience.                                                  |
| 5   | **Semantic interoperability**   | Protocol concepts are interpreted consistently across domains, regions, and implementations.                                                                    |
| 6   | **Reusability via abstraction** | Core concepts remain abstract enough to be reused across diverse domains and regional deployments.                                                              |
| 7   | **Trust by design**             | Mandatory signatures and `CounterSignature` acknowledgements are baseline transport behavior.                                                                   |

---

## 3. Network Actors and Topology

> **RFC:** [NFH-001](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/02_Design_Philosophy.md)

### Core Roles

| Actor                   | Band         | Responsibility                                             |
| ----------------------- | ------------ | ---------------------------------------------------------- |
| Consumer Node           | Open Network | Initiates consumer-side requests and receives callbacks    |
| Provider Node           | Open Network | Publishes catalogs and fulfills provider-side transactions |
| Discovery Service (DS)  | Open Network | Subscribes to catalogs; responds to discover requests      |
| Cataloging Service (CS) | NFH Fabric   | Validates, indexes, and distributes catalogs               |
| Fabric Registry         | NFH Fabric   | Trust directory for identity, endpoint, and key resolution |

### Fabric Architecture

The network of networks created by applications implementing beckn protocol create a global fabric of value exchange. 

```mermaid
flowchart TB
    subgraph TOP[Network Participants]
        direction TB
        CN[Consumer Node] <-->|discover / on_discover| DS[Discovery Service]
        CN <-->|Transaction API| PN[Provider Node]
    end

    subgraph BOTTOM[Universal Value-Exchange Infrastructure]
        direction LR
        FR[Fabric Registry]
        CS[Cataloging Service]
    end

    PN -->|catalog/publish| CS
    DS <-->|catalog/subscribe| CS
    DS <-->|push / pull| CS

    CN -.->|lookup| FR
    PN -.->|lookup| FR
    DS -.->|lookup| FR
    CS -.->|lookup| FR

```

- Provider Node publishes catalogs to the Cataloging Service; the Discovery Service subscribes and syncs from the Cataloging Service.
- All Open Network actors resolve identity and trust via the Fabric Registry using the DeDi protocol.
- Consumer Node ↔ Provider Node execute the transaction lifecycle directly; discovery is catalog-first and does not require live multicast fan-out.

---

## 4. The Beckn Protocol Stack

> **RFC:** [NFH-003](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md)

Beckn v2 architecture is defined as a **six-layer stack**. Each layer owns a clearly defined set of responsibilities and does not encroach on adjacent layers.

```mermaid
flowchart TD
    subgraph Stack[Beckn Protocol Stack]
        direction TB
        L6["6. Application Layer\nBusiness logic and workflows"]
        L5["5. Policy Layer\nPost-schema rule validation"]
        L4["4. Linked Data Layer\nJSON-LD semantics and extensibility"]
        L3["3. Core Data Layer\nJSON object and schema interoperability"]
        L2["2. Trust Layer\nSignatures, key management, verification"]
        L1["1. Networking Layer\nAddressing, discovery, routing"]
    end

    L1 --> L2 --> L3 --> L4 --> L5 --> L6
```

---

### Layer 1 — Networking

> **RFC:** [NFH-003 §Layer 1](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md)

**Responsibility:** Routing, addressing, discovery flow, and request/callback movement.

**Transport modes:**

| Mode                        | Usage                                             |
| --------------------------- | ------------------------------------------------- |
| `POST` with JSON body       | Normal forward requests and callbacks             |
| `GET` with JSON body        | Discovery Service queries                         |
| `GET` with query parameters | Compact signed requests (signature URL-contained) |

**Endpoint naming convention:** Action/callback pairs using slash-prefixed paths.

```
/discover       /on_discover
/select         /on_select
/init           /on_init
/confirm        /on_confirm
```

**Key v2 shift:** Discovery is catalog-first. It does not depend on live multicast fan-out.

---

### Layer 2 — Trust

> **RFC:** [NFH-003 §Layer 2](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md)

**Responsibility:** Identity resolution, signature verification, key management, and non-repudiation.

- The Fabric Registry is the trust directory for identity, endpoint, and key resolution.
- Open Network actors (Consumer Node, Provider Node, DS) look up the Fabric Registry using the DeDi protocol.
- Receivers verify request signatures against trusted key material returned from the Fabric Registry `lookup`.
- Signed `CounterSignature` acknowledgements are a baseline transport requirement.

---

### Layer 3 — Core Data

> **RFC:** [NFH-003 §Layer 3](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md)

**Responsibility:** Structural payload interoperability using JSON and schema validation.

- All payloads preserve envelope fields `context` and `message`.
- Core objects are validated against JSON Schema / OpenAPI constraints defined in `api/v2.0.0/beckn.yaml`.
- Callback correlation uses `inReplyTo`.

**Minimum envelope shape:**

```json
{
  "context": {
    "action": "discover",
    "version": "2.0.0",
    "transactionId": "txn-123",
    "messageId": "msg-456"
  },
  "message": {}
}
```

---

### Layer 4 — Linked Data

> **RFC:** [NFH-003 §Layer 4](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md)

**Responsibility:** Semantic interoperability through JSON-LD.

- `Attribute` extension points can carry JSON-LD structures.
- `@context` and `@type` are used for semantic interpretation.
- Structural (Layer 3) and semantic (Layer 4) validation are complementary and both applied.
- Schema semantics remain composable through JSON-LD-compatible extension containers.

---

### Layer 5 — Policy

> **RFC:** [NFH-003 §Layer 5](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md)

**Responsibility:** Runtime rule enforcement beyond core schema constraints.

Policy governs decisions such as:

- Sync vs. async callback behavior per action.
- Mandatory vs. optional action groups per network.
- Ranking, filtering, and discovery constraints.
- Timeout/TTL and acknowledgement expectations.

Policy rules are not encoded in the core schema; they are enforced at the network or deployment level.

---

### Layer 6 — Application

> **RFC:** [NFH-003 §Layer 6](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md)

**Responsibility:** Participant-specific business logic and workflow execution.

**Standard lifecycle action groups:**

| Group            | Actions                                                                                  |
| ---------------- | ---------------------------------------------------------------------------------------- |
| Discovery        | `discover`, `on_discover`                                                                |
| Contracting      | `select`, `on_select`, `init`, `on_init`, `confirm`, `on_confirm`                        |
| Fulfillment      | `status`, `on_status`, `update`, `on_update`, `track`, `on_track`, `cancel`, `on_cancel` |
| Post-Fulfillment | `rate`, `on_rate`, `support`, `on_support`                                               |
| Infrastructure   | `catalog/publish`, trust lookups                                                         |

---

## 5. API Surface

> **Canonical artifact:** [`api/v2.0.0/beckn.yaml`](https://github.com/beckn/protocol-specifications-v2/blob/draft/api/v2.0.0/beckn.yaml)

The OpenAPI contract defines 30 paths grouped as follows:

| Group                  | Example paths                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| Discovery              | `/discover`, `/on_discover`                                                                      |
| Transaction            | `/select`, `/on_select`, `/init`, `/on_init`, `/confirm`, `/on_confirm`                          |
| Fulfillment            | `/status`, `/on_status`, `/track`, `/on_track`, `/update`, `/on_update`, `/cancel`, `/on_cancel` |
| Post-Fulfillment       | `/rate`, `/on_rate`, `/support`, `/on_support`                                                   |
| Catalog Publishing     | `/catalog/publish`, `/catalog/on_publish`                                                        |
| Catalog Subscription   | `/catalog/subscription`                                                                          |
| Catalog Pull           | `/catalog/pull`                                                                                  |
| Master Resource Search | `/catalog/master/*`                                                                              |

Standard response families: `Ack`, `AckNoCallback`, `NackBadRequest`, `NackUnauthorized`, `ServerError`.

---

## 6. Interaction Patterns

### Standard Request/Callback Exchange

```mermaid
sequenceDiagram
    participant Sender
    participant Receiver

    Sender->>Receiver: RequestContainer (signed)
    Receiver-->>Sender: Ack or Nack
    Note over Receiver,Sender: Ack includes counterSignature

    Receiver->>Sender: CallbackContainer (includes inReplyTo)
    Sender-->>Receiver: Ack
```

> In `GET Query` mode, the server returns only an acknowledgement and does not send an asynchronous callback.

---

### Discovery Flow

```mermaid
sequenceDiagram
    participant PN as Provider Node
    participant CS as Cataloging Service
    participant DS as Discovery Service
    participant CN as Consumer Node

    PN->>CS: POST catalog/publish
    DS->>CS: POST catalog/subscribe
    CS->>DS: push
    DS->>CS: pull
    CN->>DS: POST /discover
    DS->>CN: POST /on_discover
```

All actors resolve identity and key material via the Fabric Registry at each step where signature verification is required.

---

## 7. References

| Resource                                                 | Link                                                                                                                                       |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| NFH-001 — Architecture, Design Philosophy and Principles | [Editor's draft](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/02_Design_Philosophy.md)                              |
| NFH-003 — The Beckn Protocol Stack                       | [Editor's draft](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/03_The_Beckn_Protocol_Stack.md)                       |
| Canonical OpenAPI artifact                               | [`api/v2.0.0/beckn.yaml`](https://github.com/beckn/protocol-specifications-v2/blob/draft/api/v2.0.0/beckn.yaml)                            |
| Keyword definitions                                      | [`docs/00_Keyword_Definitions.md`](https://github.com/beckn/protocol-specifications-v2/blob/draft/docs/00_Keyword_Definitions.md)          |
| Beckn protocol overview                                  | [docs.beckn.io](https://docs.beckn.io/introduction-to-beckn/beckn-protocol)                                                                |
| Universal Value-Exchange Fabric                          | [docs.beckn.io](https://docs.beckn.io/introduction-to-beckn/fabric-the-value-exchange-infrastructure)                                      |
| Catalog publishing reference                             | [docs.beckn.io](https://docs.beckn.io/introduction-to-beckn/fabric-the-value-exchange-infrastructure/publish-catalogs-using-catalg)        |
| Fabric Registry reference                                | [docs.beckn.io](https://docs.beckn.io/introduction-to-beckn/fabric-the-value-exchange-infrastructure/build-trusted-networks-using-registr) |

---

_Copyright © 2026 Networks for Humanity Foundation. Licensed under CC-BY-NC-SA 4.0 International._
