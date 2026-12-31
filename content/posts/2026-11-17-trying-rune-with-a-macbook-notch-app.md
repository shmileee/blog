---
title: Trying Rune with a small MacBook notch app
description: I tried Rune, a new Rust UI framework, on a small MacBook notch app.
date: 2026-11-17 14:00:00
categories:
  - rust
  - macos
  - devex
---

[Rune](https://github.com/anomalyco/rune) is a new Rust UI framework from
Anomaly, the people behind [OpenCode](https://github.com/anomalyco/opencode).
Its repository appeared in late October 2026, and it describes itself in
one line: "A native GPU-rendered Rust UI framework for macOS, Windows,
Linux and the web, with its own renderer, text, layout and springs." The
second line is the one that makes it interesting for someone like me:
"Every app can run headless, so an agent can render to PNG, dump the
element tree and drive it with scripted input." I'm not a Rust developer,
and most of the code in this post was written by a coding agent.

To try it, I built something small:
[Notch Assistant](https://github.com/shmileee/notch-assistant), a panel
that hangs off the MacBook notch and shows my FireHydrant on-call
rotation and open incidents. I'll give you a quick tour of the app, share
what it was like to build with Rune, and compare it with other Rust UI
frameworks.

> [!NOTE] Source
>
> Code is quoted from
> [notch-assistant](https://github.com/shmileee/notch-assistant/tree/c218d0d800affe8a6c810428887f776cc2f55eb5)
> at `c218d0d`, which pins Rune in
> [`Cargo.toml`](https://github.com/shmileee/notch-assistant/blob/c218d0d800affe8a6c810428887f776cc2f55eb5/Cargo.toml#L8-L11).
> The video comes from the repository. It shows the real app running in
> demo mode with mock data and made-up names. A script moves the pointer.

## The app

Hover over the notch and the panel springs open. Move the pointer away and it
closes. Here's a quick tour that ends in Settings.

<figure class="media-figure media-figure-wide wide">
  <div class="media-frame media-frame-dark">
    <video
      src="/blog-static/notch-assistant-demo.mp4"
      poster="/blog-static/notch-assistant-demo-poster.webp"
      width="1920"
      height="1246"
      controls
      playsinline
      preload="metadata"
      aria-label="A small black panel at the top of a purple gradient springs open to show who's on call. It switches to two open incidents and back, closes when the pointer leaves, then reopens. Clicking the gear opens Settings. After a key is pasted and saved, the panel reads Live."
    ></video>
  </div>
  <figcaption>Hover over the notch, switch tabs, move away, then reopen the panel and click ⚙ to open Settings. Once the app saves a made-up key, the connection test passes and the panel switches to Live.</figcaption>
</figure>

The On-call tab shows who's on primary and secondary duty, how much of my
shift is left, and five weeks of the rotation. The Incidents tab lists the
team's open incidents. On a display without a notch, the panel sits in the
middle of the menu bar. The ⚙ button opens Settings, where I enter my
FireHydrant API key, my team, and my name as it appears on the schedule. The
app stores the key in Keychain. When I save the settings, the app tests the
connection and the top bar switches from "Mock data" to "Live" if the test
passes. The app refreshes every five minutes. It's a small experiment, so I
wouldn't rely on it as a pager. You can install the app with Homebrew.

```bash
brew install --cask shmileee/tap/notch-assistant
```

## Working with Rune

A Rune app is a view function: given the app's state, it returns a tree
of elements. Handlers change the state, the view runs again, and Rune
animates the difference. For the panel's entire opening and closing
animation, all I needed was one keyed element with two possible sizes and a
spring.

```rust title="src/view.rs"
let shape = if open {
    col().w(PANEL.0).max_h(PANEL.1)
} else {
    col().size(s.geo.width + 2.0 * WING, s.geo.height)
};
let island = shape.key("island").hit().fill(BLACK)
    .corners([0.0, 0.0, r, r]).clip_corners([0.0, 0.0, r, r])
    // ... a shadow while open ...
    .motion(SPRING)
    // ... hover and press handlers ...
    .child(body);
```

Rune handles the rest of the animation, even if a hover interrupts it halfway
through. Putting the panel above the menu bar took just a few lines. Rune has
_overlays_, surfaces that sit above every app without taking keyboard focus.
A handful of options let the panel follow the pointer from one display to the
next and let clicks through everywhere except on the panel itself.

Rune's README tells you to give your agent the repository and have it
"check its own work headlessly by rendering PNGs and inspecting the
element tree", and the app is set up for that. It has named scenes with the
clock fixed at a specific time. You can render any of them to a PNG without
opening a window. That's how the app's README screenshots were made.

```bash
cargo run -- --scene open --snap snaps/open.png
```

The same tools can replay a script of timed pointer events in a scene and
record a video. Rune was easy to work with, and it's fast. On a Mac with
Apple silicon, rendering all 757 frames of a 12.6-second scripted tour took
6.1 seconds. Median CPU time per frame was a third of a millisecond.

Rune is pre-release, though, and it shows in small ways. Its README asks
you to "Pin a rev of `dev`", which the app does. Rune drops quit requests
from overlays, so the panel's × button did nothing until I routed the
request through the Settings window. And a headless
render has no notch: it draws every pixel, including the ones the
hardware hides, so I only noticed the missing text under
the notch on the MacBook itself.

## How it compares

There are several Rust UI frameworks already, and I'm no expert in any
of them, so take this as a map rather than a review. Each description is
the project's own:

| Framework | In its own words | Draws with |
| --- | --- | --- |
| [egui](https://github.com/emilk/egui) | "an easy-to-use immediate mode GUI" | wgpu or glow |
| [iced](https://github.com/iced-rs/iced) | "inspired by Elm" | wgpu, or tiny-skia in software |
| [Slint](https://github.com/slint-ui/slint) | a "declarative GUI toolkit" with its own markup language | femtovg, Skia, or software |
| [GPUI](https://www.gpui.rs/) | "hybrid immediate and retained mode" | the GPU |
| [Tauri](https://github.com/tauri-apps/tauri) | apps "with a web frontend" | the system webview |
| Rune | "its own renderer, text, layout and springs" | its own renderer, on Metal or wgpu |

As far as I can tell, Rune's view function puts it closest to iced. Like
GPUI, Rune is GPU-accelerated. What stands out is how much emphasis Rune puts
on running without a window. The second line of its README mentions headless
rendering, scripted input, and an inspectable element tree. For an app mostly
written by an agent, that's a good fit.

## Where to from here?

Notch Assistant does one small job, and it was a pleasant way to find out
what Rune is like: easy to pick up, quick to render, and built with
coding agents in mind. Rune is young and moving fast, so
I'd pin a revision and expect things to change.

If you want to try either project, the app's
[repository](https://github.com/shmileee/notch-assistant) has the source,
and Rune's README suggests starting from its `examples/hello`.
