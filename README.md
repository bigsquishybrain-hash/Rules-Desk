# Rules Desk

Launcher for all the game rules assistants. Live at https://bigsquishybrain-hash.github.io/Rules-Desk/

- `registry.json` is the game list. To add a desk, set its entry to `"status": "live"` with its `url`, then run `python3 tools/make_sw.py` and push to `main`.
- `sw.js` is network-first, so a push shows up on the next load and open tabs reload themselves once the new worker takes over. Works offline after one visit.
- GitHub Pages serves branch `main`, folder `/` (root).
