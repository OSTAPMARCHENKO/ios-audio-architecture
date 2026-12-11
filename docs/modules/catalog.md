# Catalog

Catalog owns the library and the ordered entries in each collection. Screens observe its lists. Playback reads those same entries through the queue reader.

| Operation | Behavior |
| --- | --- |
| Open the library | Observe the local query first. Start a refresh. A successful response updates the store in one transaction, and the query emits the updated list. A failed refresh leaves cached rows visible. |
| Change the sort | Start a new query with its own cursor. Ignore late responses from the previous sort. The server orders the full result and uses a stable tie-breaker. |
| Read another page | Reuse an in-flight request for the same query and cursor. Preserve the server's entry order when storing the page. |
| Read a queue from a selection | Use the collection ID and entry ID to locate the selected occurrence. Return ordered entries, audio item IDs, and the continuation cursor. |
| Record a play | Update the originating collection's last-played time when Playback reports that audio started. A tap alone does not count as a play. |

**Boundary check.** A playlist can contain the same track twice. The two entries have different entry IDs and share one audio item ID. Catalog preserves both entries. Playback can then start at the second occurrence.

[Library refresh sequence](../flows.md#1-open-the-library) · [Data contracts](../data-contracts.md)
