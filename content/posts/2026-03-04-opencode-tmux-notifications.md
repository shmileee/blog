---
title: OpenCode + tmux notifications for idle agents
description: A small OpenCode plugin marks the tmux window where an agent is waiting for input and sends a macOS notification only when the terminal is in the background.
date: 2026-03-04 09:00:00
categories:
  - opencode
  - tmux
  - devex
---

I keep several [OpenCode](https://opencode.ai) sessions running, one per
[tmux](https://github.com/tmux/tmux) window. When one goes idle, I know
something finished, but I don’t know which window needs my attention.
[PeonPing](https://www.peonping.com) does a great job of playing a sound
for every event, but those sounds kept distracting me. So I wrote a small
OpenCode plugin. It marks the window that needs me in the tmux window list and sends a
macOS notification only when the terminal is in the background.

> [!NOTE] Versions
>
> I’m using OpenCode’s plugin API as of March 2026, tmux, and
> [Alacritty](https://alacritty.org) on macOS. You’ll find the complete
> plugin and the `tmux.conf` snippet in
> [this gist](https://gist.github.com/shmileee/f8b9d0e380a53055e14fe6403c86e2cf).
> I’ve shortened the listings below.

## The result

<figure class="media-figure media-figure-wide">
  <div class="media-frame media-frame-dark media-frame-scroll" tabindex="0" role="region" aria-label="Scrollable tmux status-line screenshot">
    <img
      src="/blog-static/opencode-tmux-notification.png"
      alt="tmux status line showing the waiting marker"
      width="1310"
      height="38"
    />
  </div>
  <figcaption>
    A ● in the tmux window list marks the window where the agent is waiting for input.
  </figcaption>
</figure>

<figure class="media-figure media-figure-compact">
  <div class="media-frame media-frame-light">
    <img
      src="/blog-static/opencode-macos-notification.png"
      alt="macOS notification for OpenCode"
      width="797"
      height="255"
    />
  </div>
  <figcaption>
    The notification names the tmux window and appears only when Alacritty is in the background.
  </figcaption>
</figure>

## How the plugin decides

[OpenCode plugins](https://opencode.ai/docs/plugins) are TypeScript modules
that Bun runs from `~/.config/opencode/plugins/`. A plugin exports an async
function that returns one generic `event` handler and named hooks for a few
specific events. The shell commands below use Bun’s `$`. For each event, the
plugin decides whether to show the marker and whether to send a notification.

| Event | Meaning | Effect |
| --- | --- | --- |
| `session.idle` | the agent has finished and is waiting for me | show the marker, then notify me only if the terminal is in the background |
| `permission.ask`, `permission.updated` | the agent needs approval | show the marker |
| `session.status` with `busy` | the agent is working again | clear the marker |
| `chat.message` | I typed something | clear the marker |

Permission prompts come in bursts, usually while I’m already looking at the
terminal. They mark the window without sending a notification. Here’s the
basic structure of the plugin.

```ts title="~/.config/opencode/plugins/tmux-window-notification.ts"
import { $ } from "bun";
import type { Plugin } from "@opencode-ai/plugin";

const TITLE = "OpenCode";
const OPTION = "@opencode_waiting";
const MARK = "●";
const TERMINAL = /alacritty/i;

export const TmuxWindowNotification: Plugin = async () => {
  const pane = (await $`printenv TMUX_PANE`.text()).trim() || null;
  const windowId = pane ? await tmuxQuery(pane, "#{window_id}") : null;

  return {
    event: async ({ event }) => { /* ... below ... */ },
    "permission.ask": async () => setWaiting(windowId, true),
    "chat.message": async () => setWaiting(windowId, false),
  };
};
```

## Pinning the window

`TMUX_PANE` identifies the pane where OpenCode started. The plugin looks up
the corresponding window ID once, when it loads. Otherwise, each event would
go to whichever window happened to be active at the time. That’s the one
window that doesn’t need a marker.

```ts
const tmuxQuery = async (target: string, format: string) => {
  const args = ["display-message", "-p", "-t", target, format];
  return (await $`tmux ${args}`.text()).trim();
};

// "work:3 api": session, window index and name for the notification
const windowLabel = (pane: string) =>
  tmuxQuery(pane, "#S:#I #{window_name}");
```

## The marker

The plugin sets or unsets a tmux option on the pinned window. The status
line displays the marker, and tmux clears it when I select the window.
The plugin remembers the last state, so a burst of events that all request
the same state triggers just one command.

```ts
let waitingState: boolean | null = null;

const setWaiting = async (
  windowId: string | null,
  waiting: boolean,
) => {
  if (!windowId || waitingState === waiting) return;
  const args = waiting
    ? ["-q", "-t", windowId, OPTION, MARK]
    : ["-q", "-u", "-t", windowId, OPTION];
  try {
    await $`tmux set-window-option ${args}`;
    waitingState = waiting;
  } catch {
    // tmux is gone or the window is; nothing to mark
  }
};
```

## The notification

The plugin sends macOS notifications through `osascript`. It checks which
application is in the foreground first. If I’m already in the terminal when
a session finishes, I get a marker without a pop-up.

```ts
const FRONTMOST = [
  'tell application "System Events"',
  "to get name of first application process whose frontmost is true",
].join(" ");

const terminalInFront = async () => {
  try {
    const name = (await $`osascript -e ${FRONTMOST}`.text()).trim();
    return TERMINAL.test(name);
  } catch {
    return false;
  }
};

const notify = async (message: string) => {
  const script = [
    "on run argv",
    "set {msg, ttl} to argv",
    'display notification msg with title ttl sound name "Pop"',
    "end run",
  ];
  const flags = script.flatMap((line) => ["-e", line]);
  await $`osascript ${flags} ${message} ${TITLE}`;
};
```

## The event handler

The generic handler implements the logic in the table. The status in
`session.status` events sometimes arrives as a string and sometimes as an
object, so the handler extracts the status type when it gets an object.

```ts
event: async ({ event }) => {
  if (event.type === "session.status") {
    const status = event.properties?.status;
    const type = typeof status === "object" ? status?.type : status;
    if (type === "busy") await setWaiting(windowId, false);
    return;
  }

  if (event.type === "permission.updated") {
    await setWaiting(windowId, true);
    return;
  }

  if (event.type !== "session.idle") return;

  await setWaiting(windowId, true);
  if (await terminalInFront()) return;

  const label = pane ? await windowLabel(pane) : null;
  await notify(
    label ? `Waiting for input in ${label}` : "Waiting for your input",
  );
},
```

## The tmux side

The status line shows the marker when the option is set, and three hooks
clear it when the window is selected or the client regains focus.

```text title="~/.tmux.conf"
# the marker, drawn before the window index while the option is set
set -g @waiting '#{?@opencode_waiting,#[fg=colour153]● ,}'
setw -g window-status-current-format ' #{E:@waiting}#I:#W#F '
setw -g window-status-format ' #{E:@waiting}#I:#W#F '

# clear it when the window is selected or the terminal regains focus
set-hook -g after-select-window 'setw -qu @opencode_waiting'
set-hook -g session-window-changed 'setw -qu @opencode_waiting'
set-hook -g client-focus-in 'setw -qu @opencode_waiting'
```

`#{E:@waiting}` expands the option’s value as a format. That lets me write
the condition once and reference it in both window formats.

## Limitations

The notification code is specific to macOS. It uses `osascript` both to show
the pop-up and to check which app is in the foreground. On Linux, the
equivalents would be `notify-send` and a compositor-specific query.

The plugin identifies the terminal by matching the active application’s
name against a regular expression. If you use a different terminal,
edit `TERMINAL`.

`TMUX_PANE` has to be in OpenCode’s environment. Starting OpenCode inside
tmux takes care of that. If you start OpenCode elsewhere, the plugin still
sends a generic notification but can’t mark a window.

Two OpenCode sessions in the same window share a marker. Selecting the
window clears it for both.
