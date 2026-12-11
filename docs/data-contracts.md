# Data models and API contracts

The models below carry identifiers, metadata, and playback state across [module boundaries](architecture.md). The endpoints describe a proposed backend contract.

## Models

| Model | Minimum fields | Purpose |
| --- | --- | --- |
| **CollectionSummary** | ID, kind, title, artwork, item count | Library row and collection header |
| **LibraryEntry** | User ID, collection ID, date added, last-played time | A user's relationship to a collection |
| **CollectionEntry** | Entry ID, collection ID, audio item ID, position | An occurrence of a track or episode in an ordered collection |
| **PlayableItem** | ID, kind (track or episode), title, duration, creator, artwork | Audio metadata with a stable identity |
| **PlaybackSource** | Audio item ID, local resource or manifest URL, optional expiry | The local file or stream for one playback attempt |
| **PlaybackSession** | Session ID, collection context, current entry, position, queue, state | Shared state observed by the player UI |
| **DownloadRecord** | Audio item ID, status, local resource, size | Availability of a saved copy |
| **EpisodeProgress** | User ID, episode ID, position, last updated time, completion | Resume position for a podcast episode |

A Play command carries the collection ID and **entry ID**. Two occurrences of the same track have different entry IDs. Their **audio item ID** is the same, so both can resolve to the same download or stream.

## Endpoints

| Request | Response | Used for |
| --- | --- | --- |
| `GET /me/library?sort=&cursor=&limit=` | Library entries with summaries and a continuation cursor | Opening or scrolling the library |
| `GET /collections/{id}` | Collection details | Opening a collection directly or refreshing its header |
| `GET /collections/{id}/items?cursor=&limit=` | Ordered entries with metadata and a continuation cursor | Loading a collection or extending the queue |
| `GET /items/{id}` | Track or episode metadata | Opening a direct link when no local record exists |
| `GET /items/{id}/playback` | HLS URL and an expiry if the URL is temporary | Streaming audio or renewing access |
| `PUT /me/episodes/{id}/progress` | Accepted position or record version | Optional progress sync across devices |

The server sorts the whole library and uses a stable tie-breaker, such as collection ID, for equal timestamps. A cursor belongs to one query and sort order. If the product requires consistent paging while the library changes, the API needs a snapshot version or a cursor expiry rule.

Content rights, DRM, and access to HLS segments depend on the streaming service.
