# Web config

**English** · [Español](Web-Config-es) · [Português](Web-Config-pt)

Change NULD's settings and your games' options from a phone or a PC, with no keyboard on the pad. The PS2 serves a
small web page while you need it.

## How to open it

1. Connect the network cable. The console needs an IP address (DHCP or the fixed one in `[red]`).
2. Press **START** for the setup panel and move to the **PHONE** tab with **L1 / R1**. The tab is only there when the
   network is up.
3. Scan the QR code, or type the address shown (`http://<ip>/<code>`) in a browser on a phone or PC on the same
   network.

The page works while the PHONE tab is open. Closing the tab or the panel, or starting a game, turns the server off.

## What you can change

- **Settings**: every key of [`config.ini`](Configuration), grouped like the panel's tabs:
  - switches for yes / no;
  - lists for one-of values;
  - chips for game sources and for the in-game menu's buttons;
  - a slider for the volume;
  - text fields for addresses and servers.

  The Jellyfin password is never sent to the browser: leave it empty to keep it, type a new one to change it.
- **Games**: search by title or serial, filter by all, favourites, PS2, PS1 or apps, and tap the star to mark a
  favourite. Tap a PS2 game to set its video mode, memory card, compatibility mode and Neutrino modes: the same as
  its △ panel on the TV.

Every change shows on the TV at once and is saved to the USB within a second: `config.ini` for settings,
`juegos.ini` for games. Settings read only at boot, such as the game sources and the network, say so on the page.
They take effect the next time NULD starts.

## Safety

- The address carries a code of 4 letters, new every time the tab opens. Any other address on the console answers
  "not found", so other devices on your network cannot change anything without the code on your TV.
- It only works on your local network, and only while the tab is open.
- Addresses are checked before they are saved (`dhcp` or a valid IP), so a typo cannot leave the console off the
  network.

## Troubleshooting

- **No PHONE tab**: the console has no network. Check the cable, and SELECT's status screen for the IP.
- **"No answer from the console" on the page**: the PHONE tab was closed. Open it again: the code changes, so scan
  the new QR.
- **The page does not load**: the phone must be on the same network as the PS2 (not on mobile data, not on a guest
  Wi-Fi).
