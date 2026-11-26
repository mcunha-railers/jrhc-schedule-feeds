# Calendar (.ics) feeds: PAUSED

**Paused 10/11/2026 by Matt** — waiting on Crossbar to support importing our calendar feeds. Nothing here is deleted.

While paused:
- The Windows task **"JRHC E9 Schedule Sync"** is disabled (not unregistered).
- The Scheduling Desk has no ".ics" checklist step, and the Desk setting `ics_feeds` is `paused`.
- The public feeds on GitHub Pages still show the 8/23 schedule (about 62 games out of date). That's expected until they're switched back on.

## Switching them back on (when Crossbar is ready)
1. **Point the pipeline at current data.** `scripts/sync.ps1` line 6 (`$SourceDir`) watches `OneDrive\...\Claude\E9 Schedule Sync\source`, which nothing has fed since 8/23. Point it at the newest `all-games-*.csv` in the E9 snapshots folder (or the Desk's E9 data).
2. **Move the staleness warning** in `sync.ps1` above the "No change" early exit, so a starved pipeline gets noticed.
3. **Regenerate every feed once** before telling anyone about them.
4. **Re-enable the task** and allow it to run on battery (it failed on 10/11 with 0x800710E0 because of the battery restriction):
   `Enable-ScheduledTask -TaskName "JRHC E9 Schedule Sync"`
5. **Use named paths instead of `git add -A`** in `sync.ps1`. This repo also holds the drill library and handbooks.
6. **In the Desk,** set `ics_feeds` to `active`. Feeds then run as an automatic job and never come back as a checklist step (Matt: "just make sure the events are correct").
