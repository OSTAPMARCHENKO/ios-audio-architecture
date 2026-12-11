# Downloads

Downloads owns transfer tasks, progress, and the index of saved audio. Its lookup takes an audio item ID, so one saved file can serve entries in several playlists.

| Operation | Behavior |
| --- | --- |
| Save | Start the transfer and publish progress. Mark the item ready only after the transfer finishes and the local file passes validation. |
| Cancel | Cancel the task and clean up its partial file. Ignore a completion from the canceled task. |
| Look up a saved item | Return a usable local resource if one exists. A missing or corrupt file counts as unavailable, so the source resolver can try streaming. |
| Remove | Remove the saved copy and update its availability record. |
| Restore after launch | Reconcile the index with files on disk and active transfers before reporting availability. |

**Cache policy.** Temporary audio and explicit downloads have separate storage limits. Routine cache cleanup preserves the episodes a listener saved for offline use.

[Download flow](../flows.md#5-save-audio-offline) · [File and transfer adapters](../providers.md)
