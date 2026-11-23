Every player builds the online version from their **own** files. Nothing from the game or the mod is downloaded from this project.

> Only **Chapter 5** is supported for now.

## What you need

- **DELTARUNE** from Steam (the current version).
- **Local Multiplayer mod v19** by Yomsman, from [GameBanana](https://gamebanana.com/mods/601376).
- **Python 3.10 or newer**.
- The **UndertaleModTool command-line tool** (`UndertaleModCli`), built from [UndertaleModTool](https://github.com/UnderminersTeam/UndertaleModTool) with the .NET SDK.
- **mingw-w64** to build `drnet.dll`, the small network library the patched game loads:
  - Linux: `mingw-w64-gcc` (Arch, CachyOS) or `gcc-mingw-w64-x86-64` (Debian, Ubuntu);
  - Windows: the mingw-w64 GCC from [MSYS2](https://www.msys2.org/) or a similar package.
- This repository: `git clone https://github.com/Czekoloczek/DeltaruneOnline`.

## Steps

1. **Make a copy of your game folder.** In Steam: right-click DELTARUNE → Manage → Browse local files, go one folder up and copy `DELTARUNE` somewhere else, for example `DELTARUNE Online`. Never patch the Steam folder itself; Steam may "repair" it at any time.
2. **Apply Local Multiplayer v19 to Chapter 5** of the copy, following the mod's own instructions. Use `chapter5_windows/data.win` of the copy.
3. **Build `drnet.dll`** from the repository folder:
   ```
   sh native/build.sh
   ```
   On Windows run it from Git Bash or an MSYS2 shell with `CC=gcc sh native/build.sh` (the `CC` option arrives with [pull request #11](https://github.com/Czekoloczek/DeltaruneOnline/pull/11); until then, call `gcc` with the two lines from `native/build.sh` by hand). The result is in `native/build/`.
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

   If the values differ, you started from different game or mod versions; rebuild until they match.

Without a `dronline.ini` the patched game plays exactly like the modded one. To play online, continue with [Playing with a friend](Playing-with-a-friend).

> A one-command build with version checks (`patcher/build.py`) is in progress: [pull request #3](https://github.com/Czekoloczek/DeltaruneOnline/pull/3).
