<div align="center">

# 🚂 Hype Train Overlay

**A single-file Twitch Hype Train overlay for OBS — with live chat announcements and a built-in visual customizer.**

[![Single file](https://img.shields.io/badge/single%20file-HTML-E34F26?logo=html5&logoColor=white)](#)
[![Build](https://img.shields.io/badge/build%20step-none-brightgreen)](#)
[![Streamer.bot](https://img.shields.io/badge/Streamer.bot-v1.0.2%2B-9146FF)](https://streamer.bot)
[![Twitch EventSub](https://img.shields.io/badge/EventSub-v2-9146FF?logo=twitch&logoColor=white)](https://dev.twitch.tv/docs/eventsub/reference/hype-train)
[![OBS](https://img.shields.io/badge/OBS-Browser%20Source-302E31?logo=obsstudio&logoColor=white)](https://obsproject.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<img src="[docs/overlay.png](https://github.com/MrrZed0/Twitch-Hype-Train-Overlay/blob/main/overlay.png?raw=true)" alt="The Hype Train overlay showing level 1 at 50%" width="640">

</div>

---

## Contents

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Quick start — Streamer.bot](#quick-start--streamerbot-recommended)
- [Quick start — Twitch direct](#quick-start--twitch-direct)
- [Add it to OBS](#add-it-to-obs)
- [Chat messages](#chat-messages)
- [Customizing the look](#customizing-the-look)
- [Testing without a real train](#testing-without-a-real-train)
- [Troubleshooting](#troubleshooting)
- [Security](#security)
- [How it works](#how-it-works)
- [FAQ](#faq)
- [License](#license)

---

## What it does

Shows a live Hype Train bar on stream, and posts to your chat as the train progresses.

| | Feature |
|---|---|
| 📊 | **Live overlay** — level badge, progress bar, percentage, points to next level, countdown timer, top contributor |
| 💬 | **Chat announcements** — on start, at any percentage milestones you choose, on level up, and on end |
| 📈 | **Text progress bar in chat** — `[██████████░░░░░░░░░░] 50%` with fully configurable characters and length |
| 🎨 | **Visual customizer** — colors, fonts, size, position, bar style, what to show; live preview, no code |
| ✨ | **Train types** — Golden Kappa, Treasure and Mythic trains retint automatically; shared trains are tagged |
| 🔌 | **Two data sources** — Streamer.bot (nothing to authorize) or Twitch EventSub directly |
| 🧪 | **Simulator** — style and position it without waiting for a real train |
| 📦 | **One file** — no server, no build step, no dependencies, no npm |

---

## Requirements

- **OBS Studio** (or any streaming software with a Browser Source)
- A **Twitch Affiliate or Partner** channel — Hype Trains don't exist on regular accounts
- **Either** [Streamer.bot](https://streamer.bot) **v1.0.2+**, **or** a Twitch application of your own

> [!IMPORTANT]
> Streamer.bot must be **v1.0.2 or newer**. That release moved Hype Train events to Twitch's **v2** API, and Twitch has since retired v1 entirely. On older builds **no hype train events arrive at all** — the overlay will connect happily and then sit there doing nothing.

---

## Quick start — Streamer.bot *(recommended)*

Streamer.bot already holds your Twitch authorization, so the overlay needs **no client ID and no token**.

### 1. Enable the WebSocket server

In Streamer.bot: **Servers/Clients → WebSocket Server** → tick **Enabled**.

Defaults are `127.0.0.1` on port `8080`, which is what the overlay expects.

### 2. Create one action for chat

Only needed if you want chat announcements. Skip if you just want the visual overlay.

1. Make a new action called **`Hype Chat`** *(no trigger needed — the overlay calls it by name)*
2. Add one sub-action: **Twitch → Chat → Send Announcement**
3. Set the message to exactly:

```
%message%
```

The overlay builds the full text — bar, percentage, level — and passes it in as `%message%`. That keeps your wording editable in the customizer instead of buried in sub-actions.

### 3. Connect

Open `hypetrain-overlay.html` in any browser, leave **Data source** on *Streamer.bot*, press **Connect**.

> [!TIP]
> Press **List actions** to have Streamer.bot report its real action names — handy for catching a typo or a stray space in the name.

### Alternative: skip the action entirely

Set **Send chat via** to `SendMessage` and the overlay posts directly, with no action required.

Two trade-offs: it requires a WebSocket password (`SendMessage` is the one request Streamer.bot always authenticates), and it sends a **plain message** rather than a highlighted announcement.

---

## Quick start — Twitch direct

<details>
<summary><b>Click to expand</b> — for running without Streamer.bot</summary>

<br>

The overlay talks to Twitch itself. Nothing else needs to be running, but you'll need your own app.

1. Go to [dev.twitch.tv/console/apps](https://dev.twitch.tv/console/apps) → **Register Your Application**
   - **OAuth Redirect URL:** `http://localhost:3000`
   - **Category:** Broadcasting Suite (any is fine)
   - **Client Type:** Public
2. Copy the **Client ID** into the overlay and press **Get token**
3. Approve on Twitch. You'll land on a page that fails to load — **that's expected**. Copy the entire URL from the address bar
4. Paste it into the **Token** field and press **Validate & save**

The overlay reads your channel ID and client ID out of the token itself, so there's nothing else to fill in.

**Scopes requested:**

| Scope | Used for |
|---|---|
| `channel:read:hype_train` | Receiving hype train events — **required** |
| `moderator:manage:announcements` | Posting highlighted announcements |
| `user:write:chat` | Posting normal chat messages |
| `user:bot` | Chat write permission |

> [!NOTE]
> The token must belong to **the broadcaster** — not a mod or a bot account. Twitch only sends hype train data to the channel owner. Implicit-flow tokens last roughly 60 days, after which you re-run **Get token**.

</details>

---

## Add it to OBS

1. Save `hypetrain-overlay.html` somewhere permanent — **not** Downloads or a temp folder
2. In the customizer, press **Copy OBS URL**
3. In OBS: <kbd>+</kbd> → **Browser**
4. Leave **Local file** **unchecked** and paste the URL into the **URL** box

> [!WARNING]
> **Local file** mode strips the query string, which is where your settings live. You must paste the full `file:///…?obs=1&cfg=…` URL into the **URL** field instead.

5. Set **Width** `1920`, **Height** `1080`
6. Leave **Shutdown source when not visible** **off**, so the connection stays alive

**To restyle later:** change settings in the customizer → **Copy OBS URL** again → paste into the source → press **Refresh**.

---

## Chat messages

Every message is a template. Defaults:

```text
🚂 HYPE TRAIN STARTED! Level 1 — cheer or sub to keep it rolling! [█░░░░░░░░░░░░░░░░░░░] 7%

🚂 Hype Train is at 50% of Level 3 — [██████████░░░░░░░░░░] 1,215/2,430 points. Push it!

🚂 LEVEL 4 REACHED! [██░░░░░░░░░░░░░░░░░░] 8% toward Level 5. Top: CoolViewer42 (5,000)

🚂 Hype Train ended at Level 4 with 18,200 total points. Thank you all! Top contributor: CoolViewer42
```

### Placeholders

| Placeholder | Gives you | Example |
|---|---|---|
| `{level}` | Current level | `3` |
| `{nextlevel}` | The level being worked toward | `4` |
| `{percent}` | Percent through the current level | `50` |
| `{bar}` | Text progress bar | `[██████████░░░░░░░░░░]` |
| `{progress}` | Points into the current level | `1,215` |
| `{goal}` | Points needed for the next level | `2,430` |
| `{total}` | Total points this train | `9,800` |
| `{top}` | Top contributor's name | `CoolViewer42` |
| `{topamount}` | What they contributed | `5,000` |
| `{toptype}` | How they contributed | `bits` |
| `{timeleft}` | Time remaining | `3:31` |
| `{typelabel}` | Train type | `GOLDEN KAPPA` |
| `{channel}` | Your channel name | `yourname` |
| `{athlevel}` | All-time high level[^ath] | `7` |
| `{athtotal}` | All-time high points[^ath] | `42,000` |

[^ath]: All-time-high values are only available in Twitch-direct mode, where the overlay can call the Get Hype Train Status endpoint.

### Milestones

**Milestones (% of level)** takes a comma-separated list, so `25,50,75` fires three times per level.

Each milestone fires **once per level** and re-arms when the train levels up — so a `50` milestone posts at 50% of level 1, then again at 50% of level 2, and so on.

> [!NOTE]
> Messages are capped at Twitch's 500-character limit, and **Min gap between posts** (default 5s) keeps a fast-moving train from flooding chat.

---

## Customizing the look

Everything below is live — the preview updates as you drag.

<details>
<summary><b>Layout</b></summary>

| Setting | Notes |
|---|---|
| Corner | Nine anchor positions |
| Offset X / Y | Distance from that corner |
| Width | 220–900 px |
| Scale | 0.5× – 2.5× |
| Base text size | Everything else scales from this |

</details>

<details>
<summary><b>Style</b></summary>

| Setting | Notes |
|---|---|
| Font | Seven built-in stacks, or any **Google Font** by name |
| Title | Text, case, weight, letter-spacing, color |
| Panel | Background color, opacity, blur, corner radius, padding |
| Border | Color, opacity, width |
| Text outline | Dark outline for readability over bright video |
| Level badge | Background and text color |
| Bar | Height, radius, track color/opacity, gradient start and end |
| Bar effects | Glow, animated stripes, tick marks, percent inside the bar |
| Type tint | Auto-recolor for Golden Kappa / Treasure / Mythic |

</details>

<details>
<summary><b>What to show</b></summary>

Toggle each independently: title, level badge, countdown timer, percent, points, top contributor, train type tag, shared-train tag, all-time high.

- **Show while idle** keeps the overlay on screen so you can position it, then turn it back off
- **Hide this long after it ends** controls the lingering end state (0–60s)

</details>

### Sharing your setup

**Export settings** copies your styling as JSON — secrets excluded — so you can share a look or back it up. **Import settings** pastes it back.

---

## Testing without a real train

| Button | Does |
|---|---|
| **Start train** | Fires a fake train at level 1 |
| **+12%** | Adds progress |
| **Level up** | Jumps to the next level |
| **Jump to 50%** | Tests your milestone message |
| **End** | Ends the train |
| **Auto demo** | Loops the whole lifecycle continuously |

> [!TIP]
> Simulated events **do not post to chat** unless you tick **Allow chat during tests**. You can restyle mid-stream without spamming viewers.

---

## Troubleshooting

<details>
<summary><b>Streamer.bot — socket won't connect</b></summary>

Check **Servers/Clients → WebSocket Server** is Enabled and the host/port match the overlay.

If OBS is on a **different PC**, set the server's host to `0.0.0.0` and point the overlay at that machine's LAN address.

</details>

<details>
<summary><b>Streamer.bot — connects, but no hype train events</b></summary>

You're almost certainly below **v1.0.2**. Update Streamer.bot, then re-authorize Twitch so the new scopes apply.

</details>

<details>
<summary><b>Streamer.bot — chat posts do nothing</b></summary>

- The action name in the overlay must match Streamer.bot **exactly** — press **List actions** to check
- The sub-action's message must be `%message%` (or whatever you set as **Argument name**)
- Closed with code `4009` means a wrong or missing WebSocket password

</details>

<details>
<summary><b>Streamer.bot — fields show "not found"</b></summary>

Open **Last hype train event received (field inspector)**, look at the real payload, and type the correct key names into the override boxes.

Streamer.bot doesn't publish a schema for these events and the field names have shifted between versions, so the overlay auto-detects them — the inspector is the fallback when detection misses.

</details>

<details>
<summary><b>Twitch direct — "subs: 0/3" with a 403</b></summary>

The token is missing `channel:read:hype_train`. Re-run **Get token**.

</details>

<details>
<summary><b>Twitch direct — chat posts fail with 401</b></summary>

Announcements need `moderator:manage:announcements`; plain messages need `user:write:chat`. Both are requested by **Get token** — re-run it, or switch **Post as** to *Normal chat message*.

</details>

<details>
<summary><b>"Failed to fetch" / network errors</b></summary>

Some builds block API calls from `file://` pages. Serve the folder instead:

```bash
cd /path/to/the/folder
python -m http.server 3000
```

Then use `http://localhost:3000/hypetrain-overlay.html` everywhere — including as your Twitch app's redirect URL.

</details>

<details>
<summary><b>The overlay is invisible in OBS</b></summary>

That's deliberate — it stays hidden while no train is running. Turn on **Show while idle** to position it, then turn it back off.

</details>

---

## Security

> [!CAUTION]
> **In Twitch-direct mode, the OBS URL contains your access token.** That's how OBS authenticates without a login screen.
>
> - Don't show the OBS source properties, the customizer page, or the URL on stream
> - Don't paste the URL anywhere public
> - If it leaks, revoke it at [twitch.tv/settings/connections](https://www.twitch.tv/settings/connections)

In **Streamer.bot mode there is no token in the file at all** — Streamer.bot keeps the authorization on its side. The only secret the URL can carry is your WebSocket password, and only if you set one.

**Export settings** always strips the token and the password.

---

## How it works

```mermaid
flowchart LR
    T[Twitch] -->|EventSub v2| S[Streamer.bot]
    S -->|WebSocket| O[Overlay in OBS]
    O -->|DoAction| S
    S -->|Announcement| C[Twitch chat]
    T -.->|EventSub v2 direct mode| O
    O -.->|Helix API| C
```

- **Streamer.bot mode** — connects to the local WebSocket server, authenticates if a password is set, and subscribes to `HypeTrainStart`, `HypeTrainUpdate`, `HypeTrainLevelUp` and `HypeTrainEnd`. Chat goes back out through `DoAction` or `SendMessage`.
- **Twitch-direct mode** — opens an EventSub WebSocket, subscribes to `channel.hype_train.begin`, `.progress` and `.end` at **version 2**, and posts chat through the Helix API. On startup it calls Get Hype Train Status, so refreshing mid-train picks the train back up.
- **Reconnects** automatically with exponential backoff, and watches for keepalive silence.
- **Joining mid-train** is silent — the overlay adopts a running train without announcing a start that already happened, and without replaying milestones already passed.

Settings are stored in `localStorage` and encoded into the OBS URL, which is how OBS picks them up without sharing storage with your browser.

---

## FAQ

<details>
<summary><b>Do I need both Streamer.bot and a Twitch app?</b></summary>

No — pick one. Streamer.bot mode needs no Twitch app at all.

</details>

<details>
<summary><b>Can I run this without Streamer.bot running?</b></summary>

Only in Twitch-direct mode. In Streamer.bot mode, Streamer.bot has to be running whenever you stream.

</details>

<details>
<summary><b>Will it work on a mod or bot account?</b></summary>

No. Twitch only sends hype train data to the broadcaster.

</details>

<details>
<summary><b>Can I run two of these with different styles?</b></summary>

Yes. Each OBS browser source carries its own settings in its URL, so you can point two sources at the same file with different `cfg` values.

</details>

<details>
<summary><b>Does it work in Streamlabs / XSplit?</b></summary>

Anything with a Chromium-based browser source should work, though only OBS is tested.

</details>

---

## Contributing

Issues and pull requests welcome.

- [ ] Sound effects on level up
- [ ] Per-level color themes
- [ ] Contributor leaderboard panel
- [ ] YouTube / Kick equivalents

---

## License

[MIT](LICENSE) — do whatever you like with it.

<div align="center">
<sub>Not affiliated with Twitch, OBS Project, or Streamer.bot.</sub>
</div>
