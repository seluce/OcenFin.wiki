# OcenFin

A custom Jellyfin client for LG TVs running WebOS, built for one thing above all: to feel fast on hardware that isn't.

OcenFin is a personal project. I built it for the way my family and I actually watch things on our own TV, an LG B4, and I test every change on that device before it ships. It isn't trying to be a complete replacement for the official app, and it isn't trying to have every feature — it's trying to have the right ones, and to have them work without getting in your way.

---

## Start here

**[Frequently Asked Questions](https://github.com/seluce/OcenFin/wiki/FAQ)**
Which TVs are supported, how to install the app, why the version number is a date, how the Watchlist works, why certain features aren't there. If you have a question about using OcenFin, it's most likely answered here.

**[Architecture & Technical Decisions](https://github.com/seluce/OcenFin/wiki/Technical-Decisions)**
Why Svelte and Tailwind, and which libraries do the heavy lifting for video and subtitles — including what broke along the way and how it got fixed. If you're curious why a particular library was chosen over the obvious alternative, that page is for you.

---

## The short version

- **Requirements:** WebOS 25 or newer, which in practice means LG TVs from 2024 onwards. There is no legacy build.
- **Installation:** grab the `.ipk` from the [Releases](https://github.com/seluce/OcenFin/releases) page and side-load it in Developer Mode. Step by step in the [FAQ](https://github.com/seluce/OcenFin/wiki/FAQ).
- **Versioning:** `YYYY.MM.DD`, so you can always see at a glance how current your build is.
- **Not supported:** Live TV and music. Not out of principle — I just can't test them properly.

Found a bug or something behaving oddly? Open an [issue](https://github.com/seluce/OcenFin/issues). Since I develop on a single TV model, reports from other devices are genuinely useful.
