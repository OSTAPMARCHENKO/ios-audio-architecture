# Data models and API notes

These are the values my [modules](architecture.md) need and the responses I expect from my backend.

## Models

| Model | Minimum fields | What I use it for |
| --- | --- | --- |
| **CollectionSummary** | ID, kind, title, artwork, item count | The library row and collection header |
| **LibraryEntry** | User ID, collection ID, date added, last played time | A user's relationship to a collection |
| **CollectionEntry** | Entry ID, collection ID, audio item ID, position | The order of a collection, including repeat entries for the same track |
| **PlayableItem** | ID, track or episode, title, duration, creator, artwork | Audio metadata that can outlive a stream URL |
| **PlaybackSource** | Audio item ID, local resource or manifest URL, optional expiry | The audio source for a playback attempt |
| **PlaybackSession** | Session ID, collection context, current entry, position, queue, state | The shared state shown by the player UI |
| **DownloadRecord** | Audio item ID, status, local resource, size | Whether a saved copy is available |
| **EpisodeProgress** | User ID, episode ID, position, last updated time, completion | Where to resume a podcast episode |

For Play from a collection, I pass the collection ID and the **entry ID**. If the same track appears twice, the entry ID tells me which occurrence to start from. I use the audio item ID to resolve the file or stream.

## Requests I need

| Request | Response | When I use it |
| --- | --- | --- |
| `GET /me/library?sort=&cursor=&limit=` | A page of library entries with summaries and `nextCursor` | Opening or scrolling the library |
| `GET /collections/{id}` | Collection summary and details | Opening a collection directly or refreshing its header |
| `GET /collections/{id}/items?cursor=&limit=` | Ordered entries with metadata and `nextCursor` | Loading a collection or extending the queue |
| `GET /items/{id}` | Track or episode metadata | Opening a direct link when I have no local record |
| `GET /items/{id}/playback` | HLS URL and an expiry if the URL is temporary | Streaming audio or renewing access |
| `PUT /me/episodes/{id}/progress` | Accepted position or record version | Syncing progress if I add that feature |

I sort the library on the server because it has the whole list. I add a tie breaker such as an ID for items with the same timestamp. If paging needs a consistent snapshot, I agree on a version or cursor expiry rule with the backend. When the sort order changes, I discard the old cursor and ignore responses for that query.

I work out content rights, DRM, and access to HLS segments when I know the needs of the app. Here I'm keeping track of the data that playback needs.

[Where these requests and values show up in the flows](flows.md)
