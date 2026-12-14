# Architecture (high level)

[← Back to overview](../README.md)

CIPHER is organized as **one platform, three capability domains and one security and governance control plane**. This page shows the shape of the system only; internal interfaces, rules and tuning are private.

```mermaid
flowchart LR
    V[Owner: voice or chat] --> U[Understand the turn in context]
    U --> B{Brain: automatic or owner's pick}
    B -->|automatic| F[Free AI services, then a local model]
    B -->|only when the owner asks| P[Paid AI service, spending limit]
    F --> T[Tool call proposed]
    P --> T
    T --> G[Policy + Owner Gate check]
    G -->|allowed| X[Execute]
    G -->|needs approval| A[Read back, wait for live confirmation]
    G -->|denied| D[Refuse and explain]
    A --> X
    X --> O[Check the real outcome]
    O --> E[(Tamper-evident evidence log)]
    O --> R[Answer: voice, captions, HUD visuals]
```

The diagram shows the design. Test results and open work for each control are in [Security first](security-first.md).

## Layers

| Layer | Role |
|---|---|
| **Identity** | CIPHER: one persistent identity across model switches, provider failures and restarts |
| **Intelligence Platform** | Shared services: conversation, voice, memory, model and provider routing, knowledge, tools, visual interaction, embodiment, scheduling |
| **Three capability domains** | Cybersecurity Intelligence, Human Empowerment, Resilience |
| **Security & Governance Control Plane** | The 14 controls ([Security first](security-first.md)) applied across the whole platform |
| **Extensions** | Models, tools, connectors and devices (e.g. Ciphlet) that extend CIPHER without redefining it |

## Design decisions

- **Understand first, then act.** The brain reads the whole turn in context and chooses actions through tool use. Keywords are meant to decide only instant controls such as stop, mute, standby and emergency stop. Some older rule-based code remains and is being replaced.
- **Honest about its brain.** CIPHER is designed to say which AI service it is using, when it is degraded, and when a request is beyond the free service.
- **Local where it matters.** Speech recognition, speech synthesis, image generation and the evidence log run on the Mac.
- **Presence.** A desktop embodiment and a holographic HUD show CIPHER's state and teaching visuals; visuals never cover his face and always close by voice or click.
