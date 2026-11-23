One player **hosts** (player 1), the others **join** (player 2 and, with three players, player 3). Everybody needs the [online version built](Building-the-online-version) with an identical `data.win`.

## 1. Start from the same files

All games must start from exactly the same state. Until this is automated ([#15](https://github.com/Czekoloczek/DeltaruneOnline/issues/15)), the host copies their save folder to the others by hand:

- Save folder on Windows: `%LOCALAPPDATA%\DELTARUNE` (press Win + R, paste it, Enter).
- On Linux with Proton: `<prefix>/drive_c/users/steamuser/AppData/Local/DELTARUNE`.

Copy everything in it **except** `dronline.ini` and `drnet.log`, which belong to each player. That includes the save files, `keyconfig_mod.ini` (the Local Multiplayer settings, which change gameplay) and `true_config.ini` (the language). Joining players: back up your own folder first.

## 2. Write `dronline.ini`

Create `dronline.ini` in your save folder. See [Settings](Settings) for every option.

Host:
```ini
[online]
mode=host
players=2
port=7845
```

Player 2:
```ini
[online]
mode=client
player=2
players=2
host=192.168.1.10
port=7845
```

`host=` is the host's address: their LAN address at home, or their tunnel address over WireGuard (see below). With three players, set `players=3` everywhere and `player=3` for the third player.

## 3. Start

Everybody starts the game and picks **Chapter 5**. The game shows "Waiting for other players..." until everyone is there (up to 2 minutes), then all games start on the same frame. The status line at the top shows your role, the ping and the input delay, for example `host, player 1 of 2, ping 81 ms, delay 1 (auto)`.

Each player uses their usual controls (arrows, Z, X, C or a gamepad); the game maps them to their own player.

## Playing over the internet

Only the host needs to be reachable on **UDP port 7845**. The simplest way is a virtual LAN:

- **WireGuard:** only the PC running the WireGuard server needs a forwarded port on its router (WireGuard's own UDP port, 51820 by default). In `dronline.ini` use the host's **WireGuard address** (for example `10.8.0.1`), not their public IP. Any PC can host the game; it does not have to be the WireGuard server.
- **Tailscale, ZeroTier or Radmin VPN** work the same way: use the host's address in that network.
- Without a VPN, the host forwards **UDP 7845** on their router to their PC.

**Windows Firewall** often treats a VPN network as *Public* and blocks incoming traffic. The host needs an inbound rule for UDP 7845 (or for `DELTARUNE.exe`), for example in PowerShell as administrator:
```powershell
New-NetFirewallRule -DisplayName "DeltaruneOnline" -Direction Inbound -Protocol UDP -LocalPort 7845 -Action Allow
```

## Saving

Every game runs the same session, so every game saves the same progress into its own save folder. To continue later, start again from the host's save (step 1).

If something goes wrong, see [Troubleshooting](Troubleshooting).
