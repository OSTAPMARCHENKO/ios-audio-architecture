# How it works, step by step

I trace the usual path first: open the library, choose a track, hear audio. Then I look at how Playback finds a source, what happens when playback stalls, and how a file becomes available offline.

## 1. I open the library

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

The cache and fresh data reach the screen through the same database query. When I change the sort order, I start a new query and ignore responses from the old one. If a page request is already in flight, I reuse it instead of fetching the same cursor twice.

## 2. I press Play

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

I start a music track at zero in a new session. For an episode, I can use the saved position. Now Playing and the mini player observe the same session. Playback owns changes to the queue, source, and requested position.

## 3. I choose an audio source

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

I check the local copy first so saved audio can play in airplane mode. If the HLS URL expires, I request a fresh one. Before applying it, I check that it still belongs to the active playback request and use the current position to resume. I limit retries for temporary failures and report access denied separately.

## 4. The player runs out of buffered audio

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

I keep the user's intent separate from the engine's state. If I press Pause during buffering, the player stays paused when the data arrives. At the end of a track, I move to the next entry. If I've only reached the end of a loaded page, I extend the queue. I report the end of the queue once there are no more entries.

To shuffle a large collection, I need all the entry IDs or an order from the server. Shuffling just the loaded page would limit the shuffle to that page.

## 5. I save audio for offline listening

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

On restart, I check the index against the files and active tasks. I give the temporary cache its own limit so clearing it keeps files that I explicitly downloaded. When I delete a download, I remove the file and update the availability record.

I check these transitions in [module and integration tests](testing.md).
