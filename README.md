# INNERSPACE
## Proprietary Modular Software Infrastructure

**Independent software products. Explicit SDK and adapter boundaries. One integrated infrastructure suite.**

Innerspace is an integrated infrastructure suite assembled from independently developed software products.

Its architecture uses product-owned capabilities, SDKs, adapters, endpoints and explicit integration contracts. Products retain their separate identities, responsibilities and authority boundaries.

**This repository is a presentation portfolio only. It does not distribute software or grant an open-source or commercial license.**

### Portfolio navigation

- [Executive Overview — Corporate Technology Brief](EXECUTIVE_OVERVIEW.md)
- [Architecture Overview — Product Ownership and Integration](ARCHITECTURE_OVERVIEW.md)
- [Engineering Evidence — Accepted Checkpoints and Integrity References](ENGINEERING_EVIDENCE.md)
- [Licensing, Rights, and Controlled Access](LICENSING_AND_ACCESS.md)
- [Potential Real-World Robotics Applications — Concept, Not Deployment](ROBOTICS_APPLICATION_CONCEPT.md)

## Technology Portfolio

| Product | Engineering Domain |
| --- | --- |
| **KZip** | Durable infrastructure, archive/node operations and native interfaces |
| **KyleDaemon** | Memory infrastructure, contextual Pins for automatic context-triggered recall, and signed task/worker coordination |
| **KyleDaemon Audio (KDA)** | Native audio endpoint, SDK and integration adapters |
| **KyleDaemon LLM** | Memory client/workbench, source selection and endpoint integration |
| **Vivian** | Spatial reference infrastructure, mapping and coordinate-aware SDK |
| **SEER** | Independent visual intelligence product with a versioned SDK, supported local interface, structural/color recognition and temporal visual continuity |
| **KyleDaemon MVP** | Original source baseline and reference foundation |
| **Houston** | Signed operator control, durable requests, reconnect and worker lifecycle over KZip |
| **In Utero** | Full-stack reference application demonstrating interoperability |

## Business and integration proposition

Innerspace provides a set of **independently managed infrastructure products** that can be evaluated and integrated through defined SDKs, endpoints and application-owned adapters. The combined reference implementation demonstrates that these boundaries can coexist within a demanding simulation environment, without claiming that the same integration is already certified for unrelated industries.

**For business and technical reviewers:** start with the [Executive Overview](EXECUTIVE_OVERVIEW.md) for capabilities, evidence boundaries and potential evaluation pathways. This is a documentation-only portfolio; implementation repositories and underlying verification records remain private, and this presentation does not grant software access.

## Visual technology architecture

```mermaid
flowchart TB
    subgraph Products["INDEPENDENT PRODUCT SURFACES"]
        direction LR
        KZ["KZip"]
        KD["KyleDaemon"]
        AU["KDA Audio"]
        LM["KyleDaemon LLM"]
        VI["Vivian Spatial"]
        SE["SEER Visual Intelligence"]
    end
    BASE["KyleDaemon MVP<br/>source baseline"] -. "heritage" .-> KD
    KZ --> HOU["Houston · operator control"]
    HOU --> API
    KZ --> API["Product SDKs, endpoints & explicit contracts"]
    KD --> API
    AU --> API
    LM --> API
    VI --> API
    SE --> API
    API --> AD["Application-owned adapters & authority"]
    AD --> REF["In Utero<br/>full-stack reference application"]
    AD -. "possible licensed integrations" .-> OTH["Other domains<br/>(not claimed as delivered)"]
```

This is an **integration overview**, not a runtime dependency diagram. Each product remains independently owned, and In Utero is an application consuming the stack—not the stack itself. [Explore the visual architecture and product boundaries](ARCHITECTURE_OVERVIEW.md).

## How the products fit together

Independent providers expose capabilities through their own endpoints and SDK contracts. Adapters connect these capabilities to a consumer application without transferring product ownership or application authority.

**In Utero** is a UE/Cesium-based reference implementation demonstrating interoperability. It is not the reason the independent infrastructure products exist, and its game-domain acceptance does not authorize physical-world operations.

[Houston](https://github.com/Cuebster/Houston) adds signed operator control, durable requests and recovery over KZip. In Utero uses its reference adapter for worker recall and archive. Unreal and Cesium retain world authority.

## Accepted native intelligence and physical behavior — November 30, 2026

The accepted reference application now combines **automatic contextual recall, image-derived visual recognition and guarded native behavior**. Y7 demonstrated simulated physical seating/release, acquisition, loaded transport and unloading, followed by contextual intelligence integration and accepted native decision delivery. Red Gray demonstrated retained physical encounters, live visual/Pins-informed patrol influence, movement notice, experienced pause/assessment and resumption of its original patrol.

The final owner-reviewed Red Gray run recorded **13 ms native notice**, **55 ms maximum distance to a real observation across the required retained windows**, and **0.7343 cm authoritative/client pose agreement**. The original 100 ms observation and 20 cm pose requirements remained intact. These are results of a bounded run, not universal timing or accuracy guarantees. Native player movement and observation acquisition operated together; signed return preserved the original identity, active lease and four accepted history records.

SEER's expanded SDK adds composable edges, contours, shapes, silhouettes, contrast, color patterns and structural descriptors, plus bounded multiview references and temporal continuity. Unknown, ambiguous and uncertain observations need not force recognition. Verified recognition remains bounded by actual tested imagery; universal recognition and autonomous learning are not claimed.

See [accepted measurements and development roadmap](ENGINEERING_EVIDENCE.md#november-30-2026-native-integration-and-physical-acceptance) and [product ownership](ARCHITECTURE_OVERVIEW.md#contextual-and-visual-intelligence). The Master Intelligence Plan remains in progress.

## Initial contextual recall and visual intelligence — historical M2/M3 scope

Two additional development milestones now extend the existing stack. **KyleDaemon contextual Pins** can automatically surface an associated retained memory reference when matching context arrives, without an operator issuing a separate retrieval query for each match. Retrieval remains selective and bounded; recalled information does not authorize an action.

**SEER** is an independent visual intelligence product with a versioned SDK and supported local request/response interface. Its initial verified slice indexes retained visual experiences by reference and recognizes bounded view similarity from actual image pixels. Through the In Utero-owned reference adapter, a matching retained-media cue automatically surfaced its associated catalog reference using the same Pins SDK; the unrelated negative cue triggered no retrieval.

Those initial M2/M3 results established an **offline reference capability**. The later November 30 native integration described above separately establishes bounded application behavior; neither milestone establishes general scene understanding or learning. Product contracts remain provider-neutral; capture mechanisms, map providers and application authority stay behind supported adapters. See [architecture and ownership](ARCHITECTURE_OVERVIEW.md#contextual-and-visual-intelligence) and [measured scope and next milestone](ENGINEERING_EVIDENCE.md#contextual-and-visual-intelligence-milestones).

## Candidate real-world applications

A supervised **robotics-assisted moving and materials-handling service** is one potential application for independently licensed Innerspace components. This is a future integration concept, **not an accepted physical robot deployment or workplace safety claim**. Real hardware requires separate sensing, control, protective systems, risk assessment and field validation. See the [robotics application concept](ROBOTICS_APPLICATION_CONCEPT.md).

## Engineering demonstration

Build220 and Build221 established documented integration, packaging, and reconciliation checkpoints. KZip and KyleDaemon Audio have accepted standalone native packages; other published product repositories may represent source/interfaces that still depend on the accepted master distribution for complete offline runtime reconstruction.

See the [engineering evidence overview](ENGINEERING_EVIDENCE.md) for the accepted scope and integrity references. The underlying verification receipts are retained privately and have not been presented here for independent public inspection.

## Development media and soundtrack

- **Existing engineering videos and screenshots:** [Owner-maintained Innerspace / In Utero development media on Facebook](https://www.facebook.com/KyleDanielWebster). Footage and images stay at the original source; access to individual posts depends on Facebook visibility settings.
- **IN UTERO — Martian Lemonade (15 game tracks, 42 minutes):** [Listen on YouTube Music](https://music.youtube.com/playlist?list=PLH9RptlOAhk4). Creator-curated game soundtrack playlist. This music archive does not imply that the tracks are integrated into the live game Director.
- **Martian Lemonade — full-album files:** [Owner-hosted Google Drive stream and download folder](https://drive.google.com/drive/folders/1LpsiEei76iLl5-PxSwKIiqCnoRcK7y8M?usp=sharing). The owner describes these as high-bitrate downloadable tracks; file access depends on Drive sharing permissions.
- **IN UTERO — Second Album: Work-in-Progress Preview:** [Listen on YouTube Music](https://music.youtube.com/playlist?list=PLNcAykkj6OPY) · [Play/download on Google Drive](https://drive.google.com/drive/folders/1i-elKuDKMrIfDurgFTl9oquByZsF6I8W?usp=sharing). An early preview of the second In Utero album, currently approximately halfway complete. More tracks are coming; the final track selection and running order are still in development.

These external links are for presentation and context, not independent certification or software distribution.

## Commercial positioning and availability

Innerspace is presented as proprietary technology intended for **controlled commercial licensing and authorized technical evaluation**. Publication of a product description, screenshot, or engineering summary is not permission to use, reproduce, deploy, or redistribute the underlying software.

An approved business inquiry channel and evaluation terms will be provided separately; **no public access to implementations or trial endpoints is offered through this repository**.

Individual capability descriptions and acceptance records are not claims of universal production readiness, industrial certification, or security certification. Rights and access are described in [Licensing and Access](LICENSING_AND_ACCESS.md).
