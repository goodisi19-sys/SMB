# SMB Extended Adventure — implementation brief

## Goal
Deliver a playable Android fan expansion, based on the open-source Godot SMB Remastered Android port, not a new engine or literal recompilation. Keep the upstream classic campaign (32 stages, 8 worlds) intact, with original-style graphics, physics and enemy behavior. Add a separate, immediately selectable campaign with 64 original stages in 16 worlds. Android APK (ARM64) is the priority; Windows export is secondary. Target phone: iQOO Neo 10 Pro+. Do not ship copyrighted ROM or extracted proprietary assets. Keep ROM import on device. Upstream: https://github.com/mircowuffwuff/super-mario-bros.-remastered-android ; original: https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public . Inspect license, pin a tested upstream revision and preserve GPL-3.0 notices and source obligations before importing or modifying. Do not copy upstream blindly.

## Gameplay
Classic and Extended campaigns available independently; progress separate. Save after each completed level; replay unlocked levels; unlimited continues. Landscape touch controls and gamepad support. Preserve the feel of classic SMB; difficulty mainly comparable to original worlds 2–5, never escalating to Kaizo or precision platforming. Use safe landing areas, visible hazards, optional harder secrets, generous timers, varied terrain, underwater, underground, castles, and outdoor themes using supported mechanics. No required damage, power-ups, blind jumps, glitches, or frame-perfect actions. No arbitrary difficulty spikes. Prefer fun exploration and distinct handcrafted compositions over random repetitive levels. Add secrets and bonus areas without making them necessary to finish. New assets must be original or appropriately licensed.

## Milestones
1. Inspect upstream import, level schema, campaign routing, physics, save system and Android build instructions. Record exact pinned revision and licenses. Build baseline APK and regression test classic campaign without modifying it.
2. Implement campaign selection, isolated progression, and four polished new pilot levels. Use existing editor/format rather than inventing a new engine or editor.
3. Build remaining stages in batches of 8–16 with different compositions, themes and optional secrets. Maintain manifest with stable IDs, themes, difficulty, and test status. Total 64 new stages.
4. Implement deterministic headless or instrumented actual-engine playthrough tests. Record successful input replays from normal small Mario, validate exits, timers, reachability and no mandatory power-up. Include appropriate movement for swimming and castles; check all entrances and bonus exits. Geometry checks alone are not proof of playability. Keep actual tested results distinct from untested stages; flag human playtest as pending when unavailable. Compare original campaign data against pinned upstream.
5. Produce installable APK via reproducible GitHub Actions, publish artifact and build/test report. Validate installation and ROM import on Android where device access permits; otherwise state what is not tested. No fake success, no placeholder levels, no secrets or signing keys in repo. Prefer low-cost deterministic scripts and bounded context, keep checkpoints in git; do not rebuild unrelated systems.

## ROM
User supplied Super Mario Bros. (World).nes inside a ZIP in chat. Archive integrity and iNES signature verified, 40976 bytes, SHA-256 0b3d9e1f01ed1668205bab34d6c82b0e281456e137352e4f36a9b2cfa3b66dea. This does not establish upstream compatibility; verify with existing importer locally. The actual ROM is not in this repository; ask user to select their local file in the application. Do not download or commit a ROM; do not expose proprietary assets in CI artifacts. No claim of device tests unless actually performed.

## Current status
Initial specification and exclusions only. Engine not imported, no stages implemented, APK not built. Continue from milestone 1.
