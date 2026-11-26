Every PC writes a log to `drnet.log` in its save folder (`%LOCALAPPDATA%\DELTARUNE` on Windows). Look there first, and attach it when you report a problem.

## Messages

**"could not connect (client): …: nobody answered in N s"**
The host did not answer. Check that the host has started the game and picked Chapter 5, that `host=` is the right address, that both use the same `port`, and that the host's firewall allows UDP 7845 (see [Playing with a friend](Playing-with-a-friend#playing-over-the-internet)). It can also mean that one PC still has a `drnet.dll` from before protocol 4 (see below).

**"could not connect (…): bad host address …" or "bad settings"**
A typo in `dronline.ini`: check `host`, `players` and `player` ([Settings](Settings)). The host must be `player=1`.

**"could not connect (client): different data.win than the host (mine …, host …)"**
Your `chapter5_windows/data.win` is not the same file as the host's. `drnet.dll` compares the SHA-256 of both files when you connect (the message shows the first 12 characters of each) and closes your game; the host keeps waiting, so you can fix the file and start again. Everybody must build from the same game, mod and UndertaleModTool versions ([Building](Building-the-online-version#steps), step 6). If the host gives up waiting after refusing you, its message reads "player N has a different data.win (theirs …, mine …)".

**"different player count than the host (host has N, mine M)"**
`players=` in your `dronline.ini` differs from the host's. Use the same value on every PC ([Settings](Settings)).

**"different DeltaruneOnline version than the host (protocol …)" or "other player runs a different DeltaruneOnline version"**
The PCs use different builds of the online version. Build all of them from the same version of this project. Protocol 4 added the `data.win` check, so every player must update `drnet.dll` at the same time: a player who still has an older `drnet.dll` may not get this message and only sees "nobody answered" after 2 minutes.

**"cannot read data.win to verify build"**
`drnet.dll` reads `data.win` before it connects: the file given with `-game` when the game was started that way, otherwise `data.win` next to `drnet.dll`. Check that `chapter5_windows` holds both `data.win` and `drnet.dll`.

**"connection lost at frame N"**
No input arrived from another player for several seconds: their game closed, their network dropped or the VPN went down. The game closes; start the session again from the same save.

**"DESYNC at frame N" in the status line**
The games are no longer identical, so what you see may differ from what your partner sees. Usually the games did not start from the same files. Check:
- the SHA-256 of `chapter5_windows/data.win` is the same on every PC ([Building](Building-the-online-version#steps), step 6); since protocol 4 the game refuses to connect otherwise, so this matters mostly for older builds;
- everybody started from the host's save folder, including `keyconfig_mod.ini` and `true_config.ini`;
- `seed` and `players` are the same everywhere.

If all of that matches, please report it with both `drnet.log` files: that is a bug we want to fix.

## Waiting a long time at "Waiting for other players..."

The game waits up to 2 minutes for everyone. If one player starts much later, start again together. All players must pick Chapter 5.

## Linux / Proton: the window opens off screen

With two monitors, the game positions its window from the X11 monitor layout, which can differ from what your Wayland compositor shows. Move the window with your compositor's shortcuts or play on one monitor.

## Reporting a problem

Open an issue with the [bug report form](https://github.com/Czekoloczek/DeltaruneOnline/issues/new?template=bug_report.yml). It asks for:
- what happened and when (the frame number from the message, if there is one),
- whether the SHA-256 of `data.win` matches on every PC,
- your operating system (Windows, or Linux with which Proton version),
- the game version, the Local Multiplayer version and the DeltaruneOnline commit you built from,
- `drnet.log` from **every** PC.

`drnet.log` contains the address you connected to: if it is a public IP, replace it with `x.x.x.x` before you attach the file. Never attach `data.win` or other game or mod files.

Security problems (for example something a stranger could do to your PC through the game's network port) go privately to the [Security tab](https://github.com/Czekoloczek/DeltaruneOnline/security), not into a public issue.
