# Solar2D development — The Alien Connection

## Current architecture

The Solar2D application runs directly from the repository root. Open the folder containing `main.lua` in Solar2D Simulator. The Lua game is separate from the Phaser/Vite web application under `src/`.

The Lua implementation currently keeps scene drawing, inventory, puzzle state, save/load and UI helpers in `main.lua`. This is a valid Solar2D entry point. To reduce regression risk, don't move its functions until the existing flow is smoke-tested.

## Safe roadmap

1. Run the current game in Solar2D Simulator and make sure you can enter the airlock, restore power, collect all six parts, solve the oscilloscope and vault code, and finish the chapter.
2. Refactor shared UI helpers into `modules/ui.lua` and persistence into `modules/savegame.lua` with identical behavior.
3. Move scene drawing into `scenes/` using Composer after testing transitions, overlays and state.
4. Group new assets into `images/` and `audio/`. Existing game art is procedural: no assets need to be moved yet.
5. Only after the 960 × 640 version passes testing, consider switching to 1280 × 720. This requires updating all hard-coded coordinates as well as `config.lua`.

## Resolution

Current game is 960 × 640 (3:2). Its layout constants and controls are designed for that canvas. Changing only `config.lua` to 1280 × 720 will not faithfully convert the UI. Use the existing dimensions until a full responsive layout pass is complete.

## Save compatibility

The game uses `echo7-save.json` in `system.DocumentsDirectory`. Keep the file name and fields such as `scene`, `found`, `scopeSolved`, `keypadSolved` and `discovered` stable through refactors to preserve progress.

## Browser build

Keep `index.html`, `package.json`, `package-lock.json`, `vite.config.ts`, `tsconfig.json`, `src/`, `api/` and `staticwebapp.config.json` unchanged while restructuring the native project.

## Review and merge

This change is staged on the `solar2d-development` branch. Test locally before merging changes into `main`.
