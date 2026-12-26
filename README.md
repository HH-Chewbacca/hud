# HUD

A jet-fighter-style head-up display for phones and tablets. It overlays the camera view with a compass tape, speed and altitude tapes, rate of climb, a pitch ladder, a vector moving map (OpenStreetMap roads), position, time and optional face tracking.

The whole app is one file, `public/index.html`, with no build step. Cloudflare serves the `public` folder (see `wrangler.jsonc`). It must be opened over https for the camera, location and motion sensors to work.
