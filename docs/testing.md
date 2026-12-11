# How I test the architecture

I start with rules that should work the same way in any UI. I run the module with fakes for its external dependencies. I use real adapters in integration tests where HTTP, database behavior, or files matter. I save the checks that depend on iOS, audio routes, or actual network conditions for a device.

## 1. Rules inside each module

| What I test | What I substitute | What should happen |
| --- | --- | --- |
| **Playback** | A fake engine, known queue pages, and saved episode positions | I can start at the second occurrence of a track. An episode resumes at the saved position. Pause survives buffering. |
| **Source selection** | A download index and a playback API client with controlled responses | A ready download resolves without an API call. An unusable file falls back to streaming. A renewed URL resumes at the right position if the request is still current. |
| **Catalog** | An in-memory store and controlled API responses | Cached data comes first and survives a failed refresh. Fetching the same page doesn't duplicate rows. A stale sort query can't change the new list. |
| **Downloads** | A fake downloader, file store, and index | A download becomes ready after validation. A late completion can't undo Cancel. Clearing the cache keeps explicit downloads. |
| **Presentation** | Module state streams and commands | The screen reflects pause, buffering, and failure. A seek is sent after a drag only if it's still for the same entry. |

### The first race condition I want to cover

```mermaid
sequenceDiagram
    autonumber
    participant T as Test
    participant P as Playback
    participant S as Fake source resolver
    participant E as Fake audio engine
    T->>P: Play A
    P->>S: Resolve A
    T->>P: Immediately play B
    P->>S: Resolve B
    S-->>P: Return B first
    P->>E: Start B
    S-->>P: Return A late
    P->>P: Ignore the stale response
```

I control the order of responses directly. At the end, I check that B is active and that the engine was never told to start A. The test runs without the network, AVPlayer, or timers.

## 2. Where modules meet

| Boundary | What I run | What I check |
| --- | --- | --- |
| **Catalog → SQLite** | The real adapter with a temporary database | One transaction updates collection entries and their order together. |
| **Catalog → HTTP** | The client and decoder with controlled HTTP responses | The cursor, request failures, and unknown content types produce the expected results. |
| **Playback → Downloads** | The file lookup adapter with temporary files | A deleted or corrupt file is no longer reported as usable. |
| **Playback → Catalog** | The queue adapter and both modules with fake dependencies | The next page belongs to the right collection. It preserves order and entry IDs. |
| **App Composition** | The assembled modules with controlled adapters | Play from a collection and Pause from Now Playing control one session. Confirmed playback updates the collection it started from. |

## 3. On a device

I go through the three screens once. I close and reopen the app, turn on airplane mode, and play a saved episode. I also check a weak connection, a phone call, headphone changes, the lock screen, and background playback if it's in scope.

I use these checks to decide the [build order](roadmap.md).
