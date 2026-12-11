# Playback

One app-scoped `PlayerService` owns the session. Its state includes the queue, selected entry, position, and whether the listener wants to play. The mini player and Now Playing observe the same state.

| Event | Playback behavior |
| --- | --- |
| Play a collection entry | Read the queue from that entry. Resolve its audio item ID and pass the source to the engine. Start a music track at zero in a new session. Resume an unfinished episode from its saved position. |
| Audio starts | Publish the playing state and emit the originating collection ID so Catalog can update last played. |
| Pause during buffering | Record the pause intent. When data arrives, keep the session paused until another Play command. |
| Reach the end of an entry | Advance to the next entry. At a page boundary, ask the queue reader for more entries. The queue ends when there are no more entries or pages. |
| Switch entries or seek again | Cancel superseded work where possible. Before applying a result, check its request ID. A second seek on the same entry also supersedes the first seek. |
| Save episode progress | Write the current user's position under the episode ID through the progress store. The position is independent of the playlist that contained the episode. |

**State changes.** An actor or the main actor serializes Playback mutations. A result that comes back after an await still needs a request check. For example, if A resolves after the listener switches to B, the engine must receive only the command to start B.

[Source resolution and buffering](../flows.md#3-resolve-an-audio-source) · [Playback race test](../testing.md#late-source-response)
