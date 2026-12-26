The online mode is configured by `dronline.ini` in the game's save folder (`%LOCALAPPDATA%\DELTARUNE` on Windows; for Linux see [Playing with a friend](Playing-with-a-friend#1-start-from-the-same-saves)). Without the file, or with `mode=off`, the patched game behaves exactly like the modded one. A full example is in [config/dronline.ini.example](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/config/dronline.ini.example).

All keys go in the `[online]` section.

| Key | Values | Default | Meaning |
|---|---|---|---|
| `mode` | `off`, `host`, `client`, `solo`, `record`, `replay` | `off` | `host` and `client` play online. `solo` runs through the online input layer alone, `record` and `replay` are for [testing determinism](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/docs/DESIGN.md#testing-without-a-network-record-and-replay). |
| `players` | `2`, `3` | `2` | Number of players in the session. Must be the same for everyone. Online it also sets the Local Multiplayer player count. |
| `player` | `1`, `2`, `3` | `1` | Your player number. The host is always player 1. |
| `saves` | `own`, `session` | `own` | Host only. `own` plays on this PC's own saves, `session` on the co-op copy in `dronline_session`, as joining players always do. For a player who used to join and now hosts the same co-op game. |
| `host` | address | `127.0.0.1` | Joining players: the host's address (LAN, VPN or public). |
| `port` | number | `7845` | UDP port. The host must be reachable on it. |
| `delay` | `auto` or `0` to `7` | `auto` | Input delay in frames. `auto` picks it from the measured ping so the game never waits. A fixed `0` waits for the network every frame and slows the game down above about 30 ms ping. |
| `maxdelay` | `0` to `7` | `6` | Upper limit for `delay=auto`. Higher numbers in `delay` or `maxdelay` count as `7`. |
| `seed` | number | `1234` | Shared random seed. Must be the same for everyone: with another one than the host's the game says so and closes before the session begins. |
| `pad` | number | `-1` | Your gamepad index; `-1` uses the first connected gamepad. |
| `other_souls` | `0` to `1` | `0.1` | How visible the other players' SOULs are in battle on your screen, so you never mistake another heart for your own: `0` hides them, `1` draws them as the game does. Drawing only: their hearts still move, dodge and get hit on every PC. Each player can pick their own value. |
| `lag`, `jitter` | milliseconds | `0` | Testing only: extra latency (and random extra up to `jitter`) added to every packet this PC sends, to try the game with a slow connection on one PC. |
| `debug` | `0`, `1` | `0` | Extra logging in `drnet.log` to find the cause of a desync. |
| `script` | file name | none | Testing without people: your player's input comes from this file instead of the keyboard and gamepad (Esc and F4 still work). Make it from a text script with [`tools/input_script.py`](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/tools/input_script.py), or record it with `script_record`. |
| `script_end` | `idle`, `keys`, `quit` | `idle` | After the last scripted frame: no input, the real keyboard and gamepad again, or close the game the normal way (the others see that you left). |
| `script_record` | file name | none | Writes your input of every frame to this file, to replay it later with `script`. An existing file is kept and the new one gets `.2`, `.3`, ... Two copies on one PC (`DRONLINE_ROLE`) get the role in the name, for example `dronline_rec_host.bin`. Replaying a session frame for frame needs the same fixed `delay` on every PC. |
| `immortal` | `0`, `1` | `0` | Testing only: with `1`, damage does not lower HP and there is no game over, so a test run (or an AI player) gets through battles. Battles the story wants you to lose still end as written. Online the **host's** value applies on every PC and a joining player's own value is ignored. The status line shows `IMMORTAL SOUL` while it is on. New: not yet checked in a battle. |
| `agent` | port number | off | Agent API: a program on the same PC (for example an AI agent, or [`tools/agent_client.py`](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/tools/agent_client.py)) connects to `127.0.0.1:<port>`, reads the game state and sends input for your player. Works in `host`, `client` and `solo`. It is never reachable from the network, but any program on your PC can connect, so leave it off unless you use it. See [docs/agent-api.md](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/docs/agent-api.md). |

`players`, `port` and `seed` must be the same on every PC, and `immortal` is taken from the host. The other keys are your own: they can differ between players.

Options that are not online settings, like the controls and the Local Multiplayer options (shared invincibility after a hit, easier bosses, old rhythm game and so on), stay in the game's own menus. Online the Local Multiplayer options are taken from the host for the session. The controls must be the same for everyone for now; see [Playing with a friend](Playing-with-a-friend#1-start-from-the-same-saves).
