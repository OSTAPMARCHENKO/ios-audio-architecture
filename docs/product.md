# Three screens for the first version

The first path I want to build is simple: open the library, choose a collection, play something, and control it from the player. I use this path to check what happens on a weak connection and offline. Search, recommendations, billing, and playlist editing can wait.

| Screen | What I show | What I do in edge cases |
| --- | --- | --- |
| **Library** | The first screen. I list collections by date added or last played. | I show cached data right away. I put page loading errors at the end of the list. If there's no data, I distinguish an empty library from a failed request with a retry. |
| **Collection** | Artwork, title, and entries for a collection ID. Play starts at the first entry. Tapping a row starts at that entry. | I disable Play for an empty collection. Offline, I mark what can play. If the collection was deleted, I offer a way back. |
| **Now Playing** | Title, artwork, time, progress, and controls. It opens from a collection or the mini player. | I show buffering, pause, and errors. At the end of the queue, I keep the current item visible and offer to play it again. |

I start music at zero in a new session. I resume unfinished episodes from their saved position. I start with Shuffle for music only. When the same track is in two playlists, I update the last played time for the playlist it came from, once the audio engine confirms it started.

Playback keeps the queue when I move between screens. If I need it to survive a full app restart, I save the current entry, position, and queue context. I treat that as a separate requirement from playing while the app is in the background.

[Modules behind these screens](architecture.md)
