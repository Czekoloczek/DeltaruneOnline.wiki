The online mode is configured by `dronline.ini` in the game's save folder (`%LOCALAPPDATA%\DELTARUNE` on Windows). Without the file, or with `mode=off`, the patched game behaves exactly like the modded one. A full example is in [config/dronline.ini.example](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/config/dronline.ini.example).

All keys go in the `[online]` section.

| Key | Values | Default | Meaning |
|---|---|---|---|
| `mode` | `off`, `host`, `client`, `solo`, `record`, `replay` | `off` | `host` and `client` play online. `solo` runs through the online input layer alone, `record` and `replay` are for [testing determinism](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/docs/DESIGN.md#testing-without-a-network-record-and-replay). |
| `players` | `2`, `3` | `2` | Number of players in the session. Must be the same for everyone. Online it also sets the Local Multiplayer player count. |
| `player` | `1`, `2`, `3` | `1` | Your player number. The host is always player 1. |
| `host` | address | `127.0.0.1` | Joining players: the host's address (LAN, VPN or public). |
| `port` | number | `7845` | UDP port. The host must be reachable on it. |
| `delay` | `auto` or a number | `auto` | Input delay in frames. `auto` picks it from the measured ping so the game never waits. A fixed `0` waits for the network every frame and slows the game down above about 30 ms ping. |
| `maxdelay` | number | `6` | Upper limit for `delay=auto`. |
| `seed` | number | `1234` | Shared random seed. Must be the same for everyone. |
| `pad` | number | `-1` | Your gamepad index; `-1` uses the first connected gamepad. |
| `lag`, `jitter` | milliseconds | `0` | Testing only: extra latency (and random extra up to `jitter`) added to every packet this PC sends, to try the game with a slow connection on one PC. |
| `debug` | `0`, `1` | `0` | Extra logging in `drnet.log` to find the cause of a desync. |
| `script` | file name | none | Testing without people: your player's input comes from this file instead of the keyboard and gamepad (Esc and F4 still work). Make it from a text script with [`tools/input_script.py`](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/tools/input_script.py), or record it with `script_record`. |
| `script_end` | `idle`, `keys`, `quit` | `idle` | After the last scripted frame: no input, the real keyboard and gamepad again, or close the game the normal way (the others see that you left). |
| `script_record` | file name | none | Writes your input of every frame to this file, to replay it later with `script`. An existing file is kept and the new one gets `.2`, `.3`, ... Two copies on one PC (`DRONLINE_ROLE`) get the role in the name, for example `dronline_rec_host.bin`. Replaying a session frame for frame needs the same fixed `delay` on every PC. |

Options that are not online settings, like the controls and the Local Multiplayer options (shared inventory, easier bosses, old rhythm game and so on), stay in the game's own menus and in `keyconfig_mod.ini`. They must be the same for everyone; see [Playing with a friend](Playing-with-a-friend#1-start-from-the-same-files).
