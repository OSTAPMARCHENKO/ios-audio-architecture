# The order I build in

I test the important rules in isolation first. Then I connect the modules and add the parts that depend on the network, files, and iOS.

| Step | What I build | How I tell it works |
| --- | --- | --- |
| **1. Playback** | Commands, queue, state, and the engine interface. | With a fake engine, I can check play, pause, seek, skip, and late responses. |
| **2. Catalog** | Local data, sorting, pagination, and an API adapter. | The cache appears immediately. Fresh data arrives through the database. Changing the sort order doesn't mix pages. |
| **3. Real playback** | Wire the modules and screens together, add AVPlayer and HLS. | Play from a collection and Pause from the player control the same session. The UI shows the right state on a weak connection. |
| **4. Offline listening and progress** | Downloads, file availability, and saved episode positions. | After restarting in airplane mode, I can play a saved episode from the right position. |
| **5. Later features** | Background controls, search, editing, or sync as needed. | Each new behavior has an owner, an interface, and a check where the modules meet. |

For a podcast app, I decide how to resume an episode in the first step. If the first release promises offline or background playback, I check it on a device before release.

When it is time to optimize, I measure time to first sound, buffering, and playback start failures. I use those measurements to set network and cache limits. For backend capacity, I estimate peak concurrent streams and bitrate separately.

[Checks I use at each step](testing.md)
