# My architecture decisions

These are my starting choices. I revisit them when a specific app needs something different.

| What I do | Why | When I revisit it |
| --- | --- | --- |
| **ADR-001. Keep one playback session per app** | The collection, mini player, and Now Playing control the same queue. | If I need a separate preview player or a second independent session. |
| **ADR-002. Read metadata from the local database** | The library opens from the cache, and fresh data comes through the same database query. | If the prototype can skip caching, I'll start with a simpler implementation of the same interface. |
| **ADR-003. Keep the track ID separate from the URL** | The ID is stable, and the URL can expire. | If a second request delays the first sound, I'll measure whether fetching the URL ahead of time helps. |
| **ADR-004. Keep downloads separate from the cache** | An episode saved for a trip should survive routine cache cleanup. | If there are offline licensing limits or I need a separate download quota. |
| **ADR-005. Pass collection context with Play** | The same track can be in two playlists. The queue and last played time depend on where playback started. | When I add a direct link, I'll decide what queue to use without a collection. |
| **ADR-006. Inject dependencies at launch** | I can see what a module uses and replace the engine, network, or store in tests. | If an adapter adds code without protecting a boundary or helping tests, I'll simplify the interface. |
| **ADR-007. Give each piece of state one owner** | Screens read one queue, and Playback is the only module that changes it. | If two pieces of state must change together, I'll decide who owns that operation. |
| **ADR-008. Start with logical modules** | I can define boundaries and tests before I split the app into Swift targets. | I'll move a module into its own target when I need enforced imports, a separate build, or reuse. |

For a new decision, I record what changed, why I chose it, and what would make me revisit it. If I replace an earlier decision, I link to the new one and update the flow it affects.
