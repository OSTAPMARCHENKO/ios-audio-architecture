# Architecture decisions

| Decision | Reason | When to revisit |
| --- | --- | --- |
| **ADR-001. One playback session per app** | The collection screen, mini player, and Now Playing control the same queue. | A preview player or second independent session becomes a requirement. |
| **ADR-002. Read metadata from the local store** | Library rows appear from cache, then update through the same query after a refresh. | A prototype can use an in-memory implementation if it has no offline requirement. |
| **ADR-003. Keep the audio ID separate from its URL** | The ID stays stable when a stream URL expires. | If resolving the URL delays the first sound, measure whether prefetching it helps. |
| **ADR-004. Store explicit downloads separately from temporary audio** | An episode saved for a trip survives routine cache cleanup. | Offline licensing or download quotas change how long a saved copy can remain available. |
| **ADR-005. Include collection and entry IDs in Play** | The same track can appear twice in one playlist or in different playlists. The IDs preserve the starting point and collection history. | A direct link starts playback outside a collection and needs a default queue. |
| **ADR-006. Inject dependencies at launch** | Each module declares what it needs. Tests can replace the engine, client, or store independently. | An interface adds indirection without isolating a dependency or enabling a test. |
| **ADR-007. Give each piece of state one owner** | Playback changes the queue. Every screen observes the same result. | A new operation needs to update two pieces of state together. |
| **ADR-008. Start with logical modules** | Boundaries and tests can exist before the project needs separate Swift targets. | A module needs enforced imports, independent builds, or reuse in another app. |

A decision entry records the choice, its reason, and the condition that would change it. When a decision is superseded, link its replacement and update the affected flow.
