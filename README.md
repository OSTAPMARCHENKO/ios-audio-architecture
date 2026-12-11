# Music and podcast apps for iOS

Architecture notes for an app that browses a library, streams audio, and plays saved tracks or episodes offline. Three modules own the core behavior. **Catalog** owns what appears in the library, **Playback** owns the current session and queue, and **Downloads** owns saved audio.

## Architectural approaches

| Approach | Where it helps |
| --- | --- |
| Modules with a single responsibility | Catalog can change its sorting rules without touching Playback. Downloads can change its file layout without changing either module. |
| One playback session, observed by every screen | The collection screen, mini player, and Now Playing send commands to the same `PlayerService`. Pausing in one place updates all three. |
| Small interfaces and dependency injection | Playback asks for queue entries, a playable source, and an audio engine. App Composition supplies the real providers at launch. Tests can supply a fixed queue or an engine that buffers on demand. |
| Local-first reads | Catalog shows cached metadata while it refreshes. For audio, the source resolver checks for a usable download before requesting a stream URL. A saved episode can start in airplane mode. |
| Serialized playback commands | Playback handles state changes one at a time and checks which request is current. A late response for track A cannot replace track B after the listener switches tracks. |

## Architecture map

Read each arrow as “calls.” Blue boxes are modules. The labels on the arrows name the operation or interface. App Composition connects these parts at launch.

```mermaid
flowchart TD
    UI["SwiftUI views and view models"]
    P["Playback · PlayerService"]
    C["Catalog"]
    D["Downloads"]
    S["Source resolver"]
    E["Audio engine · AVPlayer"]
    H["Playback API"]
    CS["Catalog API and SQLite store"]
    FS["Transfer client and file store"]
    UI -->|"Browse"| C
    UI -->|"Play or pause"| P
    UI -->|"Save or remove"| D
    P -->|"Queue reader"| C
    P -->|"Resolve audio ID"| S
    P -->|"Start or seek"| E
    S -->|"Check local file"| D
    S -->|"Request stream URL"| H
    C -->|"Refresh and cache"| CS
    D -->|"Transfer and validate"| FS
    classDef domain fill:#dbeafe,stroke:#2563eb,color:#172554
    class C,P,D domain
```

**A tap on Play.** The screen passes a collection ID and entry ID to `PlayerService`. The queue reader gets the entries from Catalog. The source resolver looks up the selected audio item in Downloads and falls back to the Playback API if needed. AVPlayer starts the source and reports when audio actually begins. Playback then publishes the playing state to the screens.

## Component reference

| Component | Details |
| --- | --- |
| [Catalog](docs/modules/catalog.md) | Library order, cache refresh, pagination, and queue entries |
| [Playback](docs/modules/playback.md) | PlayerService, queue position, play intent, and episode progress |
| [Downloads](docs/modules/downloads.md) | Transfers, file validation, and offline availability |
| [Providers and adapters](docs/providers.md) | Queue reader, source resolver, audio engine, API clients, and stores |
| [Presentation and App Composition](docs/architecture.md) | Screen state, module boundaries, and how dependencies are wired |

## Design and verification

[Playback and library flows](docs/flows.md) · [Test cases](docs/testing.md) · [Data models and API contracts](docs/data-contracts.md) · [Screen behavior](docs/product.md) · [Architecture decisions](docs/decisions.md) · [Build order](docs/roadmap.md)

Design reference: [Andrey Tech’s iOS system design interview](https://www.youtube.com/watch?v=7To_oZqqWis).
