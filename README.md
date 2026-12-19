# zijun198.github.io (gateway)

A small landing page that sends visitors to the main site, **https://pacguy-mtk.github.io/**.

- A Three.js Christmas homestead at night (starry sky, warm porch lights, procedural models, loaded from jsDelivr). The camera starts framed around the rooftop marquee and nutcracker guard; scroll or pinch to zoom out to the whole island.
- The guard stands beside a signpost with two arrow signs, **3D ROOM** (`room.html?mode=room`) and **CLASSIC MODE** (`?mode=classic`). His speech bubble counts down from **30 seconds**, then sends the visitor to the highlighted sign (the cottage dives in first for the 3D room). Clicking a sign or the cottage ("ENTER DEV ROOM") goes now, as do `R` / `C` / `Enter`; click or tap the guard (or press `Esc`) to pause and resume the timer. The night sky is the page background from the first paint; the poster + buttons show only if the scene cannot run.
- The countdown is a Web Animations API animation on a hidden element, in the plain script. It does not depend on Three.js, so if the CDN or WebGL fails the page falls back to the poster + two buttons and still redirects. The plain buttons stay in the page for keyboard users (they appear on focus).
- No CSS `backdrop-filter` or `filter` on the page; only the canvas draws per frame.
- Default choice: `?to=room|classic` in the URL, else the visitor's last choice (stored in `localStorage.zj_gate` on this domain), else the 3D Room. Visitors whose browser cannot run WebGL, bots and Data Saver users default to Classic (same checks as the main site).
- If the visitor returns with the Back button, the timer starts paused so they are not bounced again.
- No JavaScript: a `<noscript>` meta refresh opens the classic site after 10 seconds.

## Christmas cinema
Tap the Christmas tree to change the lights on both the tree and the rooftop sign. The 28 bulbs stay warm yellow as they twinkle, chase, alternate and follow the brightness wave of the tree's rainbow mode.

The red marquee above the main cottage roof loops a muted 16:9 preview. Tap the sign or press **V** to watch from the beginning with sound and playback controls. The redirect pauses until you close the player with **Close** or **Esc**. A previously paused countdown stays paused.

## Files
- `assets/DeepSeek-DeepSeek-Performance-zh.webm` holds the 640 × 360 VP9/Opus video used by both the Three.js screen and the player.
- `index.html`: the whole page (HTML, CSS, JS). Palette and fonts match the main site (Inter, #07111f, cyan #42e8d4, violet #8b5cf6, blue #7aa7ff).
- `assets/bg-poster.jpg`: fallback background when the 3D scene is not running (no WebGL, Data Saver, CDN blocked).
- `assets/bg.mp4`: no longer used by the page; safe to delete.

## Common edits
- Timer length: `TOTAL` in the gate script (currently `30000`).
- Camera start: `zt` / `zc` in the module script (`.5` = about 50% zoomed in; `1` = whole island). Look-at point near the guard: `FOC`.
- Sign text and positions: `board(...)` calls and `PX`/`PZ` in the module script.
- Destinations: `URLS` in the script, and the two `href`s on the `.opt` links (the script keeps them in sync, the HTML values are the no-JS fallback).
