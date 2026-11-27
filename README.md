# NEXUS//BRAWL

Cyberpunk platform fighter for 1 to 4 players. 10 fighters, 4 maps, procedural synthwave music, a tutorial, local play and online lobbies. Single static page, no build step.

## Play
- Local brawl and the tutorial work on any static host (GitHub Pages).
- Online lobbies use Firebase Realtime Database (Anonymous sign-in) for lobbies and setup, then a direct WebRTC connection for the match itself. The player who creates a lobby runs the match.

## Controls
- P1: A/D move, W jump (W + attack = launcher), S drop through / fast-fall, F attack, G special, H shield.
- P2: arrow keys, K attack, L special, ; shield.
- Online: WASD or arrows, F or K attack, G or L special, H or ; shield.
- Gamepads 1 to 4 map to P1 to P4. Esc pauses (Q then quits to the menu). Online guests press Esc, then Q to leave.
- Sudden death starts after 2.5 minutes: everyone slowly takes damage.

## Maps
- **Rooftop**: wide stage, three floating platforms.
- **Reactor Core**: narrow stage with two moving platforms.
- **Metro Line 9**: conveyor belts push you along the stage and platforms.
- **Data Void**: small island; the side platforms flicker out and back.

## Settings
Effects and music volume, screen shake, graphics (Auto drops glow effects if the game runs slowly), CPU difficulty and P1/P2 key rebinding. Saved in the browser. Music is generated in the browser, so there are no audio files or licences to worry about.

## Firebase setup
1. Firebase console: create a Realtime Database (locked mode).
2. Authentication: Get started, then enable **Anonymous**.
3. Authentication, Settings, Authorized domains: add `<username>.github.io`.
4. Realtime Database, Rules: paste and publish:

```json
{
  "rules": {
    "hosts": {
      "$room": {
        ".validate": "$room.matches(/^nb-[a-z0-9]{4}$/) && newData.isString()",
        ".write": "auth != null && (!data.exists() ? newData.val().beginsWith(auth.uid) : data.val().beginsWith(auth.uid))"
      }
    },
    "rooms": {
      "$room": {
        ".validate": "$room.matches(/^(nb-[a-z0-9]{4}|_lobby)$/)",
        ".read": "auth != null",
        "$key": {
          ".write": "auth != null && $key.beginsWith(auth.uid)",
          "nk":   { ".validate": "newData.isString() && newData.val().length <= 12" },
          "ch":   { ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() < 10" },
          "i":    { ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() < 256" },
          "n":    { ".validate": "newData.isNumber()" },
          "lob":  { ".validate": "newData.hasChildren(['r', 'nm', 'n', 's'])" },
          "host": { ".validate": "root.child('hosts/' + $room).val() === $key" },
          "g":    { ".validate": "root.child('hosts/' + $room).val() === $key" },
          "sl":   { ".validate": "root.child('hosts/' + $room).val() === $key" },
          "cp":   { ".validate": "root.child('hosts/' + $room).val() === $key && newData.isNumber() && newData.val() >= 0 && newData.val() < 4" },
          "mp":   { ".validate": "root.child('hosts/' + $room).val() === $key && newData.isNumber() && newData.val() >= 0 && newData.val() < 4" },
          "st":   { ".validate": "root.child('hosts/' + $room).val() === $key" },
          "$other": { ".validate": false }
        }
      }
    },
    "rtc": {
      "$room": {
        ".validate": "$room.matches(/^nb-[a-z0-9]{4}$/)",
        "$host": {
          ".read": "auth != null && $host.beginsWith(auth.uid)",
          "$client": {
            ".read": "auth != null && ($host.beginsWith(auth.uid) || $client.beginsWith(auth.uid))",
            ".write": "auth != null && ($host.beginsWith(auth.uid) || $client.beginsWith(auth.uid))"
          }
        }
      }
    }
  }
}
```

Each player can only write their own entry. Only the lobby host can set host-only fields, and unknown fields are rejected.

## Online networking
The top right of a match shows **NET: DIRECT** (green, peer to peer) or **NET: RELAY** (orange, through Firebase, slower). Relay means the direct connection failed (strict NAT or firewall). On a direct connection it also shows the ping in milliseconds.

**Input delay:** guests' movement and jumps are predicted locally, so your own fighter responds instantly and is corrected by the host a moment later. Attacks show a swing immediately, but hits, damage and knockback are confirmed by the host, so they arrive after one round trip. Prediction only runs on DIRECT connections; it can be switched off in Settings, Gameplay. For the best experience, let the player with the fastest, most stable connection (ideally wired) host.

**Smoothness measures:** the host sends about 60 updates a second to each guest (roughly 20 KB/s per guest) and guests send controls every frame. Late controls are caught up instead of queueing, out-of-order updates are ignored, a slow connection drops updates instead of building up delay, and guests get a slightly longer parry and dodge window to offset their ping. The ping in the top right turns yellow above 80ms and red above 150ms.

## If you see NET: RELAY
Relay means the direct connection failed. The lobby room and the top right of the match show a diagnostic line, for example `link answered | ice failed | candidates host 2 srflx 1 relay 0`.
- `error PERMISSION_DENIED`: the `rtc` section of the database rules is missing or not published.
- `ice failed` with `srflx 0`: the network blocks the STUN lookup (UDP). Try another network.
- `ice failed` with `srflx` above 0: both players are behind strict NATs (very common on mobile data and some ISPs). A TURN relay fixes this:
  1. Sign up (free, 20 GB/month of relay traffic) at https://metered.ca/tools/openrelay/ and create an app.
  2. In the dashboard find the TURN credentials URL (it looks like `https://<yourapp>.metered.live/api/v1/turn/credentials?apiKey=...`).
  3. In `index.html`, paste it between the quotes in `const TURN_URL='';`, save and re-upload.
  The page fetches the credentials when it loads, and direct connections are still tried first. The key is visible to anyone who views the page; the free quota limits the damage.
Even on RELAY, your own fighter's movement is predicted, so it feels much better than before, but a direct or TURN connection is best.

## Securing the API key
The Firebase web API key is not a secret (every Firebase site ships it), so GitHub may show a warning. Restrict it:
1. Google Cloud Console, project `nexus-brawl-9e78b`, APIs and Services, Credentials.
2. Open the key named "Browser key".
3. Application restrictions: HTTP referrers. Add `https://<username>.github.io/*` (and `http://localhost:*/*` for testing).
4. API restrictions: Restrict key, allow **Identity Toolkit API** and **Token Service API**.
5. Save and wait a few minutes. If sign-in fails afterwards, re-check the allowed APIs.

Also: stay on the Spark plan, set a budget alert, and keep the rules above published. Optional extra protection: Firebase App Check.

## Deploy
Repo Settings, Pages, Deploy from a branch, `main` and `/ (root)`. Put `index.html` in the repo root.

## Launch checklist
1. Authentication started, Anonymous enabled.
2. Rules above published.
3. Authorized domain added.
4. API key restricted to your Pages URL.
5. Test with two browser tabs, then with a friend. Confirm the match screen says NET: DIRECT.

## Troubleshooting
- `auth/configuration-not-found`: Authentication was never started. Authentication, **Get started**, enable **Anonymous**.
- `auth/operation-not-allowed`: Anonymous provider is off.
- Unauthorized domain or blocked request: add your `github.io` domain to Authorized domains and check the key's referrer list.
- `permission denied` in the browser console: rules missing or not published.
- Always on `NET: RELAY`: `rtc` rules missing, or a firewall blocks WebRTC. Try another network or browser.
- "No host found": wrong code, or the host left.
- Input delay: check the top right of the match. RELAY, or a ping above about 150ms, is the cause. Try another network, have a closer or wired player host, and keep Online Prediction on.
- Choppy video-game feel on a weak PC: Settings, Graphics, LOW.

## Notes
- Built for desktop browsers with a keyboard or gamepad. No touch controls.
- The host's browser runs the match, so a modified host could cheat, and a slow host lags everyone. Fine for friends.
- The page loads the Firebase SDK (pinned version) from Google's CDN and fonts from Google Fonts. Everything else is in `index.html`.
