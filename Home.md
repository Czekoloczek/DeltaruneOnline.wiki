**DeltaruneOnline** lets two or three people play DELTARUNE together, each on their own PC. It is built on top of the [Local Multiplayer mod](https://gamebanana.com/mods/601376) by Yomsman: instead of sharing one keyboard, every player runs the full game and the games exchange only the buttons each player presses.

> **Status: early.** Only Chapter 5 works so far. It has run between two PCs over the internet (Windows and Linux, about 14 ms ping) for over 5 minutes without the games drifting apart, and when one player quits, the other game shows it at once. Battles, a chapter change and people actually playing are not tested yet. Expect rough edges and please [report what you find](Troubleshooting#reporting-a-problem).

## Pages

- [Building the online version](Building-the-online-version): what you need and how to patch your own game files.
- [Playing with a friend](Playing-with-a-friend): hosting, joining, sharing the save, playing over the internet.
- [Settings](Settings): every option in `dronline.ini`.
- [Troubleshooting](Troubleshooting): error messages, desyncs and how to report a problem.
- [FAQ](FAQ): input lag, chapters, number of players, game files.

## What it feels like

- **No input lag, no slowdown.** Each game measures the ping and sends its input just early enough that nobody waits, so the game keeps its full 30 fps.
- **Your own SOUL reacts at once.** In battle your heart is drawn where your keys put it, and bullets hit it where you see it.
- **Everyone sees the same game.** The games stay identical because they all get the same input; the status line at the top shows the ping and warns if the games ever drift apart.

For how it works inside, see [docs/DESIGN.md](https://github.com/Czekoloczek/DeltaruneOnline/blob/main/docs/DESIGN.md) in the repository.

---

DeltaruneOnline is not affiliated with Toby Fox or the authors of the Local Multiplayer mod. No game or mod files are distributed here: you patch your own copies. This project is made with AI (Claude).
