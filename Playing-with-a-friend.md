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

Everybody starts the game and picks **Chapter 5**, in any order. Until everyone is connected, the game is paused on a black screen that says **"Waiting for the Other Player"** (with three players, "…Players"). Under it you see:

- your role: on the host "You are the host (player 1), waiting on UDP port 7845.", on a joining PC your player number and the host address and port you are calling;
- how long you have waited and how long is left: each game gives up after 2 minutes;
- on a host with three players, how many are in, for example "2 of 3 players are here";
- on the host, in yellow, why it turned a player away ("Turned away: …"), for example because their `data.win` differs. The host keeps waiting, so that player can fix it and start again ([Troubleshooting](Troubleshooting#turned-away-by-the-host)).

Hold Esc for a second to quit while waiting. With three players, a player who quits here can simply start the game again: the host stops counting them and counts them again when they are back.

When everyone is there, all games go on from the same frame. The status line at the top then shows your role, the ping and the input delay, for example `ONLINE host | host, player 1 of 2, ping 81 ms, delay 1 (auto)`.

Each player uses their usual controls (arrows, Z, X, C or a gamepad); the game maps them to their own player. In battle your own SOUL is drawn in full colour and the other players' SOULs faint, so you can tell them apart ([`other_souls`](Settings)).

## The intro video

When you enter the Dark World in a new Chapter 5 game, the game plays an intro video of about 30 seconds. It ends for everybody in the same frame, also when one PC can't play it, so you can start an online session before the video. A PC that can't play it, such as one under Proton, shows a black screen with the note "This PC can't play the video. The game goes on when it is over." and then goes on together with the others. You don't have to press anything. The game's own question whether to skip the intro is not asked online.

This needs a build from 2026-12-22 or later. With an older one, start from a save made **after** the video.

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
