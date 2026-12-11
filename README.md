# iOS Audio Architecture

My notes for building an iOS music or podcast app. I start with three modules: **Catalog** knows what's in the library, **Playback** knows what's playing, and **Downloads** knows what's available offline. I can change and test each one on its own.

Here's how data moves when I press Play.

```mermaid
flowchart TD
    UI["Screen"] -->|"Play a collection entry"| P["Playback · session and queue"]
    C["Catalog · collection contents"] -->|"Provides queue entries"| P
    D["Downloads · saved audio"] -->|"Provides a local file if available"| P
    P -->|"Passes the audio source"| E["Audio engine"]
    P -->|"Publishes playback state"| UI
    classDef module fill:#dbeafe,stroke:#2563eb,color:#172554
    class C,P,D module
```

## Where I start

| Step | What I want to figure out | Where I look |
| --- | --- | --- |
| **1** | Who owns what, and how do I connect the modules? | [Architecture](docs/architecture.md) |
| **2** | What happens between tapping Play and hearing the first sound? | [Flows, step by step](docs/flows.md) |
| **3** | How do I test the rules without the audio engine, network, or UI? | [Testing](docs/testing.md) |
| **4** | What do I build first, and when do I revisit a decision? | [Build order](docs/roadmap.md) · [My decisions](docs/decisions.md) |

For details, I keep [data models and API notes](docs/data-contracts.md) and [notes on the three screens](docs/product.md).

I based these notes on a mock interview about designing an iOS app like Spotify. [Andrey Tech's video](https://www.youtube.com/watch?v=7To_oZqqWis)
