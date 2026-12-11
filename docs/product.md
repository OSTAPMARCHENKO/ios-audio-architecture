# Screen behavior

The first version covers the path from opening the library to playing and controlling an item. The same path should work on a weak connection and with downloaded audio offline. Search, recommendations, billing, and playlist editing can be added separately.

| Screen | Main actions | Empty, offline, and error states |
| --- | --- | --- |
| **Library** | Browse collections by date added or last played. Open a collection. | Show cached rows immediately. A paging error appears below existing rows. An empty library and a failed first request have distinct states, with Retry for the failed request. |
| **Collection** | Show artwork, title, and entries. Play starts at the first entry. Tapping a row starts at that occurrence. | Disable Play when empty. Mark playable items offline. If the collection was deleted, provide a route back to the library. |
| **Now Playing** | Show the current item, artwork, time, progress, and playback controls. Open from a collection or the mini player. | Show buffering, pause, or failure. At the end of the queue, keep the last item visible and offer Replay. |

Music starts at zero in a new session. Unfinished episodes resume at their saved position. The initial shuffle behavior applies to music. Once audio starts, Catalog updates the last-played time for the collection that launched the session.

The queue survives navigation because Playback outlives the screens. Restoring a session after a full restart also requires saving its entry, position, and queue context. Continuing audio in the background is a separate device behavior.

[Playback ownership](modules/playback.md) · [Library and player flows](flows.md)
