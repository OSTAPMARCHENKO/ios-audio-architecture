# How I split the app into modules

For each module, I write down what state it owns, what it exposes, and what it depends on. A boundary is useful when I can test the module's rules on their own.

## 1. Who owns what

| Part | What I keep inside | What I expose |
| --- | --- | --- |
| **Catalog** | The library, collection entries, cursors, and cache refresh rules | Read or observe a list, refresh it, and load the next page |
| **Playback** | The session, queue, position, play intent, and source selection rules | Start an item, control playback, and observe playback state |
| **Downloads** | Download tasks, progress, the file index, quotas, and deletion rules | Start, cancel, or delete a download and check whether the file is ready |
| **Presentation** | SwiftUI, view models, navigation, and temporary screen state | User actions and views that display module state |
| **Adapters** | AVPlayer, HTTP, SQLite, and file system details | Implementations of the interfaces each module needs |
| **App Composition** | Creating and connecting components at launch | Configured dependencies for each module and screen |

I wire the app in one place. I create a single PlayerService there and give the relevant screens access to its commands and state. A view model lives with its screen. The queue and downloads can outlive the screen.

## 2. How I connect modules

When Playback needs the next page of the queue, it asks for entries through a small interface it owns. A queue adapter makes that request through Catalog. I give Playback the adapter at launch. In a test, I give it a fake that returns the pages I want to exercise.

```mermaid
flowchart TD
    P["Playback"] -->|"Needs"| R["Queue reader interface"]
    A["Queue adapter"] -.->|"Implements"| R
    A -->|"Requests a page"| C["Catalog"]
    T["Test fake"] -.->|"Implements"| R
    classDef module fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef port fill:#fef3c7,stroke:#b45309,color:#451a03
    class P,C module
    class R port
```

I use the same approach for the audio engine, local files, and API calls. Each interface has just the actions and data its caller needs. AVPlayerItem stays in the AVFoundation adapter, HTTP response models stay with the API client, and SQL and database records stay in storage. I pass IDs, simple values, and events across module boundaries.

- **Catalog** decides when to refresh local data. The API adapter handles HTTP and decoding.
- **Playback** decides what to play next and whether to retry. The engine reports when audio starts, pauses, buffers, or finishes.
- **Downloads** decides which files are ready and when to clear the cache. Adapters handle files and network requests.

## 3. Who changes state

| State | Owner | My rule |
| --- | --- | --- |
| Library metadata and order | **Catalog** | I write a refresh in one transaction. The UI receives the updated list through the observed local query. |
| Queue, selected entry, and play intent | **Playback** | I process state changes one at a time. After an asynchronous operation returns, I check that the request is still current. |
| Actual playback and progress | **Audio engine** | The engine reports events to Playback. Playback publishes one consistent state to the UI. |
| Local file availability | **Downloads** | I mark a file ready after validating it. At launch, I reconcile the index with the files and active tasks. |
| Last played time for a collection | **Catalog** | I update the collection after Playback confirms that audio started. I wire that event at launch. |
| Saved episode position | **Progress store** | Playback decides when to save. The adapter writes the value under the episode ID for the current user. |
| Scrubber position during a drag | **Presentation** | I keep the draft position and its entry ID in the UI. When the drag ends, I send the seek only if that entry is still current. |

I use rapid switching as a check on the boundary. If I select A, B, and then C, I cancel earlier requests and check the request ID before applying any late response. For two seeks on the same track, I check the seek command ID too. I serialize Playback state on an actor or the main actor, depending on the implementation.

## 4. How I put this into Swift

I start with logical modules, small interfaces, and separate tests. Playback is the first module I'd move into its own Swift target if I need the compiler to enforce import boundaries or want to reuse it. If dependencies form a cycle, I check who owns the rule. I keep the interface with the caller and wire the adapter that knows both sides at launch.

For a podcast app, I can swap the local progress store for one that syncs. Playback still asks for the position by episode ID, chooses where to start, and tells the engine what to do. If sync changes how I resolve conflicting progress, I record that in [my decisions](decisions.md).

Next I trace the [flows, step by step](flows.md).
