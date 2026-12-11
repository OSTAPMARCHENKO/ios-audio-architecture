# Build order

| Step | Scope | Acceptance check |
| --- | --- | --- |
| **1. Playback rules** | Define commands, queue state, play intent, and engine events. For podcasts, include resume behavior. | A fake engine covers play, pause, seek, skip, and late responses. |
| **2. Catalog** | Add local metadata, sorting, pagination, and the API client. | Cached rows appear immediately. Refresh updates the observed list. A sort change keeps pages from different queries separate. |
| **3. End-to-end playback** | Connect the modules and screens at launch. Add the AVPlayer adapter and HLS source. | Play in a collection and Pause in Now Playing affect the same session. Buffering appears on a weak connection. |
| **4. Offline listening and progress** | Add downloads, file validation, and a persistent episode progress store. | After a restart in airplane mode, a saved episode plays from its stored position. |
| **5. Extensions** | Add background controls, search, editing, or sync when the product needs them. | Each new behavior has a state owner, a public interface, and a test at the affected boundary. |

Offline and background playback need device checks before a release that includes them. Performance measurements include time to first sound, buffering, and playback start failures. Peak concurrent streams and bitrate are separate inputs for backend capacity estimates.

[Module, integration, and device checks](testing.md)
