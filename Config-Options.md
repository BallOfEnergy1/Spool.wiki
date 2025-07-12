# Spool Config Options
## Debug
### `B:"Enable debug mode (F3 menu)?"`
- Default: false
- Performance impact: Moderate
- Compatibility impact: None

This option enables the debug information inside the F3 menu, including time statistics and thread manager information. This *does* reduce performance when enabled, so it should be kept disabled when running on a server.
### `B:"Enable debug mode (console logging)?"`
- Default: false
- Performance impact: Low
- Compatibility impact: None

This option changes the way Spool logs some information. In general, this setting will not impact performance. If the logs are being spammed with this enabled, then it can be disabled to allow for rate limiting of Spool's warning messages.

## Distance Threading
### `I:"Chunk distance limit"`
- Default: 0
- Range: 1 ~ 2147483647
- Performance impact: High
- Compatibility impact: Low

This option changes how the distance manager allocates executors to different players. Players will have to be `2 * valueOfThisOption + 1` chunks away from each-other for them to be assigned the same executor (synchronized). This can be increased if this option is causing issues with synchronization or concurrent access. If this value is not set (set to 0), it will be the same as the view distance (on servers; render distance on singleplayer; render distance of host on LAN). If this option is lower than the view distance, the game will crash.
### `B:"Resolve conflicts?"`
- Default: true
- Performance impact: Low
- Compatibility impact: Low

This option determines if the distance thread manager should resolve internal conflicts, or if it should crash the game. Sometimes crashing the game is desired, as conflicts can cause data loss of potential issues with tick order/ticking. Spool *should* be able to handle conflicts on its own with this option enabled, however conflicts *can* be severe enough to the point where Spool *will* give up and crash, even when this option enabled. This only attempts to prevent crashes with distance threading; it does not protect any other mode of threading.
### `B:"Parallelize streams?"`
- Default: false
- Performance impact: Moderate
- Compatibility impact: Low

This option is used to determine if streams should be parallelized, primarily when calculating the chunk flood-fill algorithm that Spool uses for force-loaded chunks. This option has the potential to introduce massive overhead to smaller servers, so it should only be enabled with very large servers (very large amounts of force-loaded chunks).

## General
### `I:"# Block threads"`
- Default: 4
- Range: 1 ~ 16
- Performance impact: High
- Compatibility impact: High

This option changes the amount of threads that Spool will allocate to the thread manager responsible for processing blocks and chunks when `B:"Enable experimental threading?"` is true.

### `I:"# Dimension threads"`
- Default: 4
- Range: 1 ~ 64
- Performance impact: Moderate
- Compatibility impact: Low

This option changes the amount of threads that Spool will allocate to the thread manager responsible for updating dimensions when `B:"Enable dimension threading?"` is true.
### `I:"# Distance-based threads"`
- Default: 8
- Range: 1 ~ 64
- Performance impact: High
- Compatibility impact: Moderate

This option changes the amount of threads that Spool will allocate to the thread manager responsible for dimension-based processing of blocks, entities, and chunks when `B:"Enable distance-based threading?"` is true.
### `I:"# Entity threads"`
- Default: 4
- Range: 1 ~ 16
- Performance impact: High
- Compatibility impact: High

This option changes the amount of threads that Spool will allocate to the thread manager responsible for processing entities when `B:"Enable experimental threading?"` is true.
### `B:"Enable dimension-based threading?"`
- Default: true
- Performance impact: Moderate
- Compatibility impact: Low

This option enables or disables the threading of different dimensions in parallel. It is compatible with both `B:"Enable distance-based threading?"` and `B:"Enable experimental threading?"`. The value of this config option should be set to the maximum amount of loaded dimensions or the number of cores on the processor, whichever is lesser. More information can be found on the implementation wiki page.
### `B:"Enable distance-based threading?"`
- Default: false
- Performance impact: High
- Compatibility impact: Moderate

This option enables or disables the threading of entities, blocks, and chunk updates based on their distance from an online player. This option is compatible with `B:"Enable distance-based threading?"`, however it is *incompatible* with `B:"Enable experimental threading?"`, and will this option will be force disabled when they are both enabled. This option will also be force-disabled if the option is enabled on a single player world. More information can be found on the implementation wiki page.
### `B:"Enable experimental threading?"`
- Default: false
- Performance impact: High
- Compatibility impact: High

This option enables or disables Spool's experimental threading function. This option is incredibly incompatible, and breaks a lot of mods/in-game features. This option is compatible with `B:"Enable dimension-based threading?"`, however it is *incompatible* with `B:"Enable distance-based threading?"`. Distance threading will be disabled if both options are enabled. More information can be found on the implementation wiki page.
## Thread Managers
### `B:"Allow processing during sleep?"`
- Default: false
- Performance impact: High
- Compatibility impact: Moderate

This option determines if threads should be allowed to process while the server is sleeping (after the FML Post-Tick event). This is generally a somewhat incompatible option, however it can let some low-load servers run at much lower MSPTs. This also leads to Spool (unintentionally) spoofing the debug time statistics, meaning they are less accurate and may report much higher time savings.

### `B:"Drop tasks on timeout?"`
- Default: false
- Performance impact: Low
- Compatibility impact: Low

This option determines if tasks should be dropped whenever a thread manager "times out". A manager "times out" whenever the tasks inside the pool (entity/block/chunk updates) takes longer than the allowed time (determined by `I:"Running single thread timeout (ms)"`). This can be enabled to effectively "force" the server's MSPT to be ~50ms, however it can lead to dropping updates (meaning they never get processed). This should only be enabled if absolutely necessary.

### `I:"Running single thread timeout (ms)"`
- Default: 2000
- Range: 0 ~ 2147483647
- Performance impact: Moderate
- Compatibility impact: Low

This option is used to determine how long the thread managers will wait for tasks to be processed before timing out (while running). If Spool is constantly logging that pools are timing out, then this option may need to be increased. The total time that the manager waits is dependent on this option and the amount of threads in the pool, where the total time can be found by dividing the value of this option by the amount of threads in the pool.

### `I:"Terminating single thread timeout (ms)"`
- Default: 50000
- Range: 0 ~ 2147483647
- Performance impact: Low
- Compatibility impact: Low

This option is used to determine how long the thread managers will wait for tasks to be processed before timing out (while terminating). If the game crashes due to Spool's managers not finishing in time (while closing the game, shutting down the server, etc.), this value should be increased. The total time that the manager waits is dependent on this option and the amount of threads in the pool, where the total time can be found by dividing the value of this option by the amount of threads in the pool. This option exists to allow the game to crash if a thread locks up or otherwise becomes inoperable and stops executing its task.

### `B:"Use better task profiling?"`
- Default: false
- Performance impact: Moderate
- Compatibility impact: Low

This option enables or disables Spool's task profiling system. This generally lightly impacts performance (negatively), however it can be used during profiling (using the built-in `/debug` command from Minecraft) to get extra information into the thread task times. More information can be found on the implementation wiki page.

### `B:"Use lambda optimization?"`
- Default: true
- Performance impact: Moderate
- Compatibility impact: Low

This option enables or disables Spool's lambda optimization process. This attempts to remove as many lambda instantiations as possible, potentially increasing performance. This can cause some unforeseen problems with states however, and sometimes leads to additional lambda creations when debug is enabled. This should be kept on unless disabling it is required. More information can be found on the implementation wiki page.