Status: tools/track.py now reads the nightly writer's newest drive-sync receipt into STATE.json as cloud_run (numbers only, "not checked" without the ARCHIVES_ pair, never zeros), pinned by tests/test_track_cloud_run.py; docs/CAPTURE.md sets out how a new capture is meant to reach the Personal folder, every route proposed.
Next: Krish picks a capture route in docs/CAPTURE.md; then run python tools/refresh.py on the library machine with the ARCHIVES_ pair set so state/STATE.json carries the first cloud_run reading.
Changed: tools/track.py, tests/test_track_cloud_run.py, docs/CAPTURE.md, stages/04_inventory/STAGE.md, stages/13_app/STAGE.md, docs/ROADMAP.md.
North Star check (2026-11-29): holds.
