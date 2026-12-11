# Module boundaries and app composition

A module owns its rules and the state those rules change. Other parts of the app send commands, read values, or observe events through a small public interface.

## Ownership

| Part | Owns | Public interface |
| --- | --- | --- |
| [Catalog](modules/catalog.md) | Library metadata, collection order, cursors, and refresh policy | Observe a list, refresh it, or read an ordered page of entries |
| [Playback](modules/playback.md) | Session, queue, position, play intent, and source selection policy | Play, pause, seek, skip, and observe the session |
| [Downloads](modules/downloads.md) | Transfer tasks, progress, quotas, and the file index | Save, cancel, remove, or look up a usable local copy |
| Presentation | Navigation, view models, and temporary screen state | Sends user actions and displays published state |
| [Providers and adapters](providers.md) | Access to other modules, AVPlayer, HTTP, SQLite, and files | Implement the interfaces their callers need |
| App Composition | Component lifetimes and connections | Supplies configured modules and providers at launch |

## App Composition

At launch, App Composition creates the stores and platform adapters, builds Catalog and Downloads, then supplies their public interfaces to the providers used by Playback. It creates one `PlayerService` and passes its commands and state to the relevant view models. Closing a screen releases its view model. The queue and active downloads live on.

App Composition also connects Playback's audio-started event to Catalog. The event carries the collection context so Catalog can update the right collection's last-played time.

## Dependency direction

Playback defines the queue reader interface. The production adapter calls Catalog through its public interface. A test fake can satisfy the same contract with a fixed set of entries.

```mermaid
flowchart TD
    P["Playback"] -->|"Requires"| R["Queue reader interface"]
    A["Queue adapter"] -.->|"Implements"| R
    A -->|"Reads entries"| C["Catalog"]
    T["Test fake"] -.->|"Implements"| R
    classDef domain fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef port fill:#fef3c7,stroke:#b45309,color:#451a03
    class P,C domain
    class R port
```

The same boundary applies to engine events, file lookups, and API calls. IDs, simple values, and events cross module boundaries. AVPlayerItem stays in the AVFoundation adapter, HTTP response types stay in the API client, and database records stay in storage.

## Screen state and session state

The engine reports what the audio device is doing. Playback combines those events with the listener's latest command and publishes one session state. A view model observes that state and owns temporary UI values. For example, the scrubber keeps a draft position and entry ID during a drag. On release, it sends a seek only if the same entry is still current.

## Swift target boundaries

Logical modules and separate test suites are enough to start. A separate Swift target becomes useful when a module needs enforced import boundaries, independent builds, or reuse. Playback is a natural first candidate. If two modules need to import each other, move the small interface to its caller and connect the adapter in App Composition.

A podcast app can replace a local progress store with a synced store through the same interface. Playback still chooses when to save and where to resume. Any new rule for resolving conflicting positions belongs in the [architecture decisions](decisions.md).
