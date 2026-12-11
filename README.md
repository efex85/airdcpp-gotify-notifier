Quick install: In the client, install from url: https://raw.githubusercontent.com/efex85/airdcpp-gotify-notifier/main/release/1.0.0/airdcpp-away-gotify-notifier-1.0.0.tgz


# airdcpp-away-gotify-notifier

An AirDC++ Web Client extension that sends a [Gotify](https://gotify.net/) push
notification whenever you receive a new private message while away mode
(idle or manual) is enabled, and (optionally, independent of away mode)
whenever your nick is mentioned in a hub's public chat.

## How it works

**Private messages (away mode only):**

- Subscribes to the `system` API's `away_state` event to track whether away
  mode is currently off / idle / manual.
- Subscribes to the `private_chat` API's `private_chat_message` event across
  **all** private chat sessions (including brand-new ones from users you've
  never talked to before).
- When a message arrives from someone else while you're away, it POSTs a
  push message to your Gotify server using the app token you configure.
- Ignores messages that are just echoes of your own outgoing messages.
- Lets you configure a **sender/chatroom ignore list** for private messages
  you never want an away notification for at all — e.g. a hub "OpChat" or
  log-style channel (some hubs literally call it `-Log-`), which shows up in
  the UI as a private chat session like any other PM. Matches against the
  sender's nick, and (for a relayed chatroom, where the shared room identity
  is reported separately from whoever actually typed the message) the
  chat/bot identity too — see below.

**Hub mentions (on by default, regardless of away mode):**

- Fetches your current nick in every open hub (`GET /hubs`, which reports
  `settings.nick` per hub — your nick can differ from hub to hub) and keeps
  it updated via the `hub_created`/`hub_updated`/`hub_removed` events.
- Subscribes to the `hubs` API's `hub_message` event across **all** hubs, and
  checks each public chat message for your nick as a whole word (so "Jani"
  matches "hey Jani!" but not "Janissary"). The Web API has no built-in
  per-message "this mentions you" flag (only an aggregate unread counter), so
  this matching happens locally in the extension.
- Ignores your own messages, even ones that happen to contain your own nick.
- Ignores mentions from users flagged as **bots** (ADC hubs only — this is
  where most hub welcome/stats/rules bots live), and ignores all mentions
  for a short **grace period** right after you (re)join a hub, so a welcome
  message that happens to greet you by name doesn't trigger a notification.
  Both of these are configurable — see below.
- Lets you configure an **exclude pattern list** (substrings, matched
  case-insensitively) for other recurring noise that isn't a bot/welcome
  message — e.g. a hub bot logging failed login attempts, where the log
  line happens to name your own nick as the (unrelated) user who failed —
  and a per-hub **rate limit** as a general safety net against any other
  repeated/spammy message you haven't explicitly excluded.
- Can be turned off entirely, or restricted to only fire while away (like
  PMs), via settings — see below.

## 1. Create a Gotify application

In your Gotify web UI, go to **Apps** → **Create Application**, give it a
name (e.g. "AirDC++"), and copy the generated **token** — you'll need it
below together with your Gotify server's URL (e.g. `https://gotify.example.com`).

## 2. Build the extension

You need Node.js (14+) and npm on the machine you build this on (this does
**not** need to be the same machine that runs AirDC++).

```bash
npm install
npm run build
```

This produces `dist/main.js`, which is the only file that actually gets run
by AirDC++ (an all-in-one bundle — AirDC++ does not install npm dependencies
for extensions itself, so everything needs to be bundled up front).

A prebuilt `dist/main.js` is already included in this package, so you can
skip this step if you don't plan on changing the code.

## 3. Install it into AirDC++ Web Client

Copy this whole folder (containing `package.json` and `dist/main.js`) into
AirDC++'s extensions directory, under its own subfolder, e.g.:

- Windows: `%APPDATA%\AirDC++\Settings\extensions\airdcpp-away-gotify-notifier\`
- Linux: `~/.airdc++/extensions/airdcpp-away-gotify-notifier/`

Restart AirDC++ (new extensions on disk are only picked up on startup) or,
if your webclient build supports it, use **Settings → Extensions → Install
from file** and point it at a `.tar.gz`/`.tgz` of this folder instead
(`npm pack` will create one for you).

## 4. Configure it

Once loaded, go to **Settings → Extensions → airdcpp-away-gotify-notifier**
and fill in:

- **Gotify server URL** — e.g. `https://gotify.example.com` (no trailing slash)
- **Gotify application token** — the token from step 1
- **Notification priority** — 0-10, higher triggers louder alerts on your phone
- **Also notify during idle away mode** — on by default; turn off if you
  only want notifications while *manually* marked away, not when AirDC++
  auto-marks you away due to inactivity
- **Ignore private messages from/via (one name per line)** — empty by
  default. Any private message is skipped entirely (no away notification,
  regardless of what it says) when the sender's nick, or the chat/bot
  identity it came via, contains one of these substrings (case-insensitive).
  Add e.g. `-Log-` here to silence a hub's OpChat/log channel.
- **Include the message text in the notification** — on by default; turn
  off if you don't want message contents leaving your machine towards the
  Gotify server (only the sender's name/hub will be sent instead). Applies
  to both PMs and hub mentions.
- **Notify when your nick is mentioned in hub chat** — on by default; turns
  the whole hub-mention feature on/off.
- **Only notify about mentions while away** — off by default, meaning
  mentions notify you regardless of away status (they're easy to miss in a
  busy hub even while active). Turn this on if you'd rather mentions follow
  the same away-only rule as PMs.
- **Ignore mentions from bots** — on by default. Skips mention notifications
  when the sender is flagged as a bot by the hub (ADC hubs only — this is
  the flag used for most welcome/rules/stats bots). Turn off if you actually
  want to be notified when a bot's message happens to contain your nick.
- **Grace period after joining a hub (seconds)** — `15` by default. Mentions
  are ignored for this many seconds after you (re)connect to a hub, to
  filter out "Welcome, <nick>!"-style greetings from bots that aren't
  flagged as bots (common on NMDC hubs, which don't have an ADC-style bot
  flag at all). Set to `0` to disable this and notify immediately on
  (re)join.
- **Ignore mentions in messages containing (one pattern per line)** — empty
  by default. Any hub chat message containing one of these substrings
  (case-insensitive) never triggers a mention notification, even if your
  nick appears in it. Useful for a specific known-noisy bot/log line, e.g.
  `[ FAILED AUTHENTICATION ]` for a hub's failed-login announcements.
- **Max mention notifications per hub within the time window below** — `0`
  (disabled/no limit) by default. When set above `0`, caps how many mention
  notifications can be sent for a single hub within the rolling time window
  below, regardless of what the messages say — a catch-all safety net for
  repeated messages you haven't explicitly excluded by pattern.
- **Mention rate limit time window (minutes)** — `60` by default. The
  rolling window the setting above counts within, e.g. `60` for "at most N
  per hour". Only used when the setting above is greater than `0`.

You can right-click the extension in the extensions list and choose **Send
test Gotify notification** to verify your settings without needing to wait
for an actual PM.

## Development

- `src/main.js` — the actual extension logic (entry point used by the dev
  server / when editing).
- `src/index.js` — production entry point that wraps `main.js` with
  `ManagedExtension` (only used in the built `dist/main.js`).
- `test/smoke.js` — a standalone Node script that exercises the core logic
  (away-state tracking, self-message filtering, idle-away toggle, hub-mention
  matching including the substring/word-boundary edge case, and both mention
  settings) against a mocked socket and a real local HTTP server standing in
  for Gotify. Run it with `node test/smoke.js` after `npm install`.

## References

- [AirDC++ Web API reference](http://apidocs.airdcpp.net)
- [airdcpp-extension-js](https://github.com/airdcpp-web/airdcpp-extension-js)
- [airdcpp-apisocket-js](https://github.com/airdcpp-web/airdcpp-apisocket-js)
- [airdcpp-create-extension starter](https://github.com/airdcpp-web/airdcpp-create-extension)
- [Gotify push message API](https://gotify.net/docs/pushmsg)
