Every player builds the online version from their **own** files. Nothing from the game or the mod is downloaded from this project.

> Only **Chapter 5** is supported for now.

## What you need

- **DELTARUNE** from Steam (the current version).
- **Local Multiplayer mod v19** by Yomsman, from [GameBanana](https://gamebanana.com/mods/601376).
- **Python 3.11 or newer** (3.10 no longer gets security fixes).
- The **UndertaleModTool command-line tool** (`UndertaleModCli`), built from [UndertaleModTool](https://github.com/UnderminersTeam/UndertaleModTool) with the .NET SDK. **Everybody must build it from the same commit** (`git log -1 --format=%h` in its folder shows which): a different version writes a different `data.win` from the same files.
- **xdelta3**, for the one-command build below.
- **mingw-w64** to build `drnet.dll`, the small network library the patched game loads:
  - Linux: `mingw-w64-gcc` (Arch, CachyOS) or `gcc-mingw-w64-x86-64` (Debian, Ubuntu);
  - Windows: the mingw-w64 GCC from [MSYS2](https://www.msys2.org/) or a similar package.
- This repository: `git clone https://github.com/Czekoloczek/DeltaruneOnline`.

## One command

`patcher/build.py` does steps 2 and 4 below for you. It checks that your Chapter 5 and the mod are exactly the versions it knows, applies the mod, patches the result and writes `data.win` and `drnet.dll` to `build/chapter5_windows/`. Build `drnet.dll` first (step 3), then run it from the repository folder:

```
python3 patcher/build.py --game "DELTARUNE" --mod "deltarunelocalmultiplayer_v19" \
    --utmt PATH/TO/UndertaleModCli.dll --out build
```

`--game` is your game folder (the one with `DELTARUNE.exe`) and `--mod` the mod's folder or its Chapter 5 `.xdelta` file; neither is changed. At the end it prints the SHA-256 of the new `data.win`. Copy both files into the `chapter5_windows` folder of your game copy (step 1) and compare the SHA-256 with your partner (step 6).

## Steps

1. **Make a copy of your game folder.** In Steam: right-click DELTARUNE → Manage → Browse local files, go one folder up and copy `DELTARUNE` somewhere else, for example `DELTARUNE Online`. Never patch the Steam folder itself; Steam may "repair" it at any time.
2. **Apply Local Multiplayer v19 to Chapter 5** of the copy, following the mod's own instructions. Use `chapter5_windows/data.win` of the copy.
3. **Build `drnet.dll`** from the repository folder:
   ```
   sh native/build.sh
   ```
   On Windows run it from Git Bash or an MSYS2 shell with `CC=gcc sh native/build.sh`. The result is in `native/build/`.
4. **Patch Chapter 5:**
   ```
   python3 patcher/dronline_patch.py --utmt PATH/TO/UndertaleModCli.dll \
       --data "DELTARUNE Online/chapter5_windows/data.win" --out chapter5_online.win
   ```
   The patcher refuses a file that is already patched, so always start from the modded but not yet patched `data.win`.
5. **Install it in the copy:** put `chapter5_online.win` into `DELTARUNE Online/chapter5_windows/` as `data.win` (keep the old one as a backup) and put `drnet.dll` next to it. The patcher copies `drnet.dll` next to its output for you.
6. **Compare with your partner.** Online play needs a byte-identical `data.win` on every PC. Compare the SHA-256 of `chapter5_windows/data.win`:
   - Windows (Command Prompt): `certutil -hashfile data.win SHA256`
   - Linux: `sha256sum data.win`

   If the values differ, you started from different game, mod or UndertaleModTool versions; rebuild until they match. The game checks this too when it connects and refuses a player whose `data.win` differs from the host's, showing both hashes ([Troubleshooting](Troubleshooting#messages)), so comparing beforehand only saves you a failed start.

## Updating to a newer version

After you pull a newer version of this project, build both `drnet.dll` and `data.win` again, on every PC, before the next session. Most changes alter one or both files, and the games refuse to connect when the builds differ ([Troubleshooting](Troubleshooting#messages)). Rerun `sh native/build.sh` and `patcher/build.py`, or start step 4 again from the modded, not yet patched `data.win`. Then copy the new files into the game copy (step 5) and compare the SHA-256 again (step 6).

Without a `dronline.ini` the patched game plays exactly like the modded one. To play online, continue with [Playing with a friend](Playing-with-a-friend).
