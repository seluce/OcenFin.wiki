# Architecture & Technical Decisions

Welcome to the technical side of OcenFin! My goal was to provide an extremely fast, resource-efficient, and modern app for WebOS. Instead of overburdening the TV's weak processor, I rely on a carefully selected set of lightweight tools. Here is a closer look at my technical decisions.

---

## Compilers & Frameworks

### Svelte 5 (UI Compiler)
Instead of heavy frameworks like React or Vue, I chose Svelte. Svelte is actually a compiler: it translates my code into tiny, pure JavaScript. With the new Svelte 5 "Runes", the app only updates exactly what needs to change on the screen (deep reactivity).

Because Svelte compiles everything away, I don't have to ship a huge framework runtime to your TV. The WebOS browser engine just gets the plain JavaScript it natively understands, which makes navigating with the D-Pad incredibly smooth and drastically reduces CPU overhead.

### Tailwind CSS (Styling)
Tailwind allows me to write design classes directly into the HTML tags instead of managing huge, separate CSS files. During the build process, Tailwind automatically removes any CSS classes that aren't being used. Together with Svelte, this means the final app contains zero dead code and no legacy styling bloat.

Beyond performance, this setup is perfect for AI-assisted "vibe coding." Because an AI doesn't have to keep track of a complex, growing external CSS architecture, it can confidently apply known utility patterns directly to the HTML. This makes UI iterations extremely reliable and fast.

---

## Used Libraries

### `hls.js`
While WebOS can handle many video streams natively, sometimes it needs a little help. That's where `hls.js` comes in. But here is the trick: I only load it into the TV's memory when it is actually needed for playback (`await import()`). This keeps the app's initial startup time incredibly fast.

I also tweaked the buffer settings specifically for TVs: about a minute of forward buffer (up to two minutes when the network allows it) and a deliberately short 30-second back buffer. Keeping the rear buffer small is the important part — it stops memory from creeping up over the course of a long movie, which is exactly where a TV runs out of headroom.

### `libbitsub`
For rendering image-based subtitles like **PGS** and **VobSub**, I rely on `libbitsub`. Version **1.11.0 is a hard minimum** — more on why below.

PGS subtitles already work today: the TV decodes and draws them itself, so the server doesn't have to burn them into the picture and re-encode the entire video just to show a subtitle. VobSub/DVD subtitles will follow with **Jellyfin Server 12.0**, which delivers them in an `.mks` container. Until that lands, those tracks still go through server-side burn-in — the app is ready, the server side isn't yet.

**Why 1.11.0 is the floor.** Up to 1.10.2, the parsing worker never actually started. Its bundled WASM glue instantiated the module with a single placeholder import while the shipped module required ten real ones, so every attempt died with a `LinkError` — and that error was swallowed. The library then quietly decoded every subtitle cue on the main thread instead, which is precisely what made the interface stutter on the TV. I traced it back to the root cause and reported it upstream ([altqx/libbitsub#4](https://github.com/altqx/libbitsub/issues/4)); 1.11.0 fixes it. Because the fallback is completely silent, an older version doesn't look broken — it just feels slow. That's why the app pins the minimum explicitly.

**One decoder at a time.** WebOS is strict about memory and WebAssembly. Whenever you switch subtitle tracks, OcenFin fully destroys the old renderer before creating the new one, so only ever one decoder is alive. The parse worker itself is a different story: it is shared, started once, and then kept alive for the whole session, so every switch after the first one starts warm.

**Prefetching — the part that actually made it fast.** Measured on my own TV: loading a PGS track with 4668 cues took a full second, and 844 ms of that was the server extracting the track on demand — for a mere 44 KB, so bandwidth was never the bottleneck. It gets worse: the server re-extracts on *every* request and marks the response as non-cacheable, so warming the browser cache achieves nothing at all.

So OcenFin keeps the bytes itself. The moment you land on a subtitle entry in the menu, the track is fetched in the background and held in memory, and the WASM worker is warmed up at the same time. When you then press OK, the data is handed straight to the renderer. **Switching a graphic subtitle track went from roughly one second down to under 100 ms.**

**Subtitle offset.** If a track runs slightly out of sync, the offset control in the player shifts it in 0.5-second steps. Since version 2026.8.5 this works for graphic subtitles too, not just text and ASS — the shift is applied natively inside the renderer, so nothing has to be re-decoded or rebuilt.

### `assjs`
Handling ASS subtitles (often used in anime and fansubs) was a big decision. The once popular library `libjass` has been abandoned for a long time and sees no further development. Today, other apps try to extract the original fonts from the video file and render them using heavy WebAssembly engines (like `JASSUB`).

However, this hits a hard technical wall on Smart TVs: JASSUB attempts to read the video pixels directly to determine color spaces. Since the video streams from a cross-origin Jellyfin server, the strict WebOS browser blocks this with a `SecurityError` (Tainted VideoFrame). This happens unconditionally in the constructor — there is no option to switch it off. Bypassing it would mean rebuilding the whole thing in a manual canvas mode with heavy JavaScript loops, which would destroy the TV's performance for no real gain.

Instead, I use `assjs` as a modern, lightweight alternative. It doesn't push or read video pixels. It simply reads the subtitle commands and builds the layout directly using the TV's native browser engine.

**A WebOS quirk worth knowing about:** the `requestVideoFrameCallback` API reports itself as available on WebOS, but it never actually calls back. This is LG's media integration, not Chromium — on a desktop browser the same code works fine. `assjs` drives its render loop with that API, so ASS subtitles would simply freeze on whatever line happened to be on screen when playback started. OcenFin replaces the function on the video element with a small `requestAnimationFrame`-based stand-in, but only on WebOS; on desktop the real, frame-accurate API stays untouched. 60 fps is plenty for subtitle timing.

To make sure the subtitles still look exactly as intended, I bundled highly compressed `WOFF2` versions of the most common PC fonts directly into the app. They are registered under the original Windows names, so `assjs` picks them up automatically without anything in the ASS script having to change.

| Original ASS Font | OcenFin (WOFF2) | Match |
| :--- | :--- | :--- |
| Arial | **Arimo** | metrically compatible |
| Times New Roman | **Tinos** | metrically compatible |
| Courier New | **Cousine** | metrically compatible |
| Tahoma | **Noto Sans** | visually similar only |
| Verdana | **Noto Sans** | visually similar only |
| Trebuchet MS | **Noto Sans** | visually similar only |
| Others | **Fallback** | system font |

For Arial, Times New Roman and Courier New there are proper metric clones, so the layout matches character for character. For Tahoma, Verdana and Trebuchet MS no such clones exist — those three share one neutral sans instead. It isn't metrically exact, but for dialogue and signs it holds up perfectly well, and reusing the same four files for all three names costs no extra storage.

If a subtitle uses a completely crazy custom font, the TV simply falls back to its default font. This saves the server from extracting fonts and keeps the playback perfectly smooth.

### `uqr`
A tiny library I use to render QR codes (to copy log files or to share). It creates crisp SVG graphics instead of pixelated images and has zero external dependencies, helping to keep the overall app size small.
