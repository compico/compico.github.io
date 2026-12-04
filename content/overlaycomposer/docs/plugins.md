---
title: "Widgets and plugins"
description: "Add widgets, install plugins from the store, and manage standalone plugins."
weight: 6
---

There are three ways to get a widget onto a layout. All start with **+ Add Source**.

## 1. A web page (iframe)

Enter the URL of any widget (the same address you would give to an OBS Browser Source). If the site refuses to be embedded (alerts of some donation services), tick **Load via server proxy**: the app opens the page through itself and strips the headers that forbid embedding. HTTP, WebSocket and long-poll work through it.

## 2. A local HTML file

**Add Source → HTML file**: choose a `.html` file (CSS, JS and images next to it are picked up) or a whole folder. The app creates a plugin without permissions in `plugins/local-<name>/` and puts it on the scene. Edits to those files are picked up when the widget page reloads. Up to 64 files and 6 MB; with several HTML files name the main one `index.html`.

## 3. Plugins

A plugin is a ready-made widget with settings and, if needed, access to Twitch chat, storage or a server part.

**Add Source → Plugin store…** lists plugin repositories. The default is [compico/oc-plugins](https://github.com/compico/oc-plugins); you can add any repository as `owner/repo`, `owner/repo@branch-or-tag` or a github.com link. The catalog shows each plugin's version, requested permissions and the commit it is built from, and installs, updates and removes plugins with a button.

If a plugin needs a newer plugin API than your Overlay Composer has (the version is shown in the settings as **Plugin API**), the store shows **Update the app** instead of **Install**: update Overlay Composer first. An update is offered when the version in the repository is higher (or the files changed). New permissions are confirmed separately. To pin the code use a tag or a commit: `owner/repo@v1.2.0`. For private repositories add a fine-grained GitHub token (`Contents: Read-only`) in the store dialog; it is stored encrypted and sent only to `api.github.com`.

Installed widgets appear in **Add Source → Widgets**. After adding one, select its layer and edit its settings in the right panel (only the values you changed are saved; ↺ resets to the default).

### Permissions

A widget asks for what it needs; the list is shown when you add it and can be changed in the layer properties. Without a permission the call is rejected.

| Permission | What it allows |
|---|---|
| `chat.read` | read the chat of a Twitch channel |
| `chat.send` | write to the chat as the bot or the streamer |
| `chat.moderate` | delete messages, time out and ban viewers in your channel chat as you |
| `chat.sendAsStreamer` | write messages to your channel chat as you (the streamer), not as the bot |
| `chat.automod` | see chat messages that Twitch AutoMod is holding for review, and approve or deny them as you |
| `twitch.events` | see your channel events: follows, subscriptions, gifts, bits and raids (read only) |
| `twitch.channel` | read and change the title and category of your Twitch channel, search Twitch categories |
| `storage` | keep JSON data of the plugin on this computer |
| `twitch.events` | **see your channel events**: follows, subscriptions and resubscriptions, gifted subscriptions, bits, incoming raids (for the Dashboard event feed widget); read only, no actions. Needs three more Twitch permissions, `moderator:read:followers`, `channel:read:subscriptions` and `bits:read`: after the update open Settings → Twitch and connect the streamer account again. Twitch gives subscriptions and bits only to affiliates and partners; an unavailable kind of event simply does not arrive |
| `net.local` | GET requests to programs on this computer (for example tosu) |

A widget is third-party code. It runs in a sandboxed iframe with no access to the app API, but everything you permit it does on your behalf: install plugins only from authors you trust.

## Standalone plugins (WebAssembly)

Besides widgets there are **standalone** plugins: one `.wasm` file that runs inside the app, with no window of its own. It answers HTTP requests, receives events (for example a channel point reward), stores data, writes to the chat as the bot, publishes events to other programs, and can bring its own widgets and a settings page.

Install: open **🧩 Plugins** in the header and go to the **Store** tab. It lists the standalone plugins of the repositories you added; **Install** downloads the release and checks that the file is exactly the published one. You can also download `<id>.wasm` from the plugin's release (for [compico/oc-plugins](https://github.com/compico/oc-plugins/releases) the tags are `<id>-v<version>`) and put it into the plugins folder; **Rescan** picks up new files. In the **Installed** tab the plugin card lets you grant permissions, edit settings and restart it.

A new plugin gets **no permissions** until you tick them.

### Dashboard

The home page (`/`) is the **Dashboard**: a control window for the stream made of plugin widgets that declare the `dashboard` area (for example, from the `twitch-tools` plugin: **Twitch chat (moderation)**, where the **⋯** menu next to a message deletes it, times the viewer out for 1, 5, 10 or 30 minutes, or bans them; and **Stream info** to change the stream title and category: type part of a name or an abbreviation such as `ds` or `gta`, the list shows recent and popular categories first). **Edit layout** switches the tiles to editing: drag a tile by its title to reorder, drag the corner to resize (the size snaps to the grid), **✕** removes a tile, **Add widget** adds one, **Reset** restores the default. The layout is stored by the app. Widgets show up here only on the computer where Overlay Composer runs; a plugin that is not running or lacks a permission shows what to do instead of the widget. The app opens the Dashboard when it starts, and the editor is at `/editor` (a link in the Dashboard header and a separate tray item). The Dashboard layout is included in export, import and automatic backups of the settings.

Every widget has areas it can live in: `overlay` (the scene, OBS), `dashboard` and `deck`. The widget list in **Add Source** shows only the widgets made for the scene.

### Updates and rollback

- On start and by a button the app checks installed plugins; a new version appears in the notification center (the bell). Nothing is installed by itself.
- Before updating the window shows the changes of **every** version you skipped and, where the author wrote it, **What to do after updating**. If the new version asks for more permissions, they are listed and stay **not granted** until you grant them.
- You can pick any version: the latest, a range such as `^1.5`, or an exact one. Going back to an older version is possible; the newer one may have changed the plugin's saved data, so the window warns you.
- **Export lock** saves the list of installed plugins with exact versions, **Restore from lock…** installs the same set on another computer after showing a plan. Files, permissions and settings are not in it. (The same list is part of the settings backup.)
- A plugin marked **Deprecated** has been replaced by its author; the card shows the reason and a button to the replacement.

![Settings page of the music requests plugin](/overlaycomposer/img/plugin-settings.png)
*The settings page of the `music` plugin (track requests for channel points): the reward, the player, the queue and the ban list.*

| Permission | What it allows |
|---|---|
| `storage` | keep data |
| `net.http` | outgoing HTTP requests (never to loopback or private networks) |
| `twitch.redemption` | receive reward redemptions and fulfil or cancel them |
| `timer` | host timers |
| `events.publish` | publish events to subscribers |
| `chat.send` | write to the chat of the streamer's channel as the bot, also as a reply to a message |
| `chat.command.read` | receive the chat commands (`!np`…) that the plugin lists; the permission window shows exactly which. The rest of the chat stays hidden |
| `chat.read` | read **the whole chat** of the streamer's channel: every viewer's message, not only commands (for chat widgets); the window says so explicitly |
| `twitch.channel` | **change the title and category of your channel as the streamer** and search Twitch categories (for a stream-settings widget); the window says so explicitly. Changing needs one more Twitch permission, `channel:manage:broadcast`: after an update the notification center asks to reconnect the streamer account (**Settings → Twitch**); reading and searching work without it |
| `chat.moderate` | **moderate the chat as the streamer**: delete a message, time out or ban a viewer (for a moderation widget); the window says so explicitly. Twitch needs extra permissions for this: after an update the notification center asks to reconnect the streamer account (**Settings → Twitch**) |
| `chat.sendAsStreamer` | **write to your channel chat as the streamer** (for a chat widget with an input line); the window says so explicitly. Messages look like you wrote them yourself; `chat.send` (the bot) does not allow this and the other way round. No extra Twitch permission is needed |
| `chat.automod` | **see messages held by AutoMod and decide on them as the streamer** (for the Dashboard chat widget). Held messages never reach the regular chat, so only a plugin with this permission sees them; the window says so explicitly. Needs one more Twitch permission, `moderator:manage:automod`: after the update open Settings → Twitch and connect the streamer account again |
| `net.local` | talk to a program on this computer at the addresses the plugin lists (for example `127.0.0.1:24050`); the window shows them |

Giving or changing permissions restarts the plugin. A plugin that crashes 5 times in a minute is stopped until you restart it. Everything the plugin logs goes to the app log tagged `plugin=<id>`.

## Write your own

See [Writing plugins](../plugin-development/): HTML widgets and standalone plugins in Go.
