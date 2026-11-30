# INNERSPACE — Visual Technology Overview

**Corporate architecture summary · Proprietary technology · No software distribution**

Innerspace brings distinct software product lines together using explicit interfaces, SDKs, adapter contracts, and owner-controlled execution boundaries. The products retain their own identity, responsibilities, state, and development histories. **In Utero is one demonstrated application of the stack—not the reason the infrastructure products exist.**

## Architecture at a glance

```mermaid
flowchart TB
    subgraph Products["INDEPENDENT PRODUCT LINES"]
        direction LR
        KZ["KZip<br/>Durable infrastructure / native interfaces"]
        KD["KyleDaemon<br/>Memory endpoint / signed worker fabric"]
        KDA["KyleDaemon Audio<br/>Native audio SDK / endpoint"]
        LLM["KyleDaemon LLM<br/>Source-selected client / workbench"]
        VI["Vivian<br/>Spatial-reference SDK / endpoint"]
        SE["SEER<br/>Visual intelligence SDK / local interface"]
    end

    MVP["KyleDaemon MVP<br/>Original source baseline"]:::baseline
    MVP -. "source lineage, not a deployed runtime claim" .-> KD

    subgraph Integration["INNERSPACE — COMPOSITION BOUNDARY"]
        direction TB
        IFACES["Product-owned interfaces<br/>SDKs · endpoints · client surfaces"]:::boundary
        CONTRACT["Explicit shared contracts<br/>Requirements · mapping · verification"]:::boundary
        ADAPT["Application-owned adapters<br/>Authorization and state boundaries"]:::boundary
        IFACES --> CONTRACT --> ADAPT
    end

    KZ --> HOU["Houston · operator control"]
    HOU --> IFACES
    KZ --> IFACES
    KD --> IFACES
    KDA --> IFACES
    LLM --> IFACES
    VI --> IFACES
    SE --> IFACES

    subgraph Reference["DEMONSTRATED REFERENCE CONSUMER"]
        IU["In Utero<br/>Unreal Engine / Cesium"]:::reference
        STATE["Game/world authority<br/>remains with the application"]:::reference
        IU --> STATE
    end

    ADAPT --> IU
    ADAPT -. "potential, separately authorized integration" .-> OTHER["Other application domains<br/>not represented as delivered"]:::future

    classDef baseline fill:#f1f5f9,color:#334155,stroke:#64748b,stroke-width:1px;
    classDef boundary fill:#e0f2fe,color:#0c4a6e,stroke:#0284c7,stroke-width:1.5px;
    classDef reference fill:#ecfdf5,color:#065f46,stroke:#059669,stroke-width:1.5px;
    classDef future fill:#faf5ff,color:#581c87,stroke:#a78bfa,stroke-dasharray:4 3;
```

**Diagram interpretation:** The arrows show an architectural *integration pattern*, not mandatory runtime dependencies between every product. Consumers use the capabilities they require. No arrow represents a transfer of software ownership, authorization, or authoritative application state.

## Houston and the reference world

```mermaid
flowchart TB
    H["Houston · operator policy and journal"]
    K["KZip · signed transport"]
    A["In Utero · reference adapter"]
    U["Unreal / Cesium · world authority"]
    R["KZip Ark · snapshots"]
    H <-->|"requests and receipts"| K
    K <-->|"typed operations"| A
    A <-->|"world outcomes"| U
    A <-->|"archive and restore"| R
```

## Independent product responsibilities

| Repository / product line | Documented responsibility | Delivery distinction |
| --- | --- | --- |
| **KZip** | Durable infrastructure, archive/node operations, and native reference interfaces. | Accepted standalone native package. |
| **KyleDaemon** | Accepted CPU memory endpoint, signed task/worker fabric, and contextual Pins SDK for bounded automatic recall. | Existing complete memory-runtime reconstruction remains tied to the accepted distribution; the newer contextual SDK is separately verified offline. |
| **KyleDaemon Audio (KDA)** | Native audio endpoint, SDK, and bridge adapters. | Accepted standalone native package. |
| **KyleDaemon LLM** | Source-selected memory client/workbench, verified endpoint mapping, and selected export. | Published source/interfaces; offline runtime dependencies remain distinct. |
| **Vivian** | Spatial/reference-context SDK and endpoint with frame/unit-aware mapping. | Published source/interfaces; context is non-authoritative to the consuming application. |
| **SEER** | Independent visual intelligence, retained-experience references, bounded image-derived view recognition, versioned SDK and supported local interface. | Initial retained-media SDK and application-owned Python reference adapter verified; no native engine integration or behavioral influence claimed. |
| **KyleDaemon MVP** | Original source baseline and reference foundation. | Preserved source baseline; **not** an independently accepted new runtime endpoint. |
| **Houston** | Authorized operator requests, durable queue, reconnect and recovery through KZip. | SDK 0.1.0 and In Utero reference adapter verified on Windows. |
| **In Utero** | UE/Cesium reference application using independent product adapters. | Demonstrated integration; not a distribution of the suite or an authorization for physical-world operation. |

## Contextual and visual intelligence

**Memory must become relevant in context.** KyleDaemon owns the shared contextual Pins SDK. An application supplies a declared context event; an eligible matching association automatically invokes bounded retrieval of its exact retained reference. Nonmatching contexts do not retrieve. Current accepted state retains precedence, and recall grants no authority to act. The verified initial lifecycle is session-scoped; durable commitments across restarts remain a separate objective.

**SEER owns visual reference intelligence.** Existing authorized media acquisition supplies retained images or video frames. SEER indexes references to that visual experience and derives bounded retained-view similarity from pixels. It reuses the existing media infrastructure rather than creating a parallel recorder or duplicating original media per association. The supported initial endpoint is local request/response, not a publicly accessible hosted service.

```mermaid
flowchart LR
    MEDIA["Existing authorized media acquisition"] --> SEER["SEER<br/>Image-derived retained-view recognition"]
    SEER --> APP["Application-owned context adapter"]
    APP --> PINS["KyleDaemon contextual Pins<br/>Selective bounded recall"]
    PINS --> REF["Associated retained reference<br/>Information, not action authority"]
```

This path was exercised by the In Utero-owned **Python reference adapter**, using actual historical visual input with explicitly offline spatial and catalog context. A positive cue surfaced its exact associated catalog reference; the unrelated negative cue did not retrieve. It does not establish a deployed native game-engine capability or an experience-influenced action.

**Provider-neutral contracts.** SEER's independent product, SDK and interface remain independent of environment, operating platform, mapping provider and simulation engine. Shared contextual Pins and other independent products follow the same principle. Context carries explicit coordinate frames, units, timestamps and provenance. Media-relative frame times remain distinct from authoritative application or sensor times.

Cesium and Unreal are dependencies of the In Utero application, not SEER. A future robot's own adapter could use physical cameras, GNSS, Earth mapping or local positioning without making any of those providers part of the SEER core. This is an architectural boundary, not a claim that those hardware/platform integrations have already been verified.

Broader recognition, live/native integration, behavioral influence and actual learning remain separate future acceptance gates. Fixed associations, retained-view similarity and automatic retrieval alone do not establish learning.

## Integration rules that matter

1. **Independent product authority.** Each product retains control of its interfaces, dependencies, state, and distribution.
2. **Explicit contract boundaries.** A requested capability, compatible provider, caller adapter, execution authority, and accepted result are not interchangeable.
3. **Application-owned state.** A consumer decides what it can authorize and commit. In Utero's authoritative simulated world remains with its UE/Cesium application.
4. **No forced suite dependency.** The full-stack demonstration shows composition; it does not mean every product requires the game or that every consumer must use every product.
5. **Verification by accepted scope.** Build220/221 document selected integration and package acceptance, not unrestricted production readiness, industrial certification, or independently audited security.

## Evidence and access

The supporting Build220/Build221 and later contextual/visual milestone receipts remain privately retained. A summary of accepted checkpoints and receipt integrity references is in [Engineering Evidence](ENGINEERING_EVIDENCE.md).

This document is **an architectural overview, not a deployable specification, API reference, implementation guide, or software license**. Source code, SDK implementations, native binaries, proprietary internals, model weights, credentials, and full evidence packages are not offered here.

Commercial evaluation and distribution require separate authorization; see [Licensing and Access](LICENSING_AND_ACCESS.md). An approved business inquiry contact will be published separately.

[Back to the Innerspace Portfolio](README.md).
