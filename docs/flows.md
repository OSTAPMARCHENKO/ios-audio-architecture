# Library and playback flows

The library opens from local metadata. Selecting an entry starts a playback session. Source resolution, buffering, and offline transfers each have their own flow.

## 1. Open the library

```mermaid
sequenceDiagram
    autonumber
    participant UI as Screen
    participant C as Catalog
    participant DB as Local database
    participant API as Catalog API
    UI->>C: Observe the list and refresh
    C->>DB: Observe the local query
    DB-->>C: Cached list, if available
    C-->>UI: Show the cache or a loading state
    C->>API: Request the first page
    alt The request succeeds
        API-->>C: Page and cursor
        C->>DB: Write the changes
        DB-->>C: Updated list
        C-->>UI: Show the updated list
    else The request fails
        API-->>C: Error
        C-->>UI: Keep cached items and offer a retry
    end
```

The screen receives cached and refreshed rows through the same database query. A sort change starts a fresh query. Catalog ignores old responses and reuses any pending request for the same query and cursor.

## 2. Play a collection entry

```mermaid
sequenceDiagram
    autonumber
    participant UI as Screen
    participant P as Playback
    participant C as Queue reader
    participant S as Source resolver
    participant E as Audio engine
    UI->>P: Play this collection entry
    P->>C: Read entries starting at the selection
    C-->>P: Queue entries and audio item IDs
    P->>P: Set up the session and queue
    P->>S: Resolve the audio item ID
    S-->>P: Local file or stream URL
    P->>E: Start at the chosen position
    E-->>P: Started and progress events
    P-->>UI: Publish playback state
```

The Play command identifies the collection and entry. In a new session, a music track starts at zero. An unfinished episode can resume from the progress store. The mini player and Now Playing observe the same session.

## 3. Resolve an audio source

```mermaid
flowchart TD
    A["Playback needs a source"] --> B{"Is there a usable download?"}
    B -->|"Yes"| L["Use the local file"]
    B -->|"No"| R["Request an HLS URL"]
    L --> P["Pass the source to the engine"]
    R -->|"URL received"| P
    R -->|"Request failed"| E["Report the error and available actions"]
    classDef ready fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef problem fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class P ready
    class E problem
```

A usable download works in airplane mode. If a stream URL expires, Playback requests a new one and resumes from the current position only if the attempt is still active. Temporary failures have a limited retry count. Access denial produces a separate error.

## 4. Handle buffering

```mermaid
flowchart TD
    B["The engine reports buffering"] --> A{"Does audio arrive again?"}
    A -->|"Yes"| I{"Does the user still want to play?"}
    I -->|"Yes"| P["Resume playback"]
    I -->|"No"| S["Stay paused"]
    A -->|"Loading failed"| E["Offer retry or skip"]
    classDef ready fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef problem fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class P,S ready
    class E problem
```

Playback tracks play intent separately from the engine's buffer state. A Pause command during buffering remains in effect when data returns.

At the end of an item, Playback advances the queue. At the end of a loaded page, it checks the continuation cursor before declaring the queue finished. To shuffle a full collection, the queue needs all entry IDs or a shuffled order from the server.

## 5. Save audio offline

```mermaid
flowchart TD
    A["User taps Download"] --> D["Downloads tracks the task and progress"]
    D -->|"Finished"| B{"Is the file usable?"}
    D -->|"Canceled"| C["Remove the partial file"]
    B -->|"Yes"| R["Update the index · ready offline"]
    B -->|"No"| E["Report the error and allow a retry"]
    classDef ready fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef problem fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class R ready
    class E problem
```

After a restart, Downloads checks the index against files and active tasks. Clearing the temporary cache preserves explicit downloads. Removing a saved item also updates its availability record.

[Tests for these transitions](testing.md)
