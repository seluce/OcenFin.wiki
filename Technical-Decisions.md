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
While WebOS can handle many video streams natively, sometimes it needs a little help. That's where `hls.js` comes in. But here is the trick: I only load it into the TV's memory when it is actually needed for playback (`await import()`). This keeps the app's initial startup time incredibly fast. I also tweaked the buffer settings specifically for TVs (e.g., restricting forward and backward buffers), so it doesn't run out of memory during long movies.

### `libbitsub`
For rendering image-based subtitles like **PGS** and **VobSub**, I rely on `libbitsub`. This library is perfectly prepared for the upcoming Jellyfin Server 12.0. It allows the TV to display VobSub subtitles directly (Direct Play) without forcing the server to burn them into the video. 

While WebOS has a few quirks, this is currently the best and most performant way to handle graphic subtitles smoothly. One of those specific quirks is WebOS's strict memory and WebAssembly (WASM) worker limits. Spinning up multiple WASM workers concurrently (e.g., when quickly switching subtitle tracks) causes the TV to fall back to the main thread, resulting in severe 2-3 second UI freezes. To prevent this, OcenFin handles graphic subtitle renderers strictly sequentially—ensuring the old worker is completely destroyed and garbage-collected before a new one is initialized.

### `assjs`
Handling ASS subtitles (often used in anime and fansubs) was a big decision. The once popular library `libjass` has been abandoned for a long time and sees no further development. Today, other apps try to extract the original fonts from the video file and render them using heavy WebAssembly engines (like `JASSUB`). 

However, this hits a hard technical wall on Smart TVs: JASSUB attempts to read the video pixels directly to determine color spaces. Since the video streams from a cross-origin Jellyfin server, the strict WebOS browser blocks this with a `SecurityError` (Tainted VideoFrame). Bypassing this would require a manual canvas mode and heavy JavaScript loops, which—combined with broken native WebOS features like the `requestVideoFrameCallback` API—would completely destroy the TV's performance.

Instead, I use `assjs` as a modern, lightweight alternative. It doesn't push or read video pixels. It simply reads the subtitle commands and builds the layout directly using the TV's native browser engine. To make sure the subtitles still look exactly as intended, I bundled highly compressed `WOFF2` versions of the most common PC fonts directly into the app (they cover both `latin` and `latin-ext`).

| Original ASS Font | OcenFin (WOFF2) |
| :--- | :--- |
| Arial | **Arimo** |
| Times New Roman | **Tinos** |
| Courier New | **Cousine** |
| Tahoma | **Noto Sans** |
| Verdana | **Noto Sans** |
| Trebuchet MS | **Noto Sans** |
| Others | **Fallback** |

If a subtitle uses a completely crazy custom font, the TV simply falls back to its default font. This saves the server from extracting fonts and keeps the playback perfectly smooth.


### `uqr`
A tiny library I use to render QR codes (to copy log files or to share). It creates crisp SVG graphics instead of pixelated images and has zero external dependencies, helping to keep the overall app size small.