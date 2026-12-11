# Test strategy

Module tests run the rules with controlled dependencies. Integration tests cover boundaries where HTTP decoding, database transactions, or file operations matter. Device checks cover behavior that depends on iOS or actual network conditions.

## Module tests

| Subject | Test dependencies | Expected behavior |
| --- | --- | --- |
| **Playback** | Fake engine, queue pages, and episode progress | Playback can start at the second occurrence of a track. An episode resumes at its saved position. A pause during buffering remains in effect. |
| **Source resolution** | Controlled local lookup and Playback API client | A usable download skips the API call. An unusable file falls back to streaming. A renewed URL resumes at the right position only for the active request. |
| **Catalog** | In-memory store and controlled API responses | Cached data appears first and survives a failed refresh. Fetching a page twice preserves unique entries. A stale sort query cannot change the new list. |
| **Downloads** | Fake transfer client, file store, and index | A file becomes ready after validation. A late completion cannot undo Cancel. Clearing the cache preserves explicit downloads. |
| **Presentation** | Module state streams and command recorders | The UI reflects pause, buffering, and failure. Finishing a scrub sends a seek only if the displayed entry is still current. |

### Late source response

```mermaid
sequenceDiagram
    autonumber
    participant T as Test
    participant P as Playback
    participant S as Fake source resolver
    participant E as Fake audio engine
    T->>P: Play A
    P->>S: Resolve A
    T->>P: Play B before A is ready
    P->>S: Resolve B
    S-->>P: Return B first
    P->>E: Start B
    S-->>P: Return A late
    P->>P: Ignore the stale response
```

The fake controls the response order. The assertions check that B remains active and that the engine received exactly one start command, for B. The test needs no timer or network connection.

## Integration tests

| Boundary | Setup | Expected behavior |
| --- | --- | --- |
| Catalog and SQLite | Real adapter with a temporary database | A transaction updates entries and their order together. |
| Catalog and HTTP | Real client and decoder with controlled HTTP responses | The adapter returns the expected cursor and handles request failures and unknown content types. |
| Playback and Downloads | Local lookup adapter with temporary files | A missing or corrupt file is reported as unavailable. |
| Playback and Catalog | Queue adapter with both modules and controlled dependencies | The next page belongs to the same collection and preserves order and entry IDs. |
| App Composition | Assembled modules with controlled platform adapters | Play from a collection and Pause from Now Playing control one session. Confirmed playback updates the originating collection. |

## Device checks

- Open a collection, start playback, and move between the mini player and Now Playing. Both show the same item and position.
- Save an episode, record its progress, close the app, and reopen it in airplane mode. Play the local copy from the saved position.
- Start a stream on a weak connection. Pause during buffering and let connectivity recover. Audio stays paused.
- Check interruptions and headphone changes. If background playback is in scope, also check lock-screen controls and audio while the app is in the background.

[Build order](roadmap.md)
