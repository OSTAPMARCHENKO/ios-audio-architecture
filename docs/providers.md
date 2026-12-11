# Providers and adapters

A provider supplies a value or capability through an interface owned by the caller. An adapter implements that interface using another module or an iOS framework. App Composition supplies the implementations at launch.

| Interface | Caller | Production behavior |
| --- | --- | --- |
| Queue reader | Playback | The queue adapter reads ordered entries from Catalog, starting at a collection entry or continuing from a cursor. |
| Source resolver | Playback | Looks up the audio item in Downloads. Returns the local resource when usable. Otherwise asks the Playback API for a stream URL. |
| Audio engine | Playback | The AVPlayer adapter accepts a source and transport commands. It reports start, pause, buffering, progress, completion, and failure. |
| Episode progress store | Playback | Loads and saves position and completion by user and episode ID. A synced implementation can use the same interface. |
| Catalog API client | Catalog | Fetches library and collection pages over HTTP and decodes the responses into catalog values. |
| Catalog store | Catalog | Writes a page and its order to SQLite in one transaction. Observable queries deliver cached and refreshed rows. |
| Local file lookup | Source resolver | Reads Downloads' public availability by audio item ID. Downloads owns validation and availability. |
| Playback API client | Source resolver | Requests or renews an HLS URL. A temporary URL can change while the audio item ID stays the same. |
| Transfer client, file store, and download index | Downloads | Run or cancel transfers, manage files, and persist availability. Downloads decides when a saved item is ready. |

**Example substitution.** A test queue reader returns two entries and a fake engine reports buffering. That is enough to check that Pause holds when data arrives, without starting AVPlayer or making an HTTP request.

[Module wiring](architecture.md#app-composition) · [Test cases](testing.md)
