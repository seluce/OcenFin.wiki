# Technical Knowledge Base: Used Libraries

OcenFin was built with a clear philosophy: to provide an extremely fast, resource-efficient, and modern app for WebOS. Instead of overburdening the TV's processor, we rely on a carefully selected set of lightweight libraries. Here is a closer look at our architecture and technical decisions.

---

### `hls.js`
A reliable library for handling HLS video streams. While WebOS can often handle HLS natively, `hls.js` seamlessly steps in when the native player reaches its limits or requires broader format support. 
**Performance Tweak:** We utilize code splitting (`await import()`) so that `hls.js` is only loaded into the TV's memory when it is actually needed for playback. This keeps the app's initial load time incredibly fast.

### `libbitsub`
For rendering image-based subtitles like **PGS** and **VobSub**, we rely on `libbitsub`. This library is perfectly suited to work alongside the upcoming Jellyfin Server 12.0.
It enables the highly anticipated feature of rendering VobSub/dvdsub subtitles (packaged as `.mks`) via **Direct Play**. This eliminates the need for the server to perform heavy video transcoding (burn-in). While WebOS has a few platform-specific quirks, `libbitsub` provides the most modern and performant approach available for handling graphic-based subtitles smoothly.

### `assjs`
Handling ASS subtitles (commonly used in anime and fansubs) is a key architectural decision in OcenFin. We use `assjs` to render these directly on the client.

**The Engineering Trade-off:**
Libraries like the WASM-based `JASSUB` offer fantastic, pixel-perfect rendering by extracting and using the original fonts embedded within the MKV file. However, running WASM-based subtitle engines natively on WebOS presents significant technical hurdles—primarily due to limitations with the `requestVideoFrameCallback` API on LG TVs (see [this WebOS Developer Forum Issue](https://forum.webostv.developer.lge.com/t/requestvideoframecallback-method-of-video-element/9885)). Additionally, extracting fonts on the fly and rendering them via WebAssembly can be quite resource-intensive for standard TV processors.

**The OcenFin Approach:**
To prioritize playback performance and UI responsiveness, we opted for `assjs`. Instead of extracting fonts from the video container, `assjs` parses the ASS subtitle commands and renders the layout directly using the TV's native DOM and CSS engine. 

To ensure the subtitles still look exactly as intended by the creators, OcenFin comes pre-bundled with highly compressed `WOFF2` versions of the most commonly used PC fonts. These cover both `latin` and `latin-ext` character sets, smoothly handling the vast majority of subtitle styles without any extra processing overhead.

| Original ASS Font | OcenFin (WOFF2) |
| :--- | :--- |
| Arial | **Arimo** |
| Times New Roman | **Tinos** |
| Courier New | **Cousine** |
| Tahoma | **Noto Sans** |
| Verdana | **Noto Sans** |
| Trebuchet MS | **Noto Sans** |

If a subtitle requires a highly specific or exotic font not covered by our bundled set, the TV browser gracefully falls back to its default system font. By taking this streamlined approach, we avoid heavy server-side extraction and client-side rendering bottlenecks. The result is a highly responsive, lightweight playback experience that works reliably.

### `uqr`
A tiny, dependency-free library used to render QR codes. It generates clear SVGs instead of pixelated raster images, helping us maintain a crisp UI while keeping the overall app bundle as small as possible.