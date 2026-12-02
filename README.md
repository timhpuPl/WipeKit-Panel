<div align="center">

<img src="https://wipekit.net/wipekit.svg" width="72" height="72" alt="Wipekit logo" />

# Wipekit

**A self-hosted web panel for Rust dedicated servers.**

[![Version](https://img.shields.io/badge/version-v0.1.1-c45b20?style=flat-square)](https://github.com/timhpuPl/WipeKit-Panel/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-3a3530?style=flat-square)](https://wipekit.net/docs/installation)
[![Status](https://img.shields.io/badge/status-Early%20Access-d4a017?style=flat-square)](https://wipekit.net/docs/changelog)
[![License](https://img.shields.io/badge/license-free%2C%20proprietary-5a5550?style=flat-square)](LICENSE)

[Website](https://wipekit.net) · [Documentation](https://wipekit.net/docs) · [Download](https://github.com/timhpuPl/WipeKit-Panel/releases/latest) · [Support](https://wipekit.net/support)

<br />

<img src="https://wipekit.net/screens/dashboard.webp" alt="Wipekit dashboard with CPU, memory, the live console and the player list" width="100%" />

</div>
<div align="center">
<h1>Status: In development 🟡</h1>
<p>Pre beta - in testing phase. (^_^)</p>
</div>
<br />

Wipekit runs on the same machine as your Rust server, and you manage the server from your browser. It is free and sends no analytics or telemetry.

## What it does

- The console shows server output as it happens, and while you type it suggests matching commands and the arguments they take.
- For every player who joins you see playtime, Steam bans, previous names and admin notes. Suspects can go on a watch list.
- The scheduler runs wipes, restarts, broadcasts and commands, including every other week or on the first Thursday of the month.
- A wipe can be a map wipe or a full wipe with a new seed, or a switch to a custom map.
- Rust updates before every start, and the panel waits for Oxide or Carbon to catch up so plugins keep working.
- You can install Oxide or Carbon from the panel and edit plugin configs there.
- Server files can be edited, uploaded and downloaded without SSH or FTP.
- Admins are added by SteamID, and you choose which pages and actions each of them gets.
- Discord notifications and a status bot are built in.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="https://wipekit.net/screens/console.webp" alt="Console page with live output and command suggestions" /></td>
    <td width="50%"><img src="https://wipekit.net/screens/players.webp" alt="Players page with playtime, bans and admin notes" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Console</sub></td>
    <td align="center"><sub>Players</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://wipekit.net/screens/scheduler.webp" alt="Scheduler page with wipe and restart jobs" /></td>
    <td width="50%"><img src="https://wipekit.net/screens/addons.webp" alt="Addons page with Oxide and Carbon" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Scheduler</sub></td>
    <td align="center"><sub>Oxide and Carbon</sub></td>
  </tr>
</table>

## Install

You need 64-bit Ubuntu 20.04+ or Debian 11+, or 64-bit Windows. Wipekit is a single program, so there is no Node.js or other runtime to install.

### Linux

```bash
sudo apt install -y unzip
wget https://github.com/timhpuPl/WipeKit-Panel/releases/download/v0.1.1/wipekit-v0.1.1-linux.zip
unzip wipekit-v0.1.1-linux.zip && cd wipekit-v0.1.1
./install.sh
sudo systemctl start wipekit
```

The installer adds the packages the Rust server needs and registers Wipekit as a service that starts with the machine. Then open `http://YOUR_SERVER_IP:3000` and the setup wizard takes over.

To reach the panel from outside your network, open port 3000. Players need the game port too, 28015 by default.

### Windows

Download `wipekit-v0.1.1-windows.zip` from [Releases](https://github.com/timhpuPl/WipeKit-Panel/releases/latest), unzip it and double-click `Wipekit.exe`. A console window opens and shows the address to open in your browser.

The Windows version is for trying Wipekit out or for a server on your own PC. You start it by hand each time, and closing the console window also stops the Rust server, so press Stop in the panel first and wait for it to finish.

The full guide is in the [installation docs](https://wipekit.net/docs/installation).

## Running it on Linux

```bash
sudo systemctl start wipekit      # start
sudo systemctl stop wipekit       # stop
sudo systemctl restart wipekit    # restart
sudo systemctl status wipekit     # is it running?
journalctl -u wipekit -f          # live logs
```

To update, unpack the new version and copy your `config` and `data` folders into it. [Upgrading](https://wipekit.net/docs/upgrading) has the details.

## Keeping the panel safe

The panel serves plain HTTP. If it is reachable from the internet, put it behind a reverse proxy with a certificate. With Caddy:

```
panel.yourdomain.com {
    reverse_proxy 127.0.0.1:3000
}
```

Then set `panel.host` in the config to `127.0.0.1`, so port 3000 is not reachable directly. On a home network, a firewall rule that allows port 3000 only from your own address is enough.

## Changelog

Release notes are on [wipekit.net](https://wipekit.net/docs/changelog) and on the [Releases](https://github.com/timhpuPl/WipeKit-Panel/releases) page.

## License

Wipekit is free, but it is not open source. The full terms are in [LICENSE](LICENSE), and every download comes with a copy as `LICENSE.txt`.

You may:
- run it on machines you own or control, for any number of Rust servers you run, commercial ones included
- let your admins, moderators and players use the panel through the browser
- keep backup copies and edit its configuration files

You may not:
- share, sell or publish Wipekit, changed or not
- offer it to other people as a hosted service without a written agreement, for example in a game server hosting plan, preinstalled on rented servers or as a one-click install
- reverse engineer it, or get around the licence checks
- remove its name or present it as your own work
- use the Wipekit name to advertise a product or service, apart from saying your server runs on Wipekit

Each version comes with its own licence, and a later version can have different terms. The same summary is on the [License page](https://wipekit.net/docs/license).

All rights reserved © 2026 timhpu. Wipekit is not affiliated with Facepunch Studios or Valve.
