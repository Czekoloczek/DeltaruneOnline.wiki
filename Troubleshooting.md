Every PC writes a log to `drnet.log` in its save folder (`%LOCALAPPDATA%\DELTARUNE` on Windows). Look there first, and attach it when you report a problem.

## Messages

**"could not connect (client): …: nobody answered in N s"**
The host did not answer for 2 minutes (the waiting screen counts them down). Check that the host has started the game and picked Chapter 5, that `host=` is the right address, that both use the same `port`, and that the host's firewall allows UDP 7845 (see [Playing with a friend](Playing-with-a-friend#playing-over-the-internet)). It can also mean that one PC still has a `drnet.dll` from before protocol 4 (see below). On the host, "could not connect (host): …: nobody answered" means that nobody reached it in those 2 minutes. If it refused a player in that time, its message gives that reason instead, followed by "(timed out after 120 s)"; see [Turned away by the host](#turned-away-by-the-host).

**"could not connect (…): bad host address …" or "bad settings"**
A typo in `dronline.ini`: check `host`, `players` and `player` ([Settings](Settings)). The host must be `player=1`.

**"could not connect (client): different data.win than the host (mine …, host …)"**
Your `chapter5_windows/data.win` is not the same file as the host's. `drnet.dll` compares the SHA-256 of both files when you connect (the message shows the first 12 characters of each) and closes your game; the host keeps waiting, so you can fix the file and start again. Everybody must build from the same game, mod and UndertaleModTool versions ([Building](Building-the-online-version#steps), step 6). If the host gives up waiting after refusing you, its message reads "player N has a different data.win (theirs …, mine …) (timed out after 120 s)".

**"different player count than the host (host has N, mine M)"**
`players=` in your `dronline.ini` differs from the host's. Use the same value on every PC ([Settings](Settings)).

**"different DeltaruneOnline version than the host (protocol …)" or "other player runs a different DeltaruneOnline version"**
The PCs use different builds of the online version. Build all of them from the same version of this project, and update them at the same time ([Building](Building-the-online-version#updating-to-a-newer-version)). `drnet.dll` is at protocol 5 now: protocol 4 added the `data.win` check, and protocol 5 sends the host's session settings (such as `immortal`) to everyone. Protocol 4 and 5 refuse each other with this message. A player whose `drnet.dll` is older than protocol 4 may not get it and only sees "nobody answered" after 2 minutes.

**"cannot read data.win to verify build"**
`drnet.dll` reads `data.win` before it connects: the file given with `-game` when the game was started that way, otherwise `data.win` next to `drnet.dll`. Check that `chapter5_windows` holds both `data.win` and `drnet.dll`.

**"connection lost at frame N"**
No input arrived from another player for 10 seconds: their game crashed, their network dropped or the VPN went down. The game closes; start the session again from the same save. With three players this also used to happen right after the last player joined, when someone had closed their game on the waiting screen earlier; builds from 2026-11-28 on no longer count a player who left.

**"the other player left the game" or "player N left the game"**
Another player closed their game, and yours closes too. Start the session again together.

**"your saves differ from the host's"**
The game compares the saves before it starts. Delete `dr.ini` and all `filech` files in the folder `dronline_session` inside your save folder and put the host's in ([Playing with a friend](Playing-with-a-friend#1-start-from-the-same-saves)). Your own saves are not touched. The folder holds your co-op progress, so keep a copy first if yours is the newer one. If the host has `saves=session`, their files are in the host's folder `dronline_session` (the message says so). If it does not help, check that `seed=` is the same.

**"the host plays in English / Japanese"**
The texts are loaded before the connection exists, so the game sets the host's language for the session and closes. Start it again.

**"seed= in dronline.ini differs from the host's"**
Set the same number on every PC, or remove the line everywhere.

**"the other player left the game before it began"**
The other player closed the game, or their game closed itself at the start. In that case a message on their screen says why.

**"your key settings differ from the host's" in the status line**
Only a warning. Copy the host's `keyconfig_0.ini` to `keyconfig_2.ini` into `dronline_session` to be safe.

**"a save could not be copied to …", "the mark of the first copy can't be deleted" or "the folder for the session's saves can't be written"**
Before the first session a joining player's game copies the saves into `dronline_session`, and here it could not. The game starts offline, on your own saves, which the copy never changes. Check that the disk is not full and that the files named in the message are not write-protected or open in another program, then start again: the copy goes on where it stopped. Files in that folder whose names start with `dronline_` are the mod's own.

**"your saves change while they are copied for the session"**
Another copy of the game is running and saving. Close it and start again.

**"IMMORTAL SOUL" in the status line**
The host has `immortal=1` in `dronline.ini`, a test setting: nobody takes damage and there is no game over. To play normally, the host removes it ([Settings](Settings)). "immortal SOUL not in this build" means the setting is on but the patcher could not add it to your `data.win`; its output says why after "immortal SOUL hooks".

**"DESYNC at frame N" in the status line**
The games are no longer identical, so what you see may differ from what your partner sees. Usually the games did not start from the same files. Check:
- the SHA-256 of `chapter5_windows/data.win` is the same on every PC ([Building](Building-the-online-version#steps), step 6); since protocol 4 the game refuses to connect otherwise, so this matters mostly for older builds;
- everybody has a build from 2026-12-26 or later: since then the game itself compares the saves and the language before it starts, and takes the Local Multiplayer options from the host;
- the controls are the same on every PC (the status line warns when they are not);
- `seed` and `players` are the same everywhere.

If all of that matches, please report it with both `drnet.log` files: that is a bug we want to fix.

## Turned away by the host

When the host refuses a player, it keeps waiting, and its waiting screen says why in yellow ("Turned away: …"). The refused player's game closes with its own message (above), so they can fix the problem and start again while the host waits.

- **"player N has a different data.win (theirs …, mine …)"**: the `data.win` files differ; that player sees "different data.win than the host".
- **"player N has players=X, host has players=Y"**: `players=` differs; that player sees "different player count than the host".
- **"player N runs a different DeltaruneOnline version (protocol X, mine Y)"** or "other player runs a different DeltaruneOnline version": the builds differ; that player sees "different DeltaruneOnline version than the host".
- **"two players use player=N in dronline.ini"**: two joining players have the same `player=` number. The first one keeps the place and the other one goes on calling. That player closes the game, sets a number of their own ([Settings](Settings)) and starts again.

## Stuck on the waiting screen

Until everybody is connected, the game is paused on "Waiting for the Other Player" ([Playing with a friend](Playing-with-a-friend#3-start)). It gives up after 2 minutes and shows how long is left; hold Esc for a second to quit. If nobody arrives:

- every player must start the game and pick Chapter 5;
- joining players: the screen shows the address and port you are calling, so check `host=` and `port=` there;
- the host must be reachable on UDP 7845 through the firewall or VPN ([Playing over the internet](Playing-with-a-friend#playing-over-the-internet));
- on the host, a yellow "Turned away" line means a player did arrive and was refused (above).

With three players the host shows how many are in, for example "2 of 3 players are here". The number drops when a player closes their game while waiting (within 2 seconds if it crashed), and that player can simply start again.

If the window stays black and does not react while it connects, the build is from before the waiting screen (2026-11-28): build the current version.

## The game slows down for everybody

The games advance together, frame by frame, so everybody plays at the speed of the slowest PC. Check the status line first: a `delay` fixed at `0` slows the game down above roughly 30 ms ping, so use `delay=auto` ([Settings](Settings)). Otherwise one PC is not keeping up with 30 fps; close other programs on it. If it keeps happening, please add what you see to [#61](https://github.com/Czekoloczek/DeltaruneOnline/issues/61) with `drnet.log` from every PC.

## Black screen at the intro video (Linux, Proton)

When you enter the Dark World in Chapter 5, the game plays an intro video, and under Proton the screen stays black instead. **Online, just wait:** a note on the screen says that this PC can't play the video, and after about 30 seconds the game goes on, together with the other players. If there is no note and the game never goes on, the build is from before 2026-12-22 ([#63](https://github.com/Czekoloczek/DeltaruneOnline/issues/63)): build the current version, on every PC.

With the online mode off (`mode=off` or no `dronline.ini`) the game waits for the video player, as it does without this project, so it stays in the black room. The game has its own way around it: close the game, start it again and come back to that point from your last save. Because the video did not finish last time, the game now asks "Skip the intro / Try and watch anyway". Choose **Skip the intro**. Online this question is not asked.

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
