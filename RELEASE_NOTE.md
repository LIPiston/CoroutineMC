# CoroutineMC 1.0.0-rc14

## Added

- **Carpet HUD:** With Carpet installed, run `/log cmcInfo` and open the
  player list (Tab) to see CoroutineMC's load for the last completed server
  tick. `L` shows the total elapsed time across grouped tick phases, `W` the
  number of active worker threads, and `G` the largest number of non-empty
  groups in any one phase. The rows below show each worker's time in
  milliseconds, ten values per row. Carpet remains optional.

  | Load | Yellow above | Red above | Purple above |
  | --- | ---: | ---: | ---: |
  | Total (`L`) | 25 ms | 35 ms | 50 ms |
  | Per worker | 10 ms | 20 ms | 25 ms |

- **Quick toggle:** `/coroutinemc neighbor_entity_tick` now toggles and saves
  the setting when run without an argument. You can still pass `true` or
  `false` explicitly. Neighbor grouping still requires `atomic_chunk_tick`.

## Fixed

- **Lithium:** Fixed a crash in `lithium$collectPushableEntities` that could
  occur after killing many mobs at once. Workers now coordinate access to
  Lithium's caches within each entity section while different sections can
  still be queried in parallel.
- **Riding and boat pickups:** Fixed crashes when two boats tried to pick up
  the same mob or a passenger ticked while changing vehicles. Boats now
  recheck passenger eligibility and available space on the server thread. (#10)
- **Scheduled block and fluid ticks:** Fixed a race that could corrupt the
  tick queue, crash the server, or leave pressure plates stuck down. (#10)
- **Entity removal:** Late movement and duplicate removal callbacks no longer
  put removed entities back into sections or trigger spurious “wasn't found
  in section” warnings. (#10)
- **Block updates:** Fixed false `Overlay write lost` warnings when the block
  already had the requested state. Genuine mismatches now report the actual
  block state from the affected world. (#10)
