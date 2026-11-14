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
For rendering image-based subtitles like **PGS** and **VobSub**, I rely on `libbitsub` (currently the 1.13 line; 1.11.0 is the hard minimum).

PGS and VobSub/DVD subtitles are decoded and drawn by the TV itself, so the server doesn't have to burn them into the picture and re-encode the entire video just to show a subtitle. VobSub needs **Jellyfin Server 12.2**: 12.0 introduced the format the TV can read, but only 12.2 actually serves it — which is also why 12.2 is the minimum OcenFin supports. OcenFin itself had a matching mistake — it told the subtitle library the wrong file type — which is fixed at the same time.

The 1.11.0 minimum isn't arbitrary. Up to 1.10.2 the parsing worker never actually started — its bundled WASM glue instantiated the module with the wrong imports, and the resulting error was swallowed. The library then quietly decoded every subtitle cue on the main thread instead, which is exactly what made the interface stutter on the TV. I tracked it down and reported it upstream ([altqx/libbitsub#4](https://github.com/altqx/libbitsub/issues/4)). Because the fallback is silent, an older version doesn't look broken — it just feels slow.

WebOS is also strict about memory and WebAssembly, so OcenFin fully destroys the old renderer before creating a new one: only ever one decoder is alive. The parse worker itself is shared and stays up for the whole session, so every switch after the first one starts warm.

The biggest win came from prefetching. Measured on my own TV, loading a PGS track with 4668 cues took a full second — and 844 ms of that was the server extracting the track on demand, for a mere 44 KB. The server re-extracts on every single request and marks the response as non-cacheable, so there was nothing to be gained from the browser cache. OcenFin now fetches the track in the background the moment you land on its entry in the subtitle menu, keeps the bytes in memory, and hands them straight to the renderer when you press OK. **Switching a graphic subtitle track went from roughly one second to under 100 ms.** Since Jellyfin 12.2 the server hands these tracks out straight from its cache instead of extracting them again, so this trick may no longer be needed — it stays until I have checked that on the TV.

If a track runs slightly out of sync, the offset control in the player shifts it in 0.5-second steps — since version 2026.8.5 for graphic subtitles too, applied natively inside the renderer so nothing has to be decoded twice.

One newer libbitsub feature is deliberately switched off: 1.12 added a frame-accurate sync mode driven by `requestVideoFrameCallback` — the very API that is broken on WebOS (see the libass section below). Up to 1.12 the library only checked whether the function *exists*, not whether it ever fires, so on a TV the subtitles froze on the first frame. Since 1.13 it notices the silence and falls back by itself, but only after about a second — at every start and every track switch. OcenFin pins the mode off and keeps the classic animation-frame loop, which is more than precise enough for cues that stay on screen for seconds.

### `JASSUB` (libass)
Handling ASS subtitles (common in anime and fansubs, but in plenty of ordinary series too) was a big decision. The reference for drawing them is libass, the same library VLC and mpv use, and JASSUB brings it to the browser as WebAssembly. It runs in the background and draws onto its own layer above the picture, so positions, karaoke, blur, clipping and drawings come out exactly as the subtitle's author made them, while the interface stays responsive.

It took two attempts. The first time, JASSUB stayed blank on the TV, and a warning about reading "tainted" video pixels looked like the culprit. It wasn't — JASSUB just notes that warning and carries on. The real cause was a WebOS quirk: the `requestVideoFrameCallback` API reports itself as available, but never actually calls back, and JASSUB draws only when it does. That's LG's media integration, not Chromium; the same code works fine on a desktop browser. OcenFin replaces the function with a small `requestAnimationFrame`-based stand-in, but only on WebOS, and with it libass runs smoothly on my B4. Until then OcenFin used `assjs`, a lightweight renderer that builds subtitles out of ordinary page elements. It served well, but it couldn't reproduce everything.

Fonts work the way the subtitle intends: libass uses the fonts that come inside the video file, the very ones the subtitle was made with. When a file brings none, it falls back to Liberation Sans, which has the same proportions as Arial, the font most subtitles ask for. Liberation Sans covers Latin, Greek, Cyrillic and Hebrew; for subtitles in Arabic, Thai, Chinese, Japanese or Korean without fonts in the file, OcenFin shows them as plain text instead, through the TV's own fonts, rather than as empty boxes. The fonts OcenFin bundles itself (Arimo, Noto Sans and Tinos) are for the interface and the look of plain text subtitles.

The engine is only loaded the first time an ASS subtitle is shown, and switching between the ASS tracks of a file is instant. The offset control in the player shifts ASS subtitles just like all the others.

### `uqr`
A tiny library I use to render QR codes (to copy log files or to share). It creates crisp SVG graphics instead of pixelated images and has zero external dependencies, helping to keep the overall app size small.

All of these are open source. The README lists each component together with its license.

---

## Why there is no version for older TVs

OcenFin is built for webOS 25, the system on LG TVs from 2024 onwards. I have been asked about older models more than once, and I did take a serious look at it.

Older TVs run a much older browser engine. The modern styling the app is built on is simply not understood there, so large parts of the interface would be missing or broken. Making it work would mean maintaining a second version of the app with its own layout workarounds, and every future change would have to be right on two very different systems — one of which I could not even test, because I don't own such a TV.

I would rather have one app that runs really well than two that both run so-so. If you have an older LG TV, a Google TV or Android TV box with one of the Jellyfin apps is the better way to go.