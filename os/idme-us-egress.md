# US-Login Egress on the iMac (scoped — ID.me, VA.gov, ASU/Duo, banks)

Built 2 Dec 2026. Purpose: some logins need a US network presence — **ID.me is the
main one** (VA.gov sign-in for the Supplemental Claim filing), plus VA.gov itself,
ASU/Duo's "authorized network" rule, and **bank/financial logins, which typically
need a US login too**. This route gives the iMac a US exit for those logins ONLY.
Everything else on the iMac keeps the default Kyiv residential egress
(195.49.129.146, AS56835) — SSH, Hermes, Sam's main Chrome, Safari — and is never
rerouted or blocked.

## How it works

- The main Tailscale app instance is untouched: Tailscale ON, **no exit node**
  (standing state — do not set one there; that is what caused the 2 Dec bot walls).
- A **second, separate tailscaled** runs in **userspace-networking mode**. It has
  its own state/socket and **does not touch the system routing table**. It is
  logged in as its own tailnet device, **`imac-us-login`**, with the Mullvad exit
  node **us-nyc-wg-001 (New York)** selected — the Tailscale/Mullvad add-on Sam
  already pays for.
- That daemon exposes local proxies on the iMac only:
  - HTTP proxy `http://localhost:1056` (used by the US Chrome)
  - SOCKS5 `localhost:1055`
- A dedicated Chrome profile, **"US Login"** (its own user-data dir,
  `~/Library/Application Support/Google/Chrome-US`), is launched with
  `--proxy-server=http://localhost:1056`. Only traffic inside that Chrome window
  exits via New York. Banking sites are not excluded by anything in this setup —
  the US Chrome is a general US-login context, not a domain allowlist.

## The one step only Sam can do (one-time)

The second daemon is a new tailnet device and needs Sam's one-time approval:

1. Open **https://login.tailscale.com/a/g653e3da9f3fe1b8f** (signed in as Sam) and
   approve the device **imac-us-login**.
2. A waiting `tailscale up` process on the iMac then applies the exit-node prefs
   automatically — nothing else to do.

If that link has expired, regenerate it:
`~/tailscale-us/bin/tailscale --socket=$HOME/tailscale-us/tailscaled.sock up --exit-node=100.80.236.121 --hostname=imac-us-login --accept-dns=false --accept-routes=false`
(Exit nodes must be given by Tailscale IP before login: NYC = 100.80.236.121.)

Until this approval lands, the US proxies have no exit and US Chrome pages will
fail to load — that is expected, not a fault.

## Day-to-day use

- **Open `~/Applications/US Login.app`** (or run `~/tailscale-us/us-login-chrome.sh`).
  Do ID.me / VA.gov / ASU / bank logins in that window. Sign in fresh there —
  the pending VA filing session in Safari is separate and untouched; use Safari
  for that filing, the US Chrome for future ID.me-gated logins.
- Everything outside that window is Kyiv egress as usual. There is no switch to
  turn off afterwards; closing the window ends the US presence.
- The daemon starts at login via LaunchAgent `com.samuelcook.tailscale-us`
  (`~/Library/LaunchAgents/com.samuelcook.tailscale-us.plist`), KeepAlive on.
  After the one-time approval it reconnects by itself, including after reboots.

## Verify

- Inside the route: `curl -x http://localhost:1056 https://ipinfo.io/json`
  → expect a US IP (Mullvad, New York).
- Outside it: `curl https://ipinfo.io/json` → expect 195.49.129.146, Kyiv.
- `~/tailscale-us/bin/tailscale --socket=$HOME/tailscale-us/tailscaled.sock status`
  → shows `imac-us-login` and the exit node in use.
- Main instance unchanged: `tailscale debug prefs | grep ExitNodeID` → `""`.

## Change the US city

Pick another Mullvad US node from `tailscale exit-node list`, then:
`~/tailscale-us/bin/tailscale --socket=$HOME/tailscale-us/tailscaled.sock set --exit-node=<node Tailscale IP>`
(Ashburn VA us-qas-wg-101 = 100.65.194.122; Washington DC us-was-wg-001 = 100.115.163.94.)

## Start / stop the US daemon

- Stop: `launchctl bootout gui/$(id -u)/com.samuelcook.tailscale-us`
- Start: `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.samuelcook.tailscale-us.plist`

## Files

- Binaries (built from the official tailscale v1.104.6 source tag with a
  user-local Go toolchain — pkgs.tailscale.com ships no standalone macOS
  tailscaled, and the app variant cannot run a second instance):
  `~/tailscale-us/bin/tailscaled`, `~/tailscale-us/bin/tailscale`
- State/socket: `~/tailscale-us/state/`, `~/tailscale-us/tailscaled.sock`
- Logs: `~/tailscale-us/logs/`
- Toolchain/source (can be deleted once stable): `~/tailscale-us/sdk/`, `~/tailscale-us/src/`

## Honest caveats

- Mullvad exit IPs are **hosting-class**. The NYC node's IP (23.165.56.252,
  AS397668) was exactly what Cloudflare/PerimeterX flagged on 2 Dec when it was
  the machine-wide exit. ID.me itself has **not yet been tested** through this
  scoped route — that test is only possible after Sam's approval click. If
  ID.me rejects this IP class, first try another Mullvad city (above); if all
  Mullvad IPs fail, the fallback is the DataImpulse **residential** US endpoint
  pointed at the same localhost proxy design (no rebuild of the Chrome side).
- The VA Supplemental Claim filing session in Safari is unaffected and should
  still be finished there.
