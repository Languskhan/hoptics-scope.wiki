# Hoptics Scope guide

Hoptics Scope is a command deck for your openHop MeshCore repeater, made by Bluffs. It runs in your browser from your repeater, so there is nothing to install on your phone or PC.

## Contents
- [Requirements](#requirements)
- [Install](#install)
- [Command Deck](#command-deck)
- [Scope & Nodes: the Doppler map](#scope--nodes-the-doppler-map)
- [Live Traffic](#live-traffic)
- [Chat and Message Detective](#chat-and-message-detective)
- [Alerts desk](#alerts-desk)
- [Settings](#settings)
- [Security](#security)
- [Troubleshooting](#troubleshooting)

## Requirements
- An openHop Repeater with the Plugins page (**System > Plugins**).
- Your repeater's location set in openHop (needed for the map, distances and alerts).
- A companion set up in openHop (needed for Chat and Message Detective).
- Internet on the Pi (for weather and earthquake alerts), and in your browser only if you turn on the street map.

## Install
1. Download the latest `.whl` file from [Releases](https://github.com/Languskhan/hoptics-scope/releases).
2. Open your openHop dashboard and sign in.
3. Go to **System > Plugins > Install wheel** and pick the file. Your repeater keeps running while it installs.
4. Press **Enable**, then **Start** (this starts the alerts service).
5. Open `http://YOUR-REPEATER:8000/plugins/hoptics.scope/`.

To update, install the newer `.whl` the same way, then press Ctrl + Shift + R on the Scope page.

If the upload page says "Network error", wait a minute and refresh. On a Pi Zero the install often finishes after the page gives up waiting.

## Command Deck
Your repeater at a glance: name, mode, uptime, packets heard and forwarded, neighbours, and how many you hear directly.

- **Tap a tile** to open a larger chart with 1h, 6h, 24h and 7d ranges, plus average, peak and low. (The Neighbours tile opens the map instead.)
- **RF line:** shows whether the noise floor is Normal, Raised or Noisy. It compares against your radio's own usual quiet level this week, so boards with a receive amplifier (Station G2/G3) are judged fairly. Tap **Why it matters** for the full chart.
- **Packet mix:** tap a bar to jump to Live Traffic filtered to that packet type.
- **Why packets were dropped:** tap a reason for a plain explanation. Most drops are healthy (duplicates already sent).
- **Pi health:** CPU, memory and temperature. Tap for the System page.

## Scope & Nodes: the Doppler map
- **Zoom:** scroll wheel, pinch, or the + and - buttons. **FIT** zooms to your neighbours within about 250 miles.
- **Move:** drag the map.
- **Colours:** green = strong signal (0 dB SNR or better), amber = fair, red = weak, grey = no signal reading for that node. Only neighbours that share a location appear on the map; the table below lists all of them. Diamonds are repeaters; a halo means you hear that node directly.
- **Live packets:** each packet travels its real path as a LoRa chirp. Its shape comes from your radio settings (spreading factor, bandwidth, coding rate) and its speed from its real airtime. Each relay ripples as it passes the packet on. Adverts send out amber rings.
- **Dotted trails** are likely routes: the packet's short hop code matched more than one repeater, so Scope picked the closest.
- **Faded packets** were ignored by your repeater (duplicates or dropped).
- **Tap a node** for link quality, distance and bearing, first and last heard, and a button to show its packets. A **Message** button also appears when Chat is connected and that node is one of your contacts.
- The table under the map sorts by any column; tap a row for the same details.

## Live Traffic
- Filter by type (adverts, group text, direct, acks, path, trace, requests) and outcome (forwarded, dropped, duplicates).
- Search by packet hash, source or destination.
- **Pause** freezes the list while you read.
- **Tap any packet** for its story in plain words, its path, every field and the raw bytes (with a copy button).

## Chat and Message Detective
1. Open **Chat**, pick your companion and press **Connect**.
2. openHop lets one app hold the companion link at a time. While Scope has it, the MeshCore app is signed out of that companion. Press **Release link** when you are done.
3. On connect, Scope pulls in messages waiting on your companion, so you see recent history.

Every message you send has a status badge. Tap it to open **Message Detective**:
- **Queued:** the companion accepted it.
- **On the air:** your repeater transmitted it (with its airtime).
- **Heard N repeats:** other repeaters passed it on, with the signal of each echo.
- **Delivered:** the other radio confirmed it (direct messages only).
- **No receipt:** Scope explains the likely reason. Use **Retry**, or **Retry as flood** to find a fresh route.

Channel messages never get receipts in MeshCore, so for those the repeat count is the proof it is spreading.

## Alerts desk
1. Open **Alerts**, press **Use repeater location**, adjust the quake radius, minimum magnitude and channel (default `#alert`), then **Save**.
2. The service checks the National Weather Service for your exact spot and USGS for earthquakes in your radius (last 6 hours) every 5 minutes. If a check fails (for example no internet), it waits longer before trying again and shows the error on the Alerts page.
3. A new alert pops up on any Scope page that is open, ready to send for 45 seconds. After that it is marked as seen, and it stays listed on the Alerts page while it is active.
4. **Nothing is sent automatically.** Press **Send to #alert** to post it on the mesh, **Details** to read the full alert first, or **Dismiss**.
5. Sending goes straight through openHop, so you don't need Chat connected and your phone app keeps its link. (Built in v0.3.1; not yet confirmed with a real send on a live repeater, so please report how it goes.)

Power-outage alerts are not included, because the utilities don't offer a simple public feed.

## Settings
- **Distance units:** miles or kilometres.
- **Animations:** on, or reduced (no sweep or moving packets).
- **Street map:** off by default. When on, map pictures load from OpenStreetMap. When off, Scope loads nothing from the internet.

## Security
- Scope uses your openHop dashboard login. The page itself loads for anyone who can reach your repeater, but it shows no data and can do nothing without that login.
- The alerts service opens no network port. It writes results where only signed-in openHop users can read them.
- Mesh names and messages are always shown as plain text, never run as code.
- The only companion commands Scope will send are for chat, contacts, channels, device time and stats, adverts, traces and resetting a route. It cannot export keys, reboot, or change radio settings through the companion.
- Recommended: set your companion's `bind_address` to `127.0.0.1` in openHop so devices on your Wi-Fi can't reach its unauthenticated port. Scope keeps working.

## Troubleshooting
| Problem | Fix |
| --- | --- |
| "Sign in to openHop first" | Your dashboard login expired. Sign in on the dashboard, then reload Scope. |
| Alerts page says the service isn't reporting | On the Plugins page make sure Hoptics Scope shows **Running**. If it shows Failed, open **Logs**. |
| Chat says "Link taken by another app" | The MeshCore app or another console took the link. Press **Take it back**. |
| Map is a grid, not streets | Turn on **Street map** in Settings. |
| No packets moving on the map | Your mesh may be quiet; they come in bursts. Packets with no known locations ripple at your repeater. |

Questions or bugs: the Hoptics Discord, or open an issue on this repo.