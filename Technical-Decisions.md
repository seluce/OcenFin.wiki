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

I also tweaked the buffer settings specifically for TVs: about a minute of forward buffer, and a deliberately short 30-second back buffer. Keeping the rear buffer small is the important part — it stops memory from creeping up over the course of a long movie, which is exactly where a TV runs out of headroom.

### `libbitsub`
For rendering image-based subtitles like **PGS** and **VobSub**, I rely on `libbitsub` (currently the 1.12 line; 1.11.0 is the hard minimum).

PGS subtitles already work today: the TV decodes and draws them itself, so the server doesn't have to burn them into the picture and re-encode the entire video just to show a subtitle. VobSub/DVD subtitles will follow with **Jellyfin Server 12.0**, which finally delivers those tracks in a usable form. The app is ready for it; the server side isn't there yet.

The 1.11.0 minimum isn't arbitrary. Up to 1.10.2 the parsing worker never actually started — its bundled WASM glue instantiated the module with the wrong imports, and the resulting error was swallowed. The library then quietly decoded every subtitle cue on the main thread instead, which is exactly what made the interface stutter on the TV. I tracked it down and reported it upstream ([altqx/libbitsub#4](https://github.com/altqx/libbitsub/issues/4)). Because the fallback is silent, an older version doesn't look broken — it just feels slow.

WebOS is also strict about memory and WebAssembly, so OcenFin fully destroys the old renderer before creating a new one: only ever one decoder is alive. The parse worker itself is shared and stays up for the whole session, so every switch after the first one starts warm.

The biggest win came from prefetching. Measured on my own TV, loading a PGS track with 4668 cues took a full second — and 844 ms of that was the server extracting the track on demand, for a mere 44 KB. The server re-extracts on every single request and marks the response as non-cacheable, so there was nothing to be gained from the browser cache. OcenFin now fetches the track in the background the moment you land on its entry in the subtitle menu, keeps the bytes in memory, and hands them straight to the renderer when you press OK. **Switching a graphic subtitle track went from roughly one second to under 100 ms.**

If a track runs slightly out of sync, the offset control in the player shifts it in 0.5-second steps — since version 2026.8.5 for graphic subtitles too, applied natively inside the renderer so nothing has to be decoded twice.

One newer libbitsub feature is deliberately switched off: 1.12 added a frame-accurate sync mode driven by `requestVideoFrameCallback` — the very API that is broken on WebOS (see the assjs section below). The library only checks whether the function *exists*, not whether it ever fires, so on a TV the subtitles would freeze on the first frame. OcenFin pins the mode off and keeps the classic animation-frame loop, which is more than precise enough for cues that stay on screen for seconds.

### `assjs`
Handling ASS subtitles (often used in anime and fansubs) was a big decision. The once popular library `libjass` has been abandoned for a long time and sees no further development. Today, other apps try to extract the original fonts from the video file and render them using heavy WebAssembly engines (like `JASSUB`).

However, this hits a hard technical wall on Smart TVs: JASSUB attempts to read the video pixels directly to determine color spaces. Since the video streams from a cross-origin Jellyfin server, the strict WebOS browser blocks this with a `SecurityError` (Tainted VideoFrame) — unconditionally, with no option to switch it off. Working around it would mean rebuilding the whole thing in a manual canvas mode with heavy JavaScript loops, which would destroy the TV's performance for no real gain.

Instead, I use `assjs` as a modern, lightweight alternative. It doesn't push or read video pixels. It simply reads the subtitle commands and builds the layout directly using the TV's native browser engine.

One WebOS quirk is worth knowing about: the `requestVideoFrameCallback` API reports itself as available, but never actually calls back. That's LG's media integration, not Chromium — the same code works fine on a desktop browser. Since `assjs` drives its render loop with that API, ASS subtitles would simply freeze on whatever line was on screen when playback started. OcenFin replaces the function with a small `requestAnimationFrame`-based stand-in, but only on WebOS; on desktop the real, frame-accurate API stays untouched.

To make sure the subtitles still look as intended, I bundled highly compressed `WOFF2` versions of the most common PC fonts into the app. They are registered under the original Windows names, so `assjs` picks them up automatically without anything in the ASS script having to change.

| Original ASS Font | OcenFin (WOFF2) | Match |
| :--- | :--- | :--- |
| Arial | **Arimo** | metrically compatible |
| Times New Roman | **Tinos** | metrically compatible |
| Courier New | **Cousine** | metrically compatible |
| Tahoma | **Noto Sans** | visually similar only |
| Verdana | **Noto Sans** | visually similar only |
| Trebuchet MS | **Noto Sans** | visually similar only |
| Others | **Fallback** | system font |

For the first three there are proper metric clones, so the layout matches character for character. For Tahoma, Verdana and Trebuchet MS no such clones exist — those three share one neutral sans instead. Not metrically exact, but for dialogue and signs it holds up well, and reusing the same files for all three names costs no extra storage. If a subtitle uses a completely exotic custom font, the TV simply falls back to its default. This saves the server from extracting fonts and keeps playback smooth.

### `uqr`
A tiny library I use to render QR codes (to copy log files or to share). It creates crisp SVG graphics instead of pixelated images and has zero external dependencies, helping to keep the overall app size small.
