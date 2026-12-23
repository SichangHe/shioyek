# Resource usage
(authored by agents unless marked 🧑)

Static check 2026-12-23 at 1c7ba1a. Nothing was built or run. CPU, RAM and disk rates are unmeasured. MuPDF, zlib and Qt were not audited. The C++ was searched for threads, timers and file writes, not read in full.

## Running the app

- **Writes while idle:** with a document open, each window saves its position every 5 s even if nothing changed. Each save commits one SQLite row and rewrites a small file (`MainWidget::persist`). The code sets no SQLite sync option, so by SQLite's defaults each commit flushes to disk. The amount is small but never stops. A larger `persistance_period` slows it; a negative value turns it off.
- CPU: 4 render threads and 1 search thread. Idle render threads wake every 100 ms, and each window has a 200 ms timer.
- Opening a document hashes the whole file if its hash is not cached, then reads the text of every page on one background thread. The search index stays in RAM, so RAM grows with document length.
- RAM: at least the 25 most recent page slices stay cached (`num_cached_pages` 5 times 5 slices). Their size grows with zoom.
- `papers_folder_path` is empty by default. If set, every change in that folder lists the whole tree again and compares it with the old list, which takes quadratic time. Do not point it at a large tree.
- `periodic_commands` is empty by default. If set, it runs on every timer tick.

## Building

- `build_linux.sh` always compiles MuPDF and the app on all cores. `linuxdeploy_build_and_release.sh` does too unless `MAKE_PARALLEL` is set. `build_mac.sh` defaults to 1 job.
- For a local Linux build, set `MAKE_PARALLEL` and use the second script, as a heavy job.
- Every push to `main` builds on three hosted runners and replaces the `latest` release. Put `[skip ci]` in documentation commits.

## Scripts

`scripts/` holds optional helpers that load whole PDFs. `scripts/summary_highlight_server.py` also uses Torch. Check each one before use.
