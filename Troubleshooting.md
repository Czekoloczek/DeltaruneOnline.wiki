Every PC writes a log to `drnet.log` in its save folder (`%LOCALAPPDATA%\DELTARUNE` on Windows). Look there first, and attach it when you report a problem.

## Messages

**"could not connect (client): …: nobody answered in N s"**
The host did not answer. Check that the host has started the game and picked Chapter 5, that `host=` is the right address, that both use the same `port`, and that the host's firewall allows UDP 7845 (see [Playing with a friend](Playing-with-a-friend#playing-over-the-internet)).

**"could not connect (…): bad host address …" or "bad settings"**
A typo in `dronline.ini`: check `host`, `players` and `player` ([Settings](Settings)). The host must be `player=1`.

**"other player runs a different DeltaruneOnline version"**
The two PCs use different builds of the online version. Build both from the same version of this project.

**"connection lost at frame N"**
No input arrived from another player for several seconds: their game closed, their network dropped or the VPN went down. The game closes; start the session again from the same save.

**"DESYNC at frame N" in the status line**
The games are no longer identical, so what you see may differ from what your partner sees. Usually the games did not start from the same files. Check:
- the SHA-256 of `chapter5_windows/data.win` is the same on every PC ([Building](Building-the-online-version#steps), step 6); if not, everybody must build from the same game, mod and UndertaleModTool versions;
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
