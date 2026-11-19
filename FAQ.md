# Frequently Asked Questions (FAQ)

Welcome to the OcenFin FAQ! Here you will find answers to the most common questions regarding the background, development, and technical choices of this project.

---

### The most important question: Is this project AI-generated?

**Yes, to a very large extent by Claude.**

I have foundational knowledge in HTML, CSS, and some PHP/JavaScript. Choosing Svelte and Tailwind was a conscious decision on my part, and AI—when used correctly—is a great tool to support me in this endeavor. I intend to keep the project alive and maintain important dependencies for as long as I use my WebOS TV (which should be for a long time).

---

### Why Svelte and Tailwind instead of other existing frameworks?

I could have used something else, but I didn't want to. My goal was to create the smallest possible app with a strict focus on TV performance.

With Svelte, there is no heavy runtime framework shipped to the TV. During the build process, Svelte compiles the code into pure JavaScript, which makes the app not only incredibly lightweight but also extremely fast. At least, that applies to the components running on Svelte. Files like the fonts needed for ASS rendering are already compressed, but they still take up the majority of the app's storage space.

---

### If it is so lightweight, why is the app still 2.5MB in size?

That is a good and valid question. The actual usable app is only about 400KB, making it extremely lightweight. The rest is two things the app could live without, but worse.

The larger one is libass, the engine that draws ASS subtitles exactly as they were made. It is only loaded the first time such a subtitle is shown. The other is a set of highly compressed fonts (WOFF2) for the interface and the look of plain text subtitles. The Svelte app itself is very compact; it is only these two that increase the total file size.

---

### Why is the versioning just a date?

Right now, traditional versioning (like v1.0, v2.0) wouldn't make much sense for me. I am constantly implementing new features or trying to improve existing ones under the hood.

I don't want to rush to version 10.0 in a short time and set false expectations. With the current `YYYY.MM.DD` format, you can immediately tell when a release was built and easily see if you are on the latest version.

---

### Which TVs will be supported long-term?

OcenFin targets **WebOS 25**. In practice that means TVs from **2024 onwards**: thanks to LG's webOS Re:New program, 2024 devices (like my LG B4) receive several WebOS updates over the next few years, and 2025 models ship with it already.

Since I develop and test directly on that hardware, I can maintain the app and keep it running smoothly for a long time. Anything below WebOS 25 is out of scope — see the next question.

---

### Which Jellyfin server do I need?

**Jellyfin Server 12.2 or newer.** OcenFin follows the current Jellyfin API and relies on things only 12 delivers, and 12.2 is the first release that hands out DVD subtitles the TV can draw itself. Keeping extra code alive for older servers would mean carrying a second set of workarounds that I can no longer test.

On 12.0 or 12.1 OcenFin runs, but DVD subtitles stay empty until you update. If your server is older than 12.0, stay on **OcenFin 2026.09.22** — the last release that works with Jellyfin 10.10 and 10.11 — until you update the server.

---

### Why does a profile without a password still ask for one?

Since Jellyfin 12 the server no longer tells apps which profiles have a password. So OcenFin can't know in advance, and it shows the password prompt for every profile that isn't signed in yet. For a profile without a password, just press **OK** with the field left empty.

Why doesn't the app simply try an empty password on its own? Because every failed sign-in counts against the account, and after a few failed attempts (three by default) Jellyfin **disables the account** until an administrator unlocks it. Trying silently could lock out anyone who does have a password. So the app only signs in with what you confirm.

To skip the prompt entirely, sign in once and switch on **Settings → Profile & Account → Save password for fast user switching**. That works for profiles without a password too: the app then remembers the sign-in, and neither the profile selection nor watch together asks again.

---

### Why is there no "Legacy" version anymore?

Through various tests, it became clear that backward compatibility is not that simple. Every older WebOS version behaves differently. While there are WebOS simulators available, they don't allow me to reliably test the actual speed or confirm if the app truly works as intended on real hardware.

Because of this, I focus on testing and optimizing the app for the device I actually own: an LG B4 running WebOS 25. On this setup, OcenFin runs exceptionally well. However, on older WebOS versions, the app either runs with severe bugs or fails completely due to outdated browser engines. Therefore, I can no longer support or recommend using the app on older WebOS TVs.

If you own an older LG TV, I highly recommend getting a Google TV or Android TV box. You will get a much smoother, faster experience and access to a wide variety of excellent Jellyfin apps.

---

### Why don't you add features that other WebOS Jellyfin apps already have?

If I did that, I would basically just be building a clone of an existing app, which is not my goal.

I try to design OcenFin exactly the way I need it for my own daily use. My goal was never to offer hundreds of toggles and options, but to focus on the core experience. The features that are there should just work intuitively, without the user having to dig through 10 settings first.

I will not be supporting Live TV or music for the time being, as my ability to properly test them myself is limited. For music, I highly recommend Navidrome anyway, which handles it exceptionally well. Libraries of other kinds — books, or home videos and photos — do not appear in OcenFin either, since there is nothing in them the app can play.

---

### Why is there no playback speed control?

Because it doesn't work on this platform. Any playback rate other than 1.0× makes WebOS drop the audio entirely — not quieter, not pitch-shifted, just gone. It was implemented at one point, tested on the TV, and removed again.

This is a general rule for the project: I would rather leave a feature out than ship one that half-works and leaves you wondering whether your TV is broken.

---

### Why are some of my subtitles burned into the picture?

It depends on the subtitle type. Text-based subtitles (SRT, VTT, ASS/SSA) are always rendered by the app itself. Image-based ones are the tricky case:

- **PGS** (typical for Blu-ray rips) is rendered directly on the TV, so the video stream stays untouched.
- **VobSub/DVD** is rendered on the TV as well — Jellyfin 12.2 hands those tracks out in a usable form.

Burn-in means the server has to re-encode the whole video just to draw the subtitle onto it, which costs a lot of server CPU and drops you out of Direct Play. So the less of it, the better.

---

### Can the app always pick the original audio track?

Yes, with Jellyfin Server 12 or newer, and it is set on the server rather than in the app. In your Jellyfin profile (web or phone app → Settings → Playback), set the preferred audio language to **Original language** and switch off **Play default audio track regardless of language**. Otherwise the track marked as default inside the file still wins. In OcenFin, leave the audio language on **Server Default**.

That then applies everywhere: on the details page, in Continue watching, when the next episode starts on its own, and from the Watchlist. Episodes follow the original language of their series. A track you picked for a series and the app remembered still comes first.

The original language comes with the title's metadata. Titles added before your server moved to version 12 may not have it until their metadata is refreshed.

---

### Are there hidden remote shortcuts?

A few, in the player:

- **Number keys 0–9** jump straight to that tenth of the runtime — 5 takes you to the middle, 0 back to the start, just like on YouTube. On the Magic Remote the numbers live behind the 123 button.
- **Channel up/down** zaps through a series (or a playlist queue) like TV channels: up starts the next episode, down the previous one.

Both of these live under **Settings → Remote** and can be switched off there. The channel rocker in particular is the easiest key to hit by accident, so if it keeps yanking you into the next episode, that is where you turn it off.

The same page is where the **four colour buttons** get their job. They start out unassigned, and each one can be pointed at a single action: previous/next chapter, subtitles on/off, the subtitle or audio menu, previous/next episode, or play/pause. Subtitles on/off remembers the track you had running, so switching them back on gives you the same one rather than a menu.

That list is deliberately short, and the colour buttons only do anything during playback. Remapping arbitrary keys is not planned: the D-pad, the number keys and the channel rocker already carry fixed meanings in the player, and letting those be reassigned would mostly produce remotes that no longer work the way they look.

Everything else is reachable through the visible controls, so nothing important hides behind a key combination.

---

### The app says HTTP — can I use my self-signed certificate?

Short answer: not on the TV, and that is not something OcenFin can change.

When you enter just an address like `192.168.1.100:8096`, the app now tries **HTTPS first** and only
falls back to plain HTTP if nothing answers there. Servers reached over HTTP are marked with a small
amber **HTTP** badge in the server list and in the settings, because on that connection your password
and your access token travel the network in the clear.

If your server uses a **self-signed certificate**, or the certificate is issued for a hostname while
you connect by IP address, the HTTPS attempt fails and you land on HTTP. There is deliberately no
"accept this certificate anyway" checkbox, because a web app genuinely cannot offer one: JavaScript
has no way to switch off certificate checking. On a desktop browser you get a warning page you can
click through; the TV app has no such page, and even if the metadata request somehow succeeded, the
video player would check the certificate again and refuse.

A checkbox would therefore tick, change nothing, and leave you hunting for the problem in the wrong
place. Three real options instead:

- **A proper certificate**, e.g. Let's Encrypt via a DNS challenge. This works even for a server that
  is only reachable inside your home network, as long as you own a domain — the certificate is issued
  through DNS, so the server never has to be publicly reachable.
- **A reverse proxy** in front of Jellyfin that holds a valid certificate.
- **Stay on HTTP** if your network is trustworthy. In a home LAN that is a perfectly reasonable
  decision — the badge is a reminder, not an accusation. It matters much more on a shared or public
  network, and for a server exposed to the internet it should not be an option.

---

### How do I install the app?

You can download the app directly as an `.ipk` file from the Releases page and load it onto your TV. You can do this via the command line or, if you prefer a graphical interface, by using the **WebOS Dev Manager**.

There are plenty of tutorials online on how to activate Developer Mode on your TV, or you can simply ask any AI to explain it to you step-by-step. To ensure the app continues to work after 50 hours, you should download and activate the **"Auto Dev Token Refresh"** app (available via Homebrew or the WebOS Dev Manager) to automatically reset this time restriction.

---

### Do I need to root my TV for this?

No. The app works perfectly fine with the standard WebOS firmware, which can be updated without any issues.

In fact, I highly recommend keeping your WebOS firmware up to date, as this also updates the underlying Chromium browser engine, which makes the app run even better.

---

### Why yet another app for WebOS?

There are already good apps out there, like MoonFin, Litefin, or Breezyfin, and perhaps even others. However, I wanted to build my own app that covers our specific personal needs. This includes features like Shared Profiles, saving passwords, changing profile pictures directly on the TV, and more.

I also found it exciting to dive into TV hardware and see how much performance I could squeeze out of it. That is exactly why I chose Svelte 5: its Runes system is extremely efficient, which is clearly noticeable in the latest version of the app.

The other apps work perfectly fine, too. As is so often the case, it ultimately comes down to personal taste and what kind of user experience you prefer.

---

### How does the Watchlist feature work?

At its core, the Watchlist is just a standard playlist that appears under the name "Watchlist" (or translated into your selected app language). When you add a title to your watchlist, it simply gets collected in this playlist. You can think of it as a big pot where everything is gathered without having to constantly create custom playlists. As an opt-out feature, your latest watchlist entries are also displayed as a dedicated row on the dashboard.

Titles you have already watched will remain in the playlist itself, but they automatically disappear from the Watchlist row on your dashboard. You can rename the playlist at any time, which simply turns it into a regular playlist. If you then add a new title to your watchlist, a fresh "Watchlist" playlist will automatically be created.

Why use a playlist instead of a custom solution? It's simple. This way, you can easily add a title to the Watchlist playlist from your phone, your computer, or any other official Jellyfin app, and it will immediately show up in your Watchlist on your WebOS device using OcenFin.

---

### How does the theme music on the details page work?

It's an opt-in feature under **Settings → Content → Details**: when enabled, opening a title's details page softly fades in its theme song, and you can limit it to movies, to shows, or keep it for both, plus set the volume. Browsing within one show — say from the series page into an episode — keeps the theme playing seamlessly instead of restarting it on every page.

The important prerequisite: **your library needs theme songs.** Jellyfin looks for a `theme.mp3` next to the media; plugins like Themerr can fetch them automatically. After adding them, run a library scan — until the server reports a theme for a title, OcenFin deliberately stays silent rather than showing an error. Starting playback, leaving the page, or the screensaver kicking in all fade the music out on their own.

---

### What is the info preview in the library?

Resting on a film, series or collection in the library for two seconds opens a small box next to the poster: year, runtime or number of seasons, age rating, ratings, genres and a few lines of the plot. The rest of the screen dims slightly, the poster you are on stays bright. That way you can see what a title is about without opening its details page every time.

It is on by default, because the library is where you decide what to watch, and that is exactly when rating and plot matter. It still stays out of the way: while you move through the posters nothing shows up, only when you stop for two seconds. If you would rather not have it, switch it off under **Settings → Content → Library**.

Once the box is open, you can read your way through a row: a single press of an arrow key moves on to the next title and the box comes along right away, without waiting again. Holding a key or pressing it quickly closes the box, because then you are scrolling rather than reading; when you stop, it comes back after two seconds. Back closes only the box and leaves you where you are, OK opens the title as usual. With the Magic Remote, let the pointer rest on a poster.